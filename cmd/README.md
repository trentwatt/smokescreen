# cmd - Command-Line Interface

> **Navigation:** [Root](../README.md) | **cmd** | [Core Proxy](../pkg/smokescreen/README.md) | [ACL](../pkg/smokescreen/acl/v1/README.md) | [Connection Tracking](../pkg/smokescreen/conntrack/README.md) | [Metrics](../pkg/smokescreen/metrics/README.md) | [Host/Port](../pkg/smokescreen/hostport/README.md) | [Einhorn](../internal/einhorn/README.md)

This package is the command-line entry point for Smokescreen. It translates CLI flags and YAML configuration files into a `smokescreen.Config` struct, which the [core proxy engine](../pkg/smokescreen/README.md) uses to run.

## Package Structure

```
cmd/
  smokescreen.go          # CLI flag definitions and config builder
  integration_test.go     # Integration tests
  check_config/
    main.go               # Standalone config validation utility
```

## How It Works

### `NewConfiguration(args, logger)` - The Config Builder

`NewConfiguration` in `smokescreen.go` is the primary entry point. It uses the [urfave/cli](https://github.com/urfave/cli) library to parse command-line arguments and produce a fully initialized `*smokescreen.Config`.

The function follows a layered configuration strategy:

1. **Base config**: If `--config-file` is provided, the YAML file is loaded first via `smokescreen.LoadConfig()` (see [config_loader.go](../pkg/smokescreen/README.md#configuration-loading)). Otherwise, `smokescreen.NewConfig()` creates a config with secure defaults.
2. **CLI overrides**: Each CLI flag is checked with `c.IsSet()` and applied on top of the base config. This means CLI flags always take precedence over YAML values.
3. **Connection tracker**: If no `ConnTracker` was set (e.g., by an embedding application), a default one is created using the [conntrack](../pkg/smokescreen/conntrack/README.md) package.

```go
// Simplified flow
func NewConfiguration(args []string, logger *log.Logger) (*smokescreen.Config, error) {
    // 1. Parse --config-file or create default config
    // 2. Apply each CLI flag if set (listen-ip, listen-port, timeout, etc.)
    // 3. Set up subsystems: TLS, ACL, StatsD, Prometheus, rate limits
    // 4. Initialize connection tracker
    return config, nil
}
```

### CLI Flags

Flags are organized into several categories:

**Network & Listener:**
- `--listen-ip` / `--listen-port` - Bind address (ignored under [Einhorn](../internal/einhorn/README.md))
- `--timeout` - Connection timeout (default: 10s)
- `--proxy-protocol` - Enable PROXY protocol support

**IP Filtering:**
- `--deny-range` / `--allow-range` - CIDR-based IP rules (repeatable)
- `--deny-address` / `--allow-address` - Individual IP:port rules (repeatable)

These are parsed into `RuleRange` structs and fed to the [IP classification system](../pkg/smokescreen/README.md#ip-classification) in the core proxy.

**Access Control:**
- `--egress-acl-file` - Path to the YAML ACL file (see [ACL system](../pkg/smokescreen/acl/v1/README.md))
- `--disable-acl-policy-action` - Disable specific policies (e.g., `open`)

**TLS:**
- `--tls-server-bundle-file` - Server certificate + key (passed twice for backwards compatibility with combined PEM bundles)
- `--tls-client-ca-file` - Client CA for mTLS verification (repeatable)
- `--tls-crl-file` - Certificate Revocation Lists (repeatable)

**Metrics:**
- `--statsd-address` - StatsD endpoint (default: `127.0.0.1:8200`)
- `--expose-prometheus-metrics` / `--prometheus-endpoint` / `--prometheus-port` - Prometheus configuration

See the [Metrics README](../pkg/smokescreen/metrics/README.md) for details on what gets emitted.

**Rate Limiting:**
- `--max-concurrent-requests` - Concurrency cap (503 when exceeded)
- `--max-request-rate` / `--max-request-burst` - Token bucket rate limit (429 when exceeded)
- `--max-concurrent-connect-tunnels` - Long-lived CONNECT tunnel cap (429 when exceeded)

**DNS:**
- `--resolver-address` - Custom DNS resolver (IP:port)
- `--dns-timeout` - DNS resolution timeout (default: 5s)

**Connection Tracking:**
- `--stats-socket-dir` - Directory for the Unix domain socket used by the stats server
- `--stats-socket-file-mode` - Permissions for the stats socket

### Flag-to-Config Mapping

Each flag maps directly to a field on `smokescreen.Config`. For example:

| Flag | Config Field | Setup Method |
|------|-------------|--------------|
| `--listen-ip` | `Config.Ip` | Direct assignment |
| `--deny-range` | `Config.DenyRanges` | `Config.SetDenyRanges()` |
| `--egress-acl-file` | `Config.EgressACL` | `Config.SetupEgressAcl()` |
| `--statsd-address` | `Config.MetricsClient` | `Config.SetupStatsd()` |
| `--tls-server-bundle-file` | `Config.TlsConfig` | `Config.SetupTls()` |
| `--max-concurrent-requests` | `Config.MaxConcurrentRequests` | `Config.SetRateLimits()` |

## check_config Utility

The `cmd/check_config/` directory contains a standalone tool for validating Smokescreen configuration without starting the proxy:

```bash
go run ./cmd/check_config --config-file config.yaml --egress-acl-file acl.yaml
```

This calls `cmd.NewConfiguration()` and reports any errors. Useful in CI pipelines to catch configuration mistakes before deployment.

## Embedding Smokescreen

The `cmd` package is designed to be importable. If you need to customize Smokescreen (e.g., with a custom `RoleFromRequest` function), you import `cmd.NewConfiguration` and modify the returned config before passing it to `smokescreen.StartWithConfig`:

```go
package main

import (
    "github.com/stripe/smokescreen/cmd"
    "github.com/stripe/smokescreen/pkg/smokescreen"
)

func main() {
    conf, err := cmd.NewConfiguration(nil, nil)
    // ... customize conf.RoleFromRequest, etc.
    smokescreen.StartWithConfig(conf, nil)
}
```

See the [root README](../README.md#client-identification) for a complete example.

## Related Documentation

- [Root README](../README.md) - Project overview, full CLI reference, and usage examples
- [Core Proxy Engine](../pkg/smokescreen/README.md) - How `StartWithConfig` uses the config to run
- [ACL System](../pkg/smokescreen/acl/v1/README.md) - How `--egress-acl-file` is parsed and applied
- [Metrics](../pkg/smokescreen/metrics/README.md) - What `--statsd-address` and `--expose-prometheus-metrics` set up
- [Development.md](../Development.md) - How to run and test Smokescreen locally
