# Ergondesu — Agent Engineering Infrastructure

[Genesis 2.0 changes and compatibility notes (中文)](docs/genesis/INTEGRATION.md)

Use Ergondesu to scan a local project, preview a proposed change and check the result. The built-in analysis works offline. Ergondesu continues CodeForge Engine and records which changes were authorized and applied.

The CLI and Model Context Protocol (MCP) server ship in separate archives. Point your MCP client at the absolute path to `ergondesu-mcp`. Language servers require separate configuration and execution grants.

[Download latest](https://github.com/styayur/Ergondesu/releases/latest) · [v2.0.1 release notes](docs/releases/v2.0.1.md) · [Guides](docs/README.md) · [简体中文](README.zh-CN.md)

[![CI](https://github.com/styayur/Ergondesu/actions/workflows/ci.yml/badge.svg)](https://github.com/styayur/Ergondesu/actions/workflows/ci.yml)
[![Security](https://github.com/styayur/Ergondesu/actions/workflows/security.yml/badge.svg)](https://github.com/styayur/Ergondesu/actions/workflows/security.yml)

When upgrading, back up `.codeforge.toml` and `.codeforge/`. Use the same installer family to keep the desktop installation identity. MCP clients can set `start_operation: true` on inspection and pass the same `operation_id` through preview, apply, verification and export. Running verification with a receipt needs Execute and Write. Transaction history contains original source. Inspect exports before sharing.

## First scan

Download the Windows or Linux x86-64 CLI archive. Compare its SHA-256 with
`checksums.txt` and [verify GitHub build provenance](docs/releases/v2.0.1.md)
before extracting `ergondesu` to a directory on your PATH. The Windows CLI
is unsigned. Check installer signatures separately. The v2 CLI archive includes only the new command name.
Desktop packages require WebView2 on Windows or WebKitGTK on Linux.
Install optional [language tools](docs/ENGINES.md) separately.

Run these commands in a trusted repository.

```sh
ergondesu --version
ergondesu scan .
ergondesu review . --json
```

Use the JSON report to inspect findings alongside the source. To share results
with a SARIF consumer, run `ergondesu review . --sarif > ergondesu.sarif`.
Review paths, source excerpts and tool output before sharing reports.

## From finding to patch

- Preview candidates with `ergondesu refactor .` and inspect the diff before
  [applying a transaction](docs/transformation-safety.md).
- Review project commands before running `ergondesu verify .`. A successful
  check establishes only what it tested. [Evidence](docs/EVIDENCE_MODEL.md)
  distinguishes skipped checks, heuristic suggestions and test results.
- Review a [baseline](docs/baseline.md) before using it in CI.
  [Fleet](docs/FLEET.md) handles each repository independently.
  Publishing to GitHub requires explicit PR mode.

[Context and impact](docs/source-context.md) use bounded heuristics.
Treat [external SARIF](docs/SARIF.md) as untrusted. The experimental CodeQL
adapter still needs real integration testing.

## Trust boundaries

Tool discovery may run version probes. External commands inherit host permissions
and can write files and access the network, and run without an OS sandbox.
No account, telemetry or hosted model is required.

Writes, verification commands and publication require
[host authorization](docs/genesis/SECURITY_MODEL.md). Workspace policy can only
restrict it. Check the [security guide](docs/SECURITY.md) for details and
[report vulnerabilities privately](SECURITY.md).

## Development

From a v2.0.1 checkout, install the CLI on your Cargo path or build both tools locally. Source builds also provide the legacy names `codeforge` and `codeforge-mcp`. The Rust SDK lives in `crates/ergondesu-sdk`.

```sh
cargo install --locked --path crates/codeforge-cli
# Or build both tools under target/debug
cargo build --locked -p ergondesu-cli -p ergondesu-mcp
```

See [Architecture](docs/ARCHITECTURE.md), [Development](docs/DEVELOPMENT.md),
[Contributing](CONTRIBUTING.md) and the [changelog](CHANGELOG.md).

[Apache-2.0](LICENSE) · [Notice](NOTICE) · [Third-party licenses](THIRD_PARTY_LICENSES.md) · [License history](docs/LICENSE_HISTORY.md)
