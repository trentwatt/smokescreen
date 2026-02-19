# pkg/smokescreen - Core Proxy Engine

> **Navigation:** [Root](../../README.md) | [CLI](../../cmd/README.md) | **Core Proxy** | [ACL](acl/v1/README.md) | [Connection Tracking](conntrack/README.md) | [Metrics](metrics/README.md) | [Host/Port](hostport/README.md) | [Einhorn](../../internal/einhorn/README.md)

This is the heart of Smokescreen. It contains the HTTP CONNECT proxy implementation, configuration system, DNS resolution with safety checks, IP classification, rate limiting, and graceful shutdown logic.

## Package Structure

```
pkg/smokescreen/
  smokescreen.go      # Main proxy logic: request handling, IP classification, DNS safety (~1460 lines)
  config.go           # Config struct, defaults, TLS/ACL/metrics setup (~660 lines)
  config_loader.go    # YAML deserialization into Config (~257 lines)
  rate_limiter.go     # Token bucket rate limiter + concurrency limiter
  tunnel_limiter.go   # CONNECT tunnel concurrency limiter
  listener.go         # Einhorn-aware listener
  timeout_conn.go     # net.Conn wrapper that resets deadline on every read/write
  healthcheck.go      # Optional /healthcheck middleware
  stats_server.go     # Unix domain socket stats server
  role.go             # MissingRoleError type
  constants.go        # Shared constants (e.g., DefaultStatsdNamespace)
  logruswriter.go     # Adapter to route Go's standard log through logrus
```

## Request Lifecycle

Every proxy request follows this path through the code:

```
                            Client Request
                                 |
                    +------------+------------+
                    |                         |
              HTTP Proxy               CONNECT Tunnel
            (OnRequest)              (HandleConnectFunc)
                    |                         |
                    v                         v
             newContext()               newContext()
                    |                         |
                    v                         v
        checkACLsForRequest()     checkACLsForRequest()
          |         |                  |         |
          v         v                  v         v
      getRole()  ACL.Decide()     getRole()  ACL.Decide()
                    |                         |
                    v                         v
        checkIfRequestShouldBeProxied()    handleConnect()
                    |                         |
                    v                         v
             safeResolve()             safeResolve()
             classifyAddr()            classifyAddr()
                    |                         |
                    +------------+------------+
                                 |
                          dialContext()
                                 |
                    +------------+------------+
                    |                         |
           HTTP: RoundTrip         CONNECT: Pipe bidirectional
           (pooled connections)    (InstrumentedConn wrapping)
                    |                         |
                    v                         v
            OnResponse()               logProxy()
            logProxy()              (on connection close)
```

### 1. Context Creation (`newContext`)

Every request starts by creating a `SmokescreenContext`, which carries state through the entire request lifecycle:

```go
type SmokescreenContext struct {
    cfg           *Config        // Reference to global config
    start         time.Time      // When the request arrived
    Decision      *ACLDecision   // ACL + resolution result
    ProxyType     string         // "http" or "connect"
    Logger        *logrus.Entry  // Structured logger with request fields
    RequestedHost string         // Original host from the request
    lookupTime    time.Duration  // DNS resolution duration
    isConnectMitm bool           // True only for MITM sub-requests
    tunnelSlotAcquired bool      // Whether a tunnel limiter slot is held
}
```

The context is attached to goproxy's `ProxyCtx.UserData` field so it's accessible in all handler callbacks.

### 2. Role Extraction (`getRole`)

The client's identity ("role") determines which [ACL rules](acl/v1/README.md) apply. By default, the role is extracted from the TLS client certificate's Common Name (CN). This is pluggable via `Config.RoleFromRequest`:

```go
func getRole(config *Config, req *http.Request) (string, error)
```

- If `RoleFromRequest` returns a `MissingRoleError` and `AllowMissingRole` is true, an empty role is returned (the default ACL rule applies).
- If the role cannot be determined and `AllowMissingRole` is false, the request is denied.

### 3. ACL Decision (`checkACLsForRequest`)

This function asks the [ACL system](acl/v1/README.md) whether the identified role is allowed to access the requested destination. It produces an `ACLDecision`:

```go
type ACLDecision struct {
    Reason, Role, Project, OutboundHost string
    ResolvedAddr                        *net.TCPAddr
    allow                               bool
    enforceWouldDeny                    bool
    MitmConfig                          *acl.MitmConfig
    SelectedUpstreamProxy               string
    ClientRequestedProxy                string
}
```

The `X-Upstream-Https-Proxy` header is also checked here if the client requests traffic be forwarded through an external proxy. The ACL must explicitly allow the proxy hostname in the rule's `ExternalProxyGlobs`.

### 4. DNS Resolution (`safeResolve` / `resolveTCPAddr`)

After ACL approval, the destination hostname is resolved to an IP address. This is where Smokescreen's core SSRF protection lives.

```go
func safeResolve(config, network, addr) (*net.TCPAddr, string, error)
    -> resolveTCPAddr(config, network, addr)
        -> config.Resolver.LookupIP(ctx, network, host)
        -> selectTargetAddr(config, ips, port)
            -> classifyAddr(config, addr)  // for each resolved IP
```

**`selectTargetAddr`** iterates over all resolved IPs and picks the first one that passes `classifyAddr`. IPs on the `TemporarilyDeferredIPs` list are saved as fallbacks and only used if no other valid IP exists.

### 5. IP Classification (`classifyAddr`)

This is the core safety check. Every resolved IP is classified before a connection is established:

```go
func classifyAddr(config *Config, addr *net.TCPAddr) ipType
```

The classification follows this priority order:

| Check | Result | Rationale |
|-------|--------|-----------|
| Matches proxy's own IP + port | `ipDenySelfConnection` | Prevents recursive proxy attacks |
| Not global unicast / is loopback | `ipDenyNotGlobalUnicast` (unless in AllowRanges) | Blocks link-local, multicast, etc. |
| In `AllowRanges` | `ipAllowUserConfigured` | Explicit user allowlist |
| In `DenyRanges` | `ipDenyUserConfigured` | Explicit user denylist |
| IPv6 embedding (NAT64/6to4/Teredo) | `ipDenyIPv6Embedding` | Prevents IPv4 safety bypass via IPv6 |
| Private range (RFC 1918) | `ipDenyPrivateRange` (unless `UnsafeAllowPrivateRanges`) | Core SSRF protection |
| CGNAT range (100.64.0.0/10) | `ipDenyCGNAT` | Shared address space |
| Everything else | `ipAllowDefault` | Public internet is OK |

**IPv6 Embedding Protection:** Smokescreen blocks three IPv6 embedding schemes that could be used to sneak private IPv4 addresses past safety checks:
- **NAT64** (`64:ff9b::/96`) - RFC 6052
- **6to4** (`2002::/16`) - RFC 3056
- **Teredo** (`2001::/32`) - RFC 4380

Note: IPv4-mapped IPv6 addresses (`::ffff:0:0/96`) are automatically converted to IPv4 by Go's `net.ParseIP`, so they're handled by regular IPv4 checks.

### 6. Connection Establishment (`dialContext`)

`dialContext` is registered as the `DialContext` function on goproxy's `http.Transport`. It's called for both HTTP proxy and CONNECT requests:

```go
func dialContext(ctx context.Context, network, addr string) (net.Conn, error)
```

Key steps:
1. Re-resolve if the address doesn't match the original (e.g., for MITM sub-requests)
2. Acquire a [tunnel limiter](../smokescreen/README.md#tunnel-limiting) slot for CONNECT requests
3. Dial the remote host with the configured timeout
4. Record connection attempt metrics (success/failure)
5. Wrap the connection:
   - CONNECT: `InstrumentedConn` via [conntrack](conntrack/README.md) (tracks bytes, duration, idle state)
   - HTTP: `TimeoutConn` (simpler wrapper, connection is pooled by `http.Transport`)
6. Set up tunnel limiter release callback on `InstrumentedConn.OnClose`

### 7. CONNECT Handling (`handleConnect`)

For CONNECT requests, `handleConnect` determines the `ConnectAction`:

- **`OkConnect`** (default): Establish a TCP tunnel. The client and remote server communicate directly through the proxy.
- **`ConnectMitm`**: Smokescreen terminates TLS and inspects HTTP traffic. Requires `MitmTLSConfig` to be configured. MITM is triggered when the ACL rule has a matching `mitm_domains` entry.

In MITM mode, subsequent HTTP requests within the tunnel flow back through `OnRequest()` with `pctx.ConnectAction == goproxy.ConnectMitm`. The role from the original CONNECT is reused (the `isConnectMitm` flag ensures this only works for legitimate MITM sub-requests).

### 8. Logging (`logProxy`)

Every proxy decision is logged as a structured JSON event with the tag `CANONICAL-PROXY-DECISION`. The log level depends on the outcome:

- **Info**: Request allowed
- **Warn**: Request denied (by ACL or IP classification)
- **Error**: Unexpected error (not a deny)

Log fields include: role, project, requested host, resolved address, decision reason, DNS lookup time, connection establishment time, bytes in/out, and more.

When a CONNECT connection closes, `CANONICAL-PROXY-CN-CLOSE` is logged by the [InstrumentedConn](conntrack/README.md#instrumentedconn).

## Configuration System

### `Config` Struct

The `Config` struct in `config.go` holds all runtime configuration. Key groups:

**Network:**
`Ip`, `Port`, `Listener`, `Network` (`"ip"`, `"ip4"`, or `"ip6"`), `ConnectTimeout`, `ExitTimeout`, `IdleTimeout`

**IP Filtering:**
`DenyRanges`, `AllowRanges` (both `[]RuleRange`), `UnsafeAllowPrivateRanges`, `TemporarilyDeferredIPs`, `LocalIPs` (auto-detected for self-connection prevention)

**TLS:**
`TlsConfig` (server TLS), `CrlByAuthorityKeyId` (CRL checking), `MitmTLSConfig` (for MITM mode)

**ACL:**
`EgressACL` (implements `acl.Decider`), `RoleFromRequest`, `AllowMissingRole`

**Rate Limiting:**
`MaxConcurrentRequests`, `MaxRequestRate`, `MaxRequestBurst`, `MaxConcurrentConnectTunnels`, `TunnelLimiter`

**Metrics:**
`MetricsClient` (implements `MetricsClientInterface` - see [Metrics](metrics/README.md))

**Hooks:**
`PostDecisionRequestHandler`, `AcceptResponseHandler`, `RejectResponseHandler`/`RejectResponseHandlerWithCtx`, `UpstreamProxySelector`

### `NewConfig()` - Secure Defaults

`NewConfig()` creates a config with production-safe defaults:

| Setting | Default | Rationale |
|---------|---------|-----------|
| Port | 4750 | Smokescreen's standard port |
| Network | `"ip"` | Resolve both IPv4 and IPv6 |
| ExitTimeout | 500 minutes | Long timeout for graceful drain |
| ReadHeaderTimeout | 300s | Prevents slowloris attacks |
| ReadTimeout | 300s | Prevents slow-read DoS |
| WriteTimeout | 300s | Prevents slow-write DoS |
| DNSTimeout | 5s | Limits DNS resolution time |
| MetricsClient | NoOp | Safe default if no metrics backend |

Private IP ranges are **denied by default**. This is the core SSRF protection and can only be overridden with `UnsafeAllowPrivateRanges`.

### Configuration Loading

`config_loader.go` handles YAML deserialization via a custom `UnmarshalYAML` method. The YAML structure supports all the same settings as CLI flags. See the [root README](../../README.md) for the full YAML schema and the [CLI README](../../cmd/README.md) for how CLI flags override YAML values.

### Self-Connection Detection

`InitializeSelfConnectionDetection()` enumerates all local network interface IPs and stores them in `Config.LocalIPs`. During IP classification, any resolved address matching a local IP on the proxy's listening port is denied with `ipDenySelfConnection`. This prevents attackers from making the proxy connect to itself recursively.

## Rate Limiting

### Request Rate Limiter (`rate_limiter.go`)

`RateLimitedHandler` wraps the proxy's HTTP handler and enforces two independent limits:

**Token Bucket Rate Limiter:**
- Refills at `MaxRequestRate` tokens per second
- Bucket capacity is `MaxRequestBurst` (defaults to 2x rate)
- Returns `429 Too Many Requests` with `Retry-After: 1` when empty

**Concurrency Limiter:**
- Uses a buffered channel as a semaphore
- Capacity is `MaxConcurrentRequests`
- Returns `503 Service Unavailable` with `Retry-After: 1` when full

Both are applied before the request reaches goproxy.

### Tunnel Limiter (`tunnel_limiter.go`)

The tunnel limiter is separate from the request rate limiter because CONNECT tunnels are long-lived. The request limiter only counts the brief request-processing phase, but a tunnel can remain open for hours.

```go
type TunnelLimiter struct {
    maxTunnels    int64
    activeTunnels int64  // atomic counter
}
```

- `Acquire()` uses `atomic.CompareAndSwapInt64` for lock-free concurrency
- `Release()` is called when the `InstrumentedConn` closes (via the `OnClose` callback)
- Returns `429 Too Many Requests` when at capacity
- Emits `tunnels.concurrency_limited` metric when rejecting

## Server Lifecycle (`StartWithConfig` / `runServer`)

```go
func StartWithConfig(config *Config, quit <-chan interface{})
```

1. **Validate** config and initialize self-connection detection
2. **Build** the goproxy proxy via `BuildProxy(config)`
3. **Find listener**: [Einhorn](../../internal/einhorn/README.md) socket or `net.Listen`
4. **Wrap** with PROXY protocol support if configured
5. **Layer** rate limiting middleware if configured
6. **Initialize** tunnel limiter if configured
7. **Wrap** with healthcheck middleware if configured
8. **Enable** TLS if configured
9. **Create** `http.Server` and start serving

**Graceful Shutdown:**

On `SIGUSR2`, `SIGTERM`, or `SIGHUP`:
1. Stop accepting new connections (`server.Shutdown`)
2. Wait for all connections to close or become idle
3. If `ExitTimeout` is reached, force-close remaining connections
4. Close all `InstrumentedConn`s (logging final metrics)
5. Shut down the stats server

## Key Types

### `RuleRange`

Used for IP allow/deny rules. Combines a CIDR range with an optional port:

```go
type RuleRange struct {
    Net  net.IPNet
    Port int  // 0 means match any port
}
```

### `ExitStatus`

Tracks how the server exited: `Closed` (all connections closed), `Idle` (all connections became idle), or `Timeout` (exit timeout reached).

### HTTP Headers

| Header | Direction | Purpose |
|--------|-----------|---------|
| `X-Smokescreen-Error` | Response | Error message on denied requests |
| `X-Smokescreen-Role` | Request (internal) | Stripped before forwarding |
| `X-Smokescreen-Trace-ID` | Request (internal) | Propagated to logs, stripped before forwarding |
| `X-Upstream-Https-Proxy` | Request | Client-requested upstream proxy |

## Related Documentation

- [Root README](../../README.md) - Project overview and usage
- [CLI](../../cmd/README.md) - How configuration is built from flags
- [ACL System](acl/v1/README.md) - How `EgressACL.Decide()` works
- [Connection Tracking](conntrack/README.md) - How connections are instrumented
- [Metrics](metrics/README.md) - All emitted metrics
- [Host/Port](hostport/README.md) - Hostname normalization used throughout
- [Einhorn](../../internal/einhorn/README.md) - Socket handoff for zero-downtime deploys
- [Development.md](../../Development.md) - Running and testing locally
