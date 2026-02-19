# acl/v1 - Access Control List System

> **Navigation:** [Root](../../../../README.md) | [CLI](../../../../cmd/README.md) | [Core Proxy](../../README.md) | **ACL** | [Connection Tracking](../../conntrack/README.md) | [Metrics](../../metrics/README.md) | [Host/Port](../../hostport/README.md) | [Einhorn](../../../../internal/einhorn/README.md)

This package implements Smokescreen's hostname-based access control. It determines whether a given service (identified by its "role") is allowed to access a particular destination host through the proxy.

## Package Structure

```
acl/v1/
  acl.go           # Core decision engine, rule matching, domain glob validation
  policy.go        # EnforcementPolicy and DecisionResult types
  loader.go        # Loader interface
  yaml_loader.go   # YAML configuration parser
  testdata/        # Sample ACL configurations for testing
```

## Core Concepts

### Enforcement Policies

Every ACL rule has one of three enforcement policies, defined in `policy.go`:

```go
const (
    Open    EnforcementPolicy = iota + 1  // Allow all traffic
    Report                                 // Allow all, warn on unlisted
    Enforce                                // Deny unlisted traffic
)
```

| Policy | Listed domain | Unlisted domain | Use case |
|--------|:------------:|:---------------:|----------|
| **Open** | Allow | Allow | Services that need unrestricted egress |
| **Report** | Allow | Allow + warn (`AllowAndReport`) | Migration: find what domains to allowlist |
| **Enforce** | Allow | **Deny** | Production: strict allowlist |

Policies can be globally disabled via `--disable-acl-policy-action` (e.g., to forbid `open` in production). If a rule uses a disabled policy, the ACL fails to load.

### Decision Results

`DecisionResult` in `policy.go` represents the final verdict:

```go
const (
    Allow          DecisionResult = iota  // Allowed
    AllowAndReport                        // Allowed but would be denied under Enforce
    Deny                                  // Denied
)
```

The [core proxy](../../README.md) maps these to:
- `Allow` -> proxy the request, emit `acl.allow` metric
- `AllowAndReport` -> proxy the request, emit `acl.report` metric, set `enforce_would_deny=true` in logs
- `Deny` -> reject with `407 Proxy Authentication Required`, emit `acl.deny` metric

### Rules

Each service has a `Rule`:

```go
type Rule struct {
    Project            string             // Owning team/project
    Policy             EnforcementPolicy  // open/report/enforce
    DomainGlobs        []string           // Allowed destination domains
    MitmDomains        []MitmDomain       // Domains with MITM interception config
    ExternalProxyGlobs []string           // Allowed upstream proxy hostnames
}
```

### Domain Globs

Domain globs define which hostnames a service can access. They support a restricted wildcard syntax:

| Pattern | Matches | Does Not Match |
|---------|---------|----------------|
| `example.com` | `example.com` | `sub.example.com` |
| `*.example.com` | `sub.example.com`, `a.b.example.com` | `example.com` (root) |

**Restrictions enforced by `ValidateDomainGlob`:**
- Wildcard only at the beginning: `*.example.com` (valid)
- Must be a full subdomain prefix: `*example.com` (invalid - missing dot)
- No mid-string wildcards: `api.*.example.com` (invalid)
- No suffix wildcards: `example.*` (invalid)
- Domains must be in Punycode (ASCII): `xn--xmple-9ua.com` not `exämple.com`
- Cannot be catch-all: `*` or `*.` (invalid)

Validation uses the [hostport](../../hostport/README.md) package's `NormalizeHost` to ensure canonical form.

### MITM Configuration

When a domain appears in `MitmDomains`, the proxy terminates TLS and inspects HTTP traffic:

```go
type MitmDomain struct {
    Domain                      string            // Must also be in DomainGlobs
    AddHeaders                  map[string]string  // Headers injected into requests
    DetailedHttpLogs            bool               // Log full HTTP request info
    DetailedHttpLogsFullHeaders []string           // Which headers to log unredacted
}
```

A MITM domain **must** also appear in the rule's `DomainGlobs`. The `Validate` method enforces this.

## Decision Engine

### `Decide(service, host, connectProxyHost) (Decision, error)`

This is the entry point called by the [core proxy](../../README.md#3-acl-decision-checkACLsForRequest) for every request. The algorithm:

```
1. Find the Rule for the service
   └─ If no rule found AND no DefaultRule → Deny ("no rule matched")
   └─ If no rule found but DefaultRule exists → use DefaultRule (Decision.Default = true)

2. If connectProxyHost is set (client wants to use an upstream proxy):
   └─ Check if proxy hostname matches any ExternalProxyGlob
   └─ If no match → Deny ("connect proxy host not allowed in rule")

3. Check if host matches any of the Rule's DomainGlobs:
   └─ If match → Allow
      └─ Also check MitmDomains for MITM config
   └─ If no match → continue to step 4

4. Check Global Deny List:
   └─ If host matches → Deny ("host matched rule in global deny list")

5. Check Global Allow List:
   └─ If host matches → Allow ("host matched rule in global allow list")

6. Apply the Rule's Policy:
   └─ Open    → Allow
   └─ Report  → AllowAndReport
   └─ Enforce → Deny
```

**Priority summary (highest to lowest):**
1. Service rule's `DomainGlobs` (always wins)
2. Global deny list (overrides policy)
3. Global allow list (overrides policy)
4. Service rule's enforcement policy (fallback)

This means a domain explicitly listed in a service's `DomainGlobs` will be allowed even if it appears in the `GlobalDenyList`. This is by design - per-service allowlists represent intentional configuration.

### `HostMatchesGlob(host, domainGlob) bool`

Performs the actual domain matching. Both the host and the glob are normalized to ASCII/Punycode via [hostport.NormalizeHost](../../hostport/README.md), lowercased, and trailing dots are stripped before comparison.

For wildcard globs (`*.example.com`), the function checks if the host ends with `.example.com` (subdomain match). The root domain `example.com` does **not** match `*.example.com`.

## YAML Configuration

The `YAMLLoader` parses ACL configuration files. The format:

```yaml
version: v1  # Required, must be "v1"

services:
  - name: webhook-service         # Service identifier (matches role)
    project: integrations          # Owning team
    action: enforce                # open | report | enforce
    allowed_domains:
      - webhook.example.com
      - "*.webhook.example.com"
    allowed_external_proxies:      # Optional: upstream proxies this service may use
      - "proxy.internal.com"
    mitm_domains:                  # Optional: domains to MITM
      - domain: webhook.example.com  # Must also be in allowed_domains
        add_headers:
          X-Webhook-Version: "v2"
        detailed_http_logs: true
        detailed_http_logs_full_headers:
          - User-Agent

default:                           # Optional: fallback rule for unknown services
  project: security
  action: report
  allowed_domains:
    - trusted.example.com

global_allow_list:                 # Optional: allowed for ALL services
  - always-ok.example.com

global_deny_list:                  # Optional: denied for ALL services
  - malicious.example.com
```

### Loading Process

```
YAMLLoader.Load()
  → Read and parse YAML file
  → Verify version == "v1"
  → YAMLConfig.Load()
    → For each service: parse action → EnforcementPolicy, create Rule, call ACL.Add()
    → Parse default rule
    → Set global allow/deny lists
  → Return *ACL
```

The `ACL.Add()` method validates each rule (domain globs, policy) and rejects duplicates. After loading, `ACL.Validate()` runs a full validation pass over all rules, global lists, and disabled policies.

### Loader Interface

```go
type Loader interface {
    Load() (*ACL, error)
}
```

The `Loader` interface allows alternative ACL sources. `YAMLLoader` is the built-in implementation, but you could implement a database-backed or API-backed loader by satisfying this interface.

## ACL Struct

```go
type ACL struct {
    Rules            map[string]Rule       // service name → rule
    DefaultRule      *Rule                 // fallback (nil if not set)
    GlobalDenyList   []string              // domains denied everywhere
    GlobalAllowList  []string              // domains allowed everywhere
    DisabledPolicies []EnforcementPolicy   // policies that cannot be used
}
```

The `ACL` also embeds `*logrus.Logger` for logging warnings (e.g., "no default rule set").

## Test Data

The `testdata/` directory contains sample configurations used in unit tests:

| File | Description |
|------|-------------|
| `sample_config.yaml` | Basic services with enforce/report/open policies |
| `sample_config_with_global.yaml` | Includes global allow/deny lists |
| `mitm_config.yaml` | MITM domain configuration |
| `sample_default_bypass_config.yaml` | Service-level domain overriding global deny |
| `no_default.yaml` | Config without a default rule |
| `broken_config.yaml` | Intentionally invalid for error testing |
| `unknown_action.yaml` | Invalid policy action |
| `contains_invalid_glob.yaml` | Invalid wildcard patterns |

## Related Documentation

- [Root README](../../../../README.md#hostname-acls) - ACL user documentation and examples
- [Core Proxy](../../README.md#3-acl-decision-checkACLsForRequest) - How the proxy calls `Decide()`
- [CLI](../../../../cmd/README.md) - `--egress-acl-file` and `--disable-acl-policy-action` flags
- [Host/Port](../../hostport/README.md) - Punycode normalization used by `HostMatchesGlob`
- [Metrics](../../metrics/README.md) - ACL decision metrics (`acl.allow`, `acl.deny`, `acl.report`)
