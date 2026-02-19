# metrics - Metrics Collection

> **Navigation:** [Root](../../../README.md) | [CLI](../../../cmd/README.md) | [Core Proxy](../README.md) | [ACL](../acl/v1/README.md) | [Connection Tracking](../conntrack/README.md) | **Metrics** | [Host/Port](../hostport/README.md) | [Einhorn](../../../internal/einhorn/README.md)

This package defines the metrics interface used throughout Smokescreen and provides two backend implementations: StatsD and Prometheus. All metric emission in the codebase goes through the `MetricsClientInterface`, allowing the backend to be swapped without changing any calling code.

## Package Structure

```
metrics/
  metrics.go              # Interface definition, metric names registry, helper functions
  statsd_metrics.go       # StatsD backend (DataDog client)
  prometheus_metrics.go   # Prometheus backend (scrape endpoint)
```

## MetricsClientInterface

The interface that all metrics backends implement:

```go
type MetricsClientInterface interface {
    AddMetricTags(string, map[string]string) error  // Add persistent tags to a metric
    Incr(string, float64) error                     // Increment counter
    IncrWithTags(string, map[string]string, float64) error  // Increment with ad-hoc tags
    Gauge(string, float64, float64) error           // Set gauge value
    Histogram(string, float64, float64) error       // Record histogram observation
    HistogramWithTags(string, float64, map[string]string, float64) error
    Timing(string, time.Duration, float64) error    // Record timing
    TimingWithTags(string, time.Duration, map[string]string, float64) error
    SetStarted()                                    // Locks persistent tag configuration
}
```

The `float64` parameter in `Incr`, `Gauge`, `Histogram`, and `Timing` is the sample rate (1.0 = emit every time, 0.5 = emit 50% of the time). For Prometheus, sample rate is ignored since Prometheus handles its own aggregation.

## Metric Registry

All known metric names are registered in a central slice in `metrics.go`. This registry serves two purposes:

1. It documents every metric Smokescreen emits
2. It controls which metrics can have persistent tags added via `AddMetricTags`

### Complete Metric Reference

#### ACL Decision Metrics

These are emitted by the [core proxy](../README.md#3-acl-decision-checkACLsForRequest) after every ACL check.

| Metric | Type | Tags | Emitted When |
|--------|------|------|-------------|
| `acl.allow` | Counter | `role`, `def_rule`, `project` | ACL allows the request |
| `acl.report` | Counter | `role`, `def_rule`, `project` | ACL allows but would deny under enforce |
| `acl.deny` | Counter | `role`, `def_rule`, `project` | ACL denies the request |
| `acl.decide_error` | Counter | - | `ACL.Decide()` returns an error |
| `acl.role_not_determined` | Counter | - | Client role cannot be extracted |
| `acl.unknown_error` | Counter | `role`, `def_rule`, `project` | Unknown ACL action returned |

#### Connection Metrics

These are emitted by [conntrack](../conntrack/README.md) when connections are established and closed.

| Metric | Type | Tags | Description |
|--------|------|------|-------------|
| `cn.atpt.total` | Counter | `success` | Connection attempt (success=true/false) |
| `cn.atpt.connect.err` | Counter | `type` | Connection failure detail (timeout/refused/reset/aborted) |
| `cn.atpt.connect.time` | Timing | - | Time to establish the outbound connection |
| `cn.close` | Counter | `role`, `project` | Connection closed |
| `cn.duration` | Histogram | `role`, `project` | Total connection lifetime (seconds) |
| `cn.bytes_in` | Histogram | `role`, `project` | Bytes received over the connection |
| `cn.bytes_out` | Histogram | `role`, `project` | Bytes sent over the connection |
| `cn.active_at_termination` | Counter | `role`, `project` | Active (non-idle) connection force-closed at shutdown |

#### Connection Success Rate Metrics

Only emitted if `ConnSuccessRateTracker` is configured (see [conntrack](../conntrack/README.md#connection-success-rate-tracking)).

| Metric | Type | Description |
|--------|------|-------------|
| `cn.atpt.distinct_domains` | Gauge | Unique domains seen in computation window |
| `cn.atpt.distinct_domains_success_rate` | Gauge | Percentage of domains with successful latest connection |

#### DNS Resolution Metrics

Emitted by `safeResolve` and `classifyAddr` in the [core proxy](../README.md#4-dns-resolution-saferesolve--resolvetcpaddr).

| Metric | Type | Description |
|--------|------|-------------|
| `resolver.attempts_total` | Counter | DNS resolution attempted |
| `resolver.errors_total` | Counter | DNS resolution failed |
| `resolver.lookup_time` | Timing | DNS lookup duration (sampled at 50%) |
| `resolver.allow.default` | Counter | Resolved IP is public internet (allowed) |
| `resolver.allow.user_configured` | Counter | Resolved IP is in user's AllowRanges |
| `resolver.deny.not_global_unicast` | Counter | Resolved IP is not global unicast |
| `resolver.deny.private_range` | Counter | Resolved IP is a private range |
| `resolver.deny.user_configured` | Counter | Resolved IP is in user's DenyRanges |

#### Rate Limiting Metrics

Emitted by the [rate limiter and tunnel limiter](../README.md#rate-limiting).

| Metric | Type | Description |
|--------|------|-------------|
| `requests.rate_limited` | Counter | Request rejected by token bucket rate limiter |
| `requests.concurrency_limited` | Counter | Request rejected by concurrency limiter |
| `requests.concurrent` | Gauge | Current number of in-flight requests (sampled every 10th) |
| `tunnels.concurrency_limited` | Counter | CONNECT tunnel rejected by tunnel limiter |

## StatsD Backend

`StatsdMetricsClient` wraps the DataDog StatsD client (`github.com/DataDog/datadog-go`):

```go
type StatsdMetricsClient struct {
    metricsTags  map[string][]string    // Persistent tags per metric
    statsdClient statsd.ClientInterface // DataDog client (or NoOpClient)
    started      atomic.Value           // Locks tag mutation after startup
}
```

### Initialization

```go
// With a real StatsD server
client, err := metrics.NewStatsdMetricsClient("127.0.0.1:8200", "smokescreen")

// No-op client (when no StatsD is available)
client := metrics.NewNoOpMetricsClient()
```

Both initialize the `metricsTags` map with empty tag slices for every registered metric name.

### Persistent Tags

`AddMetricTags` lets you attach tags that are automatically included on every emission of a metric. This must be done **before** `SetStarted()` is called (i.e., before the proxy starts serving):

```go
client.AddMetricTags("acl.allow", map[string]string{
    "environment": "production",
    "region":      "us-east-1",
})
```

After `SetStarted()`, `AddMetricTags` returns an error. This prevents race conditions from concurrent tag mutations during operation.

### Tag Format

Tags are formatted as `key:value` strings for StatsD:

```go
// IncrWithTags("acl.allow", {"role": "my-service", "def_rule": "false"}, 1)
// Emits: acl.allow with tags ["role:my-service", "def_rule:false"]
```

## Prometheus Backend

`PrometheusMetricsClient` exposes metrics via an HTTP scrape endpoint:

```go
type PrometheusMetricsClient struct {
    endpoint    string
    metricsTags map[string]map[string]string
    counters    map[string]prometheus.CounterVec
    gauges      map[string]prometheus.GaugeVec
    histograms  map[string]prometheus.HistogramVec
    timings     map[string]prometheus.HistogramVec
}
```

### Initialization

```go
client, err := metrics.NewPrometheusMetricsClient("/metrics", "9810", "0.0.0.0")
```

This starts an HTTP server on the specified address/port and registers the Prometheus handler at the endpoint. Metrics are created lazily on first use via `promauto`.

### Metric Name Sanitization

Prometheus doesn't allow dots in metric names, so `sanitisePrometheusMetricName` replaces `.` with `_`:

```
acl.allow           → acl_allow
cn.atpt.total       → cn_atpt_total
resolver.lookup_time → resolver_lookup_time
```

### Lazy Metric Creation

Prometheus metrics (counters, gauges, histograms) are created on first use with a double-check locking pattern:

```go
func (mc *PrometheusMetricsClient) incrementPrometheusCounter(metric string, tags map[string]string) {
    mc.mu.RLock()
    counter, ok := mc.counters[metric]
    mc.mu.RUnlock()

    if ok {
        counter.With(tags).Inc()
        return
    }

    mc.mu.Lock()
    // Double-check: another goroutine may have created it
    if counter, ok = mc.counters[metric]; !ok {
        counter = *promauto.NewCounterVec(prometheus.CounterOpts{Name: metric}, mapKeys(tags))
        mc.counters[metric] = counter
    }
    mc.mu.Unlock()
    counter.With(tags).Inc()
}
```

This means the label set for a Prometheus metric is determined by the tags of its first emission. All subsequent emissions must use the same label keys.

### Timing Metrics

Prometheus timing metrics are stored as histograms with a `_timer` suffix to distinguish them from value histograms:

```
resolver.lookup_time → resolver_lookup_time_timer (histogram, milliseconds)
cn.duration          → cn_duration (histogram, seconds)
```

## Connection Error Reporting

`ReportConnError` in `metrics.go` classifies `net.Error` types and emits a tagged `cn.atpt.connect.err` metric:

| Error Type | Tag Value |
|------------|-----------|
| Timeout | `timeout` |
| Connection refused (ECONNREFUSED) | `refused` |
| Connection reset (ECONNRESET) | `reset` |
| Connection aborted (ECONNABORTED) | `aborted` |
| Other net.Error | `unknown` |
| Not a net.Error | (no metric emitted) |

## Tag Value Sanitization

`SanitizeTagValue` prevents injection attacks in metric tags by removing dangerous characters:

```go
func SanitizeTagValue(value string) string {
    // Removes: | @ # : " } { \ and control characters
    dangerousChars := regexp.MustCompile(`[|@#:"}{\\[:cntrl:]]`)
    return dangerousChars.ReplaceAllString(value, "_")
}
```

This is applied to `role` and `project` tags before emission, since these values come from client certificates and could contain injection payloads.

## Related Documentation

- [Root README](../../../README.md#rate-limiting) - Metrics configuration (StatsD address, Prometheus flags)
- [CLI](../../../cmd/README.md) - `--statsd-address`, `--expose-prometheus-metrics` flags
- [Core Proxy](../README.md) - Where metrics are emitted throughout the request lifecycle
- [Connection Tracking](../conntrack/README.md) - Connection metrics emitted on close
- [ACL](../acl/v1/README.md) - ACL decision outcomes that generate metrics
