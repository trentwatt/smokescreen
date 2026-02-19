# conntrack - Connection Tracking

> **Navigation:** [Root](../../../README.md) | [CLI](../../../cmd/README.md) | [Core Proxy](../README.md) | [ACL](../acl/v1/README.md) | **Connection Tracking** | [Metrics](../metrics/README.md) | [Host/Port](../hostport/README.md) | [Einhorn](../../../internal/einhorn/README.md)

This package provides connection lifecycle tracking for Smokescreen. It wraps `net.Conn` with instrumentation that records bytes transferred, connection duration, and activity timestamps. This data powers graceful shutdown decisions, the stats server, and connection metrics.

## Package Structure

```
conntrack/
  conn_tracker.go       # Tracker registry and connection success rate tracking
  instrumented_conn.go  # InstrumentedConn: the instrumented net.Conn wrapper
  stats.go              # InstrumentedConnStats: JSON-serializable connection stats
```

## How Connection Tracking Works

### The Tracker

`Tracker` is a thread-safe registry of all active connections:

```go
type Tracker struct {
    *sync.Map                        // Stores *InstrumentedConn → nil
    ShuttingDown atomic.Value        // Boolean: is the proxy shutting down?
    wg           *sync.WaitGroup     // Counts active connections for graceful shutdown
    statsc       metrics.MetricsClientInterface
    SuccessRateTracker *ConnSuccessRateTracker
    IdleTimeout  time.Duration       // How long until a connection is "idle"
}
```

The `Tracker` is created in the [CLI package](../../../cmd/README.md) (or the [core proxy](../README.md) if not already set) and stored in `Config.ConnTracker`. It's used in three places:

1. **`dialContext`** in the [core proxy](../README.md#6-connection-establishment-dialcontext): Creates `InstrumentedConn` wrappers for CONNECT tunnels
2. **Graceful shutdown** in `runServer`: Waits for connections to close or become idle
3. **Stats server**: Exposes live connection data via a Unix domain socket

### TrackerInterface

The tracker is accessed through an interface, allowing test mocks:

```go
type TrackerInterface interface {
    ReportConnectionSuccessRate() *ConnSuccessRateStats
    RecordAttempt(string, bool)
    MaybeIdleIn(time.Duration) time.Duration
    NewInstrumentedConn(net.Conn, *logrus.Entry, string, string, string, string) *InstrumentedConn
    NewInstrumentedConnWithTimeout(net.Conn, time.Duration, *logrus.Entry, string, string, string, string) *InstrumentedConn
    Wg() *sync.WaitGroup
    Range(f func(interface{}, interface{}) bool)
}
```

## InstrumentedConn

`InstrumentedConn` wraps a `net.Conn` and is the primary type in this package. It intercepts `Read`, `Write`, and `Close` to collect telemetry.

```go
type InstrumentedConn struct {
    net.Conn                    // Underlying connection
    Role         string         // Client identity
    Project      string         // Owning project
    OutboundHost string         // Destination hostname
    proxyType    string         // "http" or "connect"
    ConnError    error          // Set if connection encounters an error

    tracker *Tracker            // Back-reference to the registry
    logger  *logrus.Entry       // Per-connection structured logger

    Start        time.Time      // When the connection was established
    LastActivity *int64         // Unix nanoseconds of last read/write (atomic)
    timeout      time.Duration  // Idle timeout (resets deadline on each I/O)

    BytesIn  *uint64            // Total bytes read (atomic)
    BytesOut *uint64            // Total bytes written (atomic)

    OnClose func()              // Callback when connection closes (e.g., release tunnel slot)
}
```

### Creation

Connections are created through the `Tracker`:

```go
// For CONNECT tunnels (with idle timeout)
ic := tracker.NewInstrumentedConnWithTimeout(conn, idleTimeout, logger, role, host, "connect", project)

// General purpose (no built-in timeout)
ic := tracker.NewInstrumentedConn(conn, logger, role, host, proxyType, project)
```

On creation:
1. Initialize byte counters and timestamps
2. Store in the `Tracker`'s `sync.Map`
3. Increment the `WaitGroup` (for graceful shutdown)

### Read / Write Interception

Every `Read` and `Write` call:
1. If a timeout is configured, reset the connection deadline to `now + timeout`
2. Update `LastActivity` atomically (used for idle detection)
3. Perform the actual I/O
4. Atomically add transferred bytes to `BytesIn` or `BytesOut`

```go
func (ic *InstrumentedConn) Read(b []byte) (int, error) {
    now := time.Now()
    if ic.timeout != 0 {
        ic.Conn.SetDeadline(now.Add(ic.timeout))
    }
    atomic.StoreInt64(ic.LastActivity, now.UnixNano())
    n, err := ic.Conn.Read(b)
    atomic.AddUint64(ic.BytesIn, uint64(n))
    return n, err
}
```

### Close

When a connection closes:

1. Mark as closed (idempotent - subsequent Close calls return the original error)
2. Remove from the `Tracker`
3. Call `OnClose` callback (e.g., release [tunnel limiter](../README.md#tunnel-limiting) slot)
4. Emit [metrics](../metrics/README.md):
   - `cn.close` (counter, tagged by role/project)
   - `cn.duration` (histogram, seconds)
   - `cn.bytes_in` / `cn.bytes_out` (histograms)
   - `cn.active_at_termination` (if closed during shutdown while still active)
5. Log `CANONICAL-PROXY-CN-CLOSE` with bytes, duration, error, and last activity
6. Decrement the `WaitGroup`
7. Close the underlying `net.Conn`

### Idle Detection

A connection is considered idle if no bytes have been transferred for longer than `IdleTimeout`:

```go
func (ic *InstrumentedConn) Idle() bool {
    return time.Since(time.Unix(0, *ic.LastActivity)) > ic.tracker.IdleTimeout
}
```

This is used during graceful shutdown. The `Tracker.MaybeIdleIn` method scans all connections and returns how long until all of them will be idle, allowing the shutdown loop to sleep efficiently.

### Stats

Each `InstrumentedConn` can produce a JSON-serializable snapshot:

```go
type InstrumentedConnStats struct {
    Role                     string    `json:"role"`
    Rhost                    string    `json:"rhost"`       // Outbound hostname
    Raddr                    string    `json:"raddr"`       // Outbound IP:port
    Created                  time.Time `json:"created"`
    BytesIn                  uint64    `json:"bytesIn"`
    BytesOut                 uint64    `json:"bytesOut"`
    SecondsSinceLastActivity float64   `json:"secondsSinceLastActivity"`
    ProxyType                string    `json:"proxyType"`
}
```

This is exposed by the stats server (enabled with `--stats-socket-dir`).

## Connection Success Rate Tracking

`ConnSuccessRateTracker` monitors the overall health of outbound connections:

```go
type ConnSuccessRateTracker struct {
    ConnAttempts         *cache.Cache   // destination → bool (success/failure)
    ConnSuccessRateStats atomic.Value   // Latest computed stats
}
```

### How It Works

1. **Recording**: Every connection attempt calls `Tracker.RecordAttempt(destination, success)`. The destination is normalized to its eTLD+1 (e.g., `api.example.com:443` becomes `example.com`) to prevent a single destination from dominating the statistics.

2. **Computation**: A background goroutine periodically:
   - Iterates all entries in the cache (which auto-expires entries outside the calculation window)
   - Counts total unique domains and successful ones
   - Computes `successRate = (succeeded / total) * 100`
   - Stores the result atomically and emits metrics

3. **Metrics emitted**:
   - `cn.atpt.distinct_domains` - Number of unique domains in the window
   - `cn.atpt.distinct_domains_success_rate` - Percentage of domains with successful most-recent connection

### Domain Normalization

`normalizeDomainName` reduces destinations to their eTLD+1 using the public suffix list:

```
"api.example.com:443"  → "example.com"
"webhook.stripe.com"   → "stripe.com"
"192.168.1.1:80"       → "192.168.1.1"  (IPs returned as-is)
```

This ensures that `api.example.com` and `www.example.com` count as the same domain for success rate tracking.

## Usage in Graceful Shutdown

The `Tracker` plays a central role in graceful shutdown (see [core proxy](../README.md#server-lifecycle-startwithconfig--runserver)):

```go
// Wait for ALL connections to close
config.ConnTracker.Wg().Wait()

// OR wait for all connections to become idle
for {
    checkAgainIn := config.ConnTracker.MaybeIdleIn(idleTimeout)
    if checkAgainIn > 0 {
        time.Sleep(checkAgainIn)
    } else {
        break  // All idle
    }
}
```

Whichever condition is met first (all closed, all idle, or timeout) triggers the final cleanup pass that force-closes any remaining connections.

## Related Documentation

- [Core Proxy](../README.md#6-connection-establishment-dialcontext) - Where InstrumentedConns are created
- [Metrics](../metrics/README.md) - Connection metrics emitted on close
- [Root README](../../../README.md) - `--stats-socket-dir` for the connection stats server
- [CLI](../../../cmd/README.md) - Connection tracker initialization
