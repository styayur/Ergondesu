# Toolchain Doctor

```bash
ergondesu doctor
ergondesu fleet doctor --config fleet.toml
ergondesu doctor --json
```

The doctor reports:

- tool id
- required language/capability
- detected or missing
- normalized executable path
- local version when available
- install hint

`doctor` does not install tools, modify `PATH` or require administrator access. It can run version probes and check PSScriptAnalyzer through PowerShell. Review local executables before running it. Missing tools such as Dart,
Flutter, or PSScriptAnalyzer are reported as tool gaps instead of source
findings.

Evidence bundles also write `tools.json` with the same toolchain snapshot.
