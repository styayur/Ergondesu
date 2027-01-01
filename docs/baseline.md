# Reviewed Baseline

Ergondesu does not treat zero findings as the goal. A reviewed baseline lets CI
separate known debt from new regressions while keeping every accepted finding
visible.

## File

The default baseline is `.codeforge/baseline.json`. This abbreviated example shows an older entry. Its rule version is stale under v2, and its fingerprints are placeholders.

```json
{
  "schema_version": 1,
  "codeforge_version": "0.2.1",
  "entries": [
    {
      "fingerprint": "sha256...",
      "structural_fingerprint": "sha256...",
      "context_fingerprint": "sha256...",
      "rule_id": "RS-CORRECTNESS-001",
      "path": "src/example.rs",
      "symbol": "read_value",
      "context_hash": "sha256...",
      "disposition": "accepted",
      "reason": "Documented invariant makes the panic unreachable.",
      "first_seen": "2026-10-03T00:00:00Z",
      "last_reviewed": "2026-10-03T00:00:00Z",
      "rule_version": "0.2.1",
      "lifecycle": "active"
    }
  ]
}
```

Paths are repository-relative. Baselines must not contain home paths,
usernames, machine identifiers, secrets, or environment values.

## Fingerprints

Fingerprints use layered identity:

1. `EXACT`: rule, relative path, symbol/message, and nearby context hash.
2. `STRUCTURAL`: rule, symbol, and normalized message; survives line shifts and
   reliable file renames.
3. `CONTEXT_RELOCATED`: rule, normalized message, and nearby context hash.

If more than one baseline entry can match, Ergondesu returns
`AMBIGUOUS_BASELINE_MATCH` and refuses to auto-suppress.

## Lifecycle

- `ACTIVE`: matched by the current finding set.
- `STALE`: rule version changed and suppression must be reviewed.
- `RESOLVED`: the finding no longer appears.
- `AMBIGUOUS`: multiple candidates prevent a safe match.

## Commands

```bash
ergondesu baseline show --file .codeforge/baseline.json
ergondesu baseline review --path . --file .codeforge/baseline.json
ergondesu baseline review --path . --file .codeforge/baseline.json --include-fixtures
ergondesu baseline accept --path . --file .codeforge/baseline.json --finding "$fingerprint" --reason "..."
ergondesu baseline false-positive --path . --file .codeforge/baseline.json --finding "$fingerprint" --reason "..."
ergondesu baseline unreview --path . --file .codeforge/baseline.json --finding "$fingerprint" --reason "Needs another review"
ergondesu baseline prune --path . --file .codeforge/baseline.json
ergondesu baseline prune --path . --file .codeforge/baseline.json --complete-scan --apply
ergondesu baseline migrate --from legacy.json --to .codeforge/baseline.json
```

Run these examples from the project root. Set the shell variable `fingerprint` to the reviewed value first. Choose one action and supply a specific reason. The CLI requires `--reason` even for `unreview`, which clears the stored reason. Write operations need [host permission](SECURITY.md) and a JSON target inside the authorized workspace. Baseline writes are explicit. Audit, review, and CI are read-only with respect
to the baseline.

`prune` re-evaluates current diagnostics and is a dry run unless `--apply` is
provided. It removes only entries classified as `Resolved`; `Stale` entries are
reported and retained for review. `--apply` additionally requires
`--complete-scan` and a complete all-file review with no language filter and no
unavailable relevant lint engine. Ambiguous matches, partial scans, changed-file
scopes or unavailable analyzers block the entire write. Use `--include-fixtures`
when the reviewed baseline intentionally contains fixture findings.

Rule staleness compares `rule_version` with the explicit CodeForge rule
semantics version, not the software package version. A missing diagnostic is only
treated as resolved when the scan evidence establishes complete evaluation.
