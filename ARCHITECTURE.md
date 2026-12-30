# Architecture

Two independent packages behind one CLI.

```
stdin -> cmd/go-telemetry-redact scrub -> pkg/otelscrub -> stdout
client --mTLS--> cmd ... relay -> pkg/mtlsrelay --TCP--> one upstream
```

- `pkg/otelscrub`: `New(Config)` builds a `Scrubber`; `ScrubSpan`, `ScrubAttributes`, `ScrubJSON` use the default one. `NewHandler` wraps a `slog.Handler` so values are scrubbed before writing.
- `pkg/mtlsrelay`: `Listen(Config)` requires a client certificate verified against `Config.ClientCAs` (TLS 1.2 or newer), with connection, handshake, dial and idle limits.
- `cmd/go-telemetry-redact`: flag parsing, line-by-line scrubbing that keeps line endings, relay shutdown on SIGINT or SIGTERM.

## Trust boundaries

- Log input is untrusted; redaction is pattern-based and can miss secrets (see Limitations in the README).
- The relay's upstream connection is plain TCP; authorisation stops at certificate chain verification and there is no revocation checking.
