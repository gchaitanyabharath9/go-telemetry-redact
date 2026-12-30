# AGENTS.md

`go-telemetry-redact` redacts secrets from log text, JSON logs and attributes, and runs a small mutual-TLS relay. Go 1.27.5+, standard library only.

## Build, test, lint

```
gofmt -l .                 # must print nothing
go vet ./...
go test -race ./...        # -race needs cgo (gcc) on Windows
go build -o go-telemetry-redact ./cmd/go-telemetry-redact
go test -run '^$' -fuzz '^FuzzScrubSpan$' -fuzztime 30s ./pkg/otelscrub
go test -run '^$' -fuzz '^FuzzScrubJSON$' -fuzztime 30s ./pkg/otelscrub
go test -run '^$' -fuzz '^FuzzScrubJSONLines$' -fuzztime 30s ./cmd/go-telemetry-redact
docker build -t gtr:e2e . && bash docker/e2e.sh gtr:e2e   # Linux host
```

CI (`ci.yml`) also reports coverage; `docker.yml` builds, tests and publishes the image; `codeql.yml` and `scorecard.yml` run as well.

## Scan

Tools recorded in [SECURITY.md](SECURITY.md): Gitleaks and TruffleHog (secrets, full history), Trivy and OSV-Scanner (dependencies and configuration) and Semgrep `p/default` (static analysis), plus `gosec` and `govulncheck`.
A scan finds known patterns; it does not show that the code has no flaws.

## Layout

- `pkg/otelscrub/`: redaction rules, JSON walking, `slog` handler.
- `pkg/mtlsrelay/`: mutual-TLS TCP relay.
- `cmd/go-telemetry-redact/`: `scrub`, `relay` and `version` commands.
- `docker/e2e.sh`, `Dockerfile`: container image and its end-to-end checks.

## Rules for AI agents

- Work on a branch. Do not push, merge, tag, release or publish without the maintainer's approval.
- Add a test for every behaviour change. Do not remove or weaken tests to get a pass.
- Report a check you did not run as "not run". Do not claim the code is secure or free of alerts.
- Say "mapped to" a standard, never "compliant with".
- No secrets, real personal data, or employer or client names in code, tests or docs; use made-up data.
- Standard library only; discuss before adding a dependency.
- Fixtures use `example.com` and `AKIAIOSFODNN7EXAMPLE`; tests use no network beyond `127.0.0.1`.
- Relay events must never carry payload bytes or key material.
