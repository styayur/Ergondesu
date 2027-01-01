# SARIF integration

## Export diagnostics

```bash
ergondesu review . --sarif > codeforge.sarif
ergondesu ci . --changed --baseline .codeforge/baseline.json --fail-on new --sarif regressions.sarif --new-only
```

The first command redirects stdout through your shell. The second runs CI checks and needs host Write permission for its workspace-relative SARIF file. See [regression CI](regression-ci.md).

Ergondesu serializes standard SARIF 2.1.0 camelCase fields. Earlier
CodeForge exports, including v0.2.2, may contain legacy snake_case fields; do not
assume an older binary has the current wire-format fix. Baselines classify
findings independently of whether they are exported.

## Import external evidence (experimental)

```bash
ergondesu import-sarif report.sarif --root . --language rust
```

This reads a supplied report and emits JSON without running its producer.
It accepts standard and legacy field forms. Code-flow/thread-flow locations
retain their diagnostic association; they are static producer evidence, not an
observed execution trace or semantic repair proof. Imported fixes receive no
authority to apply edits.

The importer bounds input to 16 MiB, 10,000 findings and 100,000 path steps.
Unsupported URI bases are rejected except `%SRCROOT%`, which means the supplied
root. Existing absolute files must canonicalize within that root. Artifact-index
only and logical-only finding locations are unsupported. Unsupported path steps
produce warnings. Byte offsets are unknown; producer line/column positions are
not validated against a source revision.

## Optional CodeQL process

The explicit `ergondesu codeql` command uses a user-supplied executable, existing
database and local queries. It does not install CodeQL, create databases or join
the default scan path. A real CodeQL installation was unavailable for integration
testing; fake-CLI tests validate argument handling and failure behavior only.
See [External analysis](external-analysis.md) for commands, limits and licensing.

Treat source paths and report text as sensitive. See [Evidence Model](EVIDENCE_MODEL.md)
and [Security](SECURITY.md) before publishing reports.
