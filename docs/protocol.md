# Protocol

The following field lists are excerpts from the [Rust types](../crates/codeforge-protocol/src/lib.rs). See the [Genesis API](genesis/PUBLIC_API.md) for v2 compatibility and timestamps.

## Diagnostic

```rust
Diagnostic {
    id,
    engine,
    language,
    rule_id,
    severity,
    category,
    confidence,
    file,
    range,
    message,
    explanation,
    source,
    fixes,
    tags,
}
```

## Review coverage

`ReviewReport.coverage` is an additive object. It reports selection scope,
requested languages, indexed/selected/submitted file counts, per-language
counts, relevant engine status, external-analysis intent, `external_runs`, `cache_hits` and explicit notes.
Legacy reports without `coverage` remain readable through a default value.

## Transformation

```rust
Transformation {
    id,
    engine,
    language,
    title,
    description,
    files,
    edits,
    preconditions,
    risk_level,
    transformation_class,
    reversible,
}
```

## Verification

```rust
VerificationResult {
    syntax,
    typecheck,
    build,
    tests,
    fuzz,
    differential,
    equivalence,
    benchmark,
}
```

Each check has `not_run`, `passed`, `failed`, `unavailable`, or `skipped` status plus optional command, message, and duration.

## Benchmark

A benchmark result pairs timing summaries with command and environment metadata.

```rust
BenchmarkResult {
    metric,
    before,
    after,
    delta_percent,
    warmup,
    samples,
    command,
    environment,
    timestamp,
}
```

## SARIF

`diagnostics_to_sarif` maps unified diagnostics to SARIF 2.1.0. The inverse mapping reconstructs locations and core severity/category/confidence fields.
