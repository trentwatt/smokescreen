# internal/einhorn - Einhorn Worker Support

> **Navigation:** [Root](../../README.md) | [CLI](../../cmd/README.md) | [Core Proxy](../../pkg/smokescreen/README.md) | [ACL](../../pkg/smokescreen/acl/v1/README.md) | [Connection Tracking](../../pkg/smokescreen/conntrack/README.md) | [Metrics](../../pkg/smokescreen/metrics/README.md) | [Host/Port](../../pkg/smokescreen/hostport/README.md) | **Einhorn**

This package provides integration with [Einhorn](https://github.com/stripe/einhorn), Stripe's shared socket manager. Einhorn enables zero-downtime deploys by managing a listening socket and handing it off to worker processes. When Smokescreen runs under Einhorn, it inherits the listening socket from the master process instead of creating its own.

## Package Structure

```
internal/einhorn/
  worker.go   # Worker-side: detect Einhorn, get listener, send ack
  client.go   # Client-side: communicate with Einhorn master via UDS
```

## How Einhorn Works with Smokescreen

In a typical Einhorn deployment:

```
                Einhorn Master
                     |
           +---------+---------+
           |                   |
    Smokescreen Worker 1  Smokescreen Worker 2
    (old version)          (new version)
           |                   |
           +------- shared socket -------+
```

1. Einhorn creates a listening socket and sets environment variables for workers
2. Workers inherit the socket via file descriptor passing
3. During deploy, Einhorn starts new workers and gracefully drains old ones
4. The listening socket never closes, so no connections are dropped

## worker.go - Worker Functions

### `IsWorker() bool`

Checks if the current process is an Einhorn worker by examining the `EINHORN_MASTER_PID` environment variable:

```go
func IsWorker() bool {
    masterPid := os.Getenv("EINHORN_MASTER_PID")
    // Verify the master PID matches our parent PID
    return pid == os.Getppid()
}
```

This is called by the [core proxy](../../pkg/smokescreen/README.md) in `findListener()`. If `IsWorker()` returns true, Smokescreen uses `GetListener()` instead of `net.Listen()`, and the `--listen-ip`/`--listen-port` [CLI flags](../../cmd/README.md) are ignored.

### `GetListener(index int) (net.Listener, error)`

Retrieves the listener file descriptor passed by the Einhorn master. Einhorn passes file descriptors through environment variables:

- `EINHORN_FD_COUNT` - Number of file descriptors passed
- `EINHORN_FD_0`, `EINHORN_FD_1`, ... - File descriptor numbers

```go
func GetListener(index int) (net.Listener, error) {
    // Read fd number from EINHORN_FD_{index}
    fileno := os.Getenv(fmt.Sprintf("EINHORN_FD_%d", index))
    // Convert to net.Listener
    return net.FileListener(os.NewFile(uintptr(fileno), name))
}
```

Smokescreen always requests index 0 (single socket). The returned listener is wrapped in an `einhornListener` (defined in `pkg/smokescreen/listener.go`) which sends the Einhorn ack on `Accept`.

### `CountListeners() int`

Returns the number of listener file descriptors from `EINHORN_FD_COUNT`. Used by `GetListener` to bounds-check the index.

### `Ack() error`

Sends an acknowledgment to the Einhorn master indicating this worker is ready to serve. Uses the Unix domain socket at `EINHORN_SOCK_PATH`:

```go
func Ack() error {
    client, err := NewClientForPath(os.Getenv("EINHORN_SOCK_PATH"))
    defer client.Close()
    return client.SendRequest(&ClientAckRequest{
        Command: "worker:ack",
        Pid:     os.Getpid(),
    })
}
```

This ack is sent after the first successful `Accept()` on the inherited listener (see `einhornListener` in `pkg/smokescreen/listener.go`). The ack tells Einhorn that this worker is healthy and ready, so it can begin draining the old worker.

## client.go - Einhorn Master Communication

The `Client` type provides communication with the Einhorn master process over a Unix domain socket:

```go
type Client struct {
    socket net.Conn
    reader *bufio.Reader
    writer *bufio.Writer
}
```

### Protocol

Communication uses a YAML-encoded, URL-encoded line protocol:

1. Requests are marshaled to YAML
2. Newlines are percent-encoded (`%0A`) and percent signs are escaped (`%25`)
3. The encoded message is sent as a single line terminated by `\n`
4. Responses follow the same encoding

### Request Types

```go
// General command request
type ClientRequest struct {
    RequestId int    `yaml:"request_id,omitempty"`
    Command   string
    Args      []string `yaml:",omitempty"`
}

// Worker acknowledgment request
type ClientAckRequest struct {
    Command string  // "worker:ack"
    Pid     int     // Worker's PID
}
```

### Response Type

```go
type ClientResponse struct {
    RequestId int
    Message   string
    Wait      bool    // If true, expect another response
}
```

### Client Creation

```go
// From an existing socket
client := einhorn.NewClient(socket)

// From a socket path
client, err := einhorn.NewClientForPath("/tmp/einhorn-smokescreen.sock")

// From an Einhorn name (looks in TmpDir)
client, err := einhorn.NewClientForName("smokescreen")
// Connects to: /tmp/einhorn-smokescreen.sock
```

## Integration Point

In the [core proxy](../../pkg/smokescreen/README.md), `findListener` chooses between Einhorn and direct listening:

```go
func findListener(ip string, defaultPort uint16) (net.Listener, error) {
    if einhorn.IsWorker() {
        listener, err := einhorn.GetListener(0)
        return &einhornListener{Listener: listener}, err
    }
    return net.Listen("tcp", fmt.Sprintf("%s:%d", ip, defaultPort))
}
```

The `einhornListener` wrapper sends `Ack()` once on the first `Accept`, signaling readiness to the master.

## Related Documentation

- [Core Proxy](../../pkg/smokescreen/README.md#server-lifecycle-startwithconfig--runserver) - Where Einhorn listener is used
- [CLI](../../cmd/README.md) - `--listen-ip` and `--listen-port` are ignored under Einhorn
- [Root README](../../README.md) - Project overview
