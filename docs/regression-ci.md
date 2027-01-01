# Regression-Only CI

CI reads the reviewed baseline without changing it. It requests external analysis and runs verification. Review the tools and commands before granting execution. The SARIF output needs [Write permission](SECURITY.md) in the workspace.

```bash
ergondesu ci \
  --changed \
  --baseline .codeforge/baseline.json \
  --fail-on new \
  --sarif codeforge.sarif
```

The comparison reports:

```text
NEW
KNOWN_ACCEPTED
KNOWN_FALSE_POSITIVE
HUMAN_REVIEW
RESOLVED
STALE_BASELINE
AMBIGUOUS_BASELINE_MATCH
```

With a baseline, `--fail-on new` fails on new findings and `--fail-on any` fails on all findings. Without a baseline, any finding fails CI. Failed syntax, build or test checks also fail CI independently of the findings policy. CI never accepts findings,
updates the baseline, or prunes stale entries.

Use `--new-only` with a baseline to restrict SARIF output to new regressions. Without a baseline there is no comparison, so this filter produces an empty selection. Use `--json` to inspect assessments alongside diagnostics.
