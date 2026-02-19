# hostport - Host and Port Parsing

> **Navigation:** [Root](../../../README.md) | [CLI](../../../cmd/README.md) | [Core Proxy](../README.md) | [ACL](../acl/v1/README.md) | [Connection Tracking](../conntrack/README.md) | [Metrics](../metrics/README.md) | **Host/Port** | [Einhorn](../../../internal/einhorn/README.md)

This package provides hostname normalization and port parsing used throughout Smokescreen. Its primary job is converting hostnames into a canonical ASCII (Punycode) form so that ACL matching, logging, and DNS resolution all operate on consistent representations.

## Package Structure

```
hostport/
  hostport.go       # HostPort type, normalization functions
  hostport_test.go  # Unit tests
```

## The HostPort Type

```go
type HostPort struct {
    Host string  // Normalized hostname or IP address
    Port int     // Port number, or NoPort (-1) if unset
}
```

`HostPort` is returned by the parsing functions and used by the [core proxy](../README.md) to represent the destination of a proxy request. Key methods:

| Method | Description |
|--------|-------------|
| `IsIP()` | True if `Host` is an IP address (v4 or v6) |
| `IsFQDN()` | True if `Host` is an IP or ends with `.` |
| `FQDN()` | Returns `Host` with trailing dot appended (if not already present) |
| `String()` | Returns `host:port` (empty string if either is missing) |

## Parsing Functions

### `New(s, forceFQDN) (HostPort, error)`

Parses a colon-separated `host:port` string (the "authority-form" per [RFC 7230 Section 5.3.3](https://datatracker.ietf.org/doc/html/rfc7230#section-5.3.3)). The port is required.

Used by the [core proxy](../README.md) for CONNECT requests where the client sends `CONNECT host:port HTTP/1.1`.

```go
hp, err := hostport.New("example.com:443", false)
// hp.Host = "example.com", hp.Port = 443

hp, err := hostport.New("xn--e1afmapc.xn--p1ai:80", false)
// hp.Host = "xn--e1afmapc.xn--p1ai", hp.Port = 80

hp, err := hostport.New("[2001:db8::1]:443", false)
// hp.Host = "2001:db8::1", hp.Port = 443
```

### `NewWithScheme(s, scheme, forceFQDN) (HostPort, error)`

Parses a bare host or `host:port` string, falling back to the scheme's default port if no port is provided. Uses `net.LookupPort` for scheme-to-port mapping.

Used by the [core proxy](../README.md) for traditional HTTP proxy requests where the client sends `GET http://host/path`.

```go
hp, err := hostport.NewWithScheme("example.com", "https", false)
// hp.Host = "example.com", hp.Port = 443

hp, err := hostport.NewWithScheme("example.com:8080", "https", false)
// hp.Host = "example.com", hp.Port = 8080

hp, err := hostport.NewWithScheme("2001:db8::1", "http", false)
// hp.Host = "2001:db8::1", hp.Port = 80  (bare IPv6 handled specially)
```

### `HasPort(s) bool`

Returns true if the string contains a port number. Handles IPv6 addresses correctly by checking that the last `:` appears after any closing bracket `]`.

## Normalization

### `NormalizeHost(s, forceFQDN) (string, error)`

This is the core normalization function. It's called by both parsing functions and directly by the [ACL system](../acl/v1/README.md) for domain glob validation and matching.

**For IP addresses:**
Returns the canonical `net.IP.String()` representation. This normalizes equivalent IPv6 forms (e.g., `2001:DB8::` and `2001:db8::` both become `2001:db8::`).

**For domain names:**

1. **Punycode conversion**: Uses the `golang.org/x/net/idna` package to convert internationalized domain names to ASCII. For example, `münchen.de` becomes `xn--mnchen-3ya.de`.

2. **Lowercase**: DNS is case-insensitive, so everything is lowercased.

3. **Character validation**: After Punycode conversion, the domain is checked against a restricted character set:
   ```
   abcdefghijklmnopqrstuvwxyz0123456789.-_
   ```
   This is based on [RFC 1034](https://tools.ietf.org/html/rfc1034) with the addition of underscore (`_`), which is technically non-standard but widely used in practice (e.g., `_dmarc.example.com`).

4. **FQDN**: If `forceFQDN` is true, a trailing dot is appended.

**Custom IDNA profile:**

The standard `idna.Lookup` profile rejects underscores. Since underscores are common in real-world DNS, this package creates a custom profile with `idna.StrictDomainName(false)`:

```go
idnaProfile := idna.New(
    idna.MapForLookup(),
    idna.BidiRule(),
    idna.StrictDomainName(false),  // Allow underscores
)
```

### `NormalizePort(s) (int, error)`

Converts a string port number to an integer, validating it's in the range 0-65535.

## Where Normalization Is Used

1. **ACL domain glob validation** ([`acl.ValidateDomainGlob`](../acl/v1/README.md#domain-globs)): Ensures ACL entries are in canonical form. If a domain is not normalized (e.g., `München.de` instead of `xn--mnchen-3ya.de`), the ACL fails to load with an error message suggesting the correct form.

2. **ACL domain matching** ([`acl.HostMatchesGlob`](../acl/v1/README.md#hostmatchesglob)): Both the request host and the ACL glob are normalized before comparison, ensuring case-insensitive and encoding-independent matching.

3. **Request destination parsing** ([core proxy](../README.md)): Every incoming request's host is parsed through `New` or `NewWithScheme`, producing a normalized `HostPort` that's used for ACL checks, DNS resolution, and logging.

## Examples

```go
// Punycode normalization
NormalizeHost("münchen.de", false)      // "xn--mnchen-3ya.de", nil
NormalizeHost("EXAMPLE.COM", false)     // "example.com", nil
NormalizeHost("_dmarc.example.com", false) // "_dmarc.example.com", nil

// IPv6 normalization
NormalizeHost("2001:DB8::", false)       // "2001:db8::", nil
NormalizeHost("::FFFF:192.168.1.1", false) // "192.168.1.1", nil  (mapped to IPv4)

// FQDN mode
NormalizeHost("example.com", true)       // "example.com.", nil
NormalizeHost("example.com.", true)      // "example.com.", nil  (already FQDN)

// Errors
NormalizeHost("exam ple.com", false)     // error: invalid domain
NormalizeHost("", false)                 // "", nil  (empty is valid)
```

## Related Documentation

- [ACL System](../acl/v1/README.md#domain-globs) - Domain glob validation and matching using NormalizeHost
- [Core Proxy](../README.md#1-context-creation-newcontext) - Destination parsing with New/NewWithScheme
- [Root README](../../../README.md#hostname-acls) - User-facing documentation on domain format requirements
