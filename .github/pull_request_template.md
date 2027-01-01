# Pull request

## What changed

Describe the problem and the implementation.

## Verification

Run Rust checks from the repository root and pnpm checks from `apps/desktop`.
Mark checks you skipped and explain why.

- [ ] `python scripts/check_release_metadata.py`
- [ ] `cargo fmt --all -- --check`
- [ ] `cargo clippy --workspace --all-targets --all-features -- -D warnings`
- [ ] `cargo test --workspace --lib --bins --tests`
- [ ] `pnpm install --frozen-lockfile`
- [ ] `pnpm check:minimatch`
- [ ] `pnpm lint`
- [ ] `pnpm typecheck`
- [ ] `pnpm build`
- [ ] `pnpm tauri build --no-bundle`

## Risk notes

- [ ] Transformations have preview and undo coverage.
- [ ] No unverified performance claims were added.
- [ ] No telemetry, source upload, or shell command interpolation was introduced.
