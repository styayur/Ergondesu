# Development

Use current stable Rust, Node.js 22 and pnpm 12, matching CI. Cargo declares Rust
1.90, and CI runs a dedicated workspace check with that toolchain. Windows desktop builds
need Visual Studio C++ Build Tools and WebView2. Linux requires WebKitGTK 4.1,
GTK 3, AppIndicator, librsvg and patchelf as listed in the CI workflow.

## Required checks

```bash
python scripts/check_release_metadata.py
python scripts/test_release_assets.py
python scripts/test_native_automerge.py
cargo fmt --all -- --check
cargo clippy --workspace --all-targets --all-features -- -D warnings
cargo test --workspace --lib --bins --tests
cargo build --release -p ergondesu-cli
cargo build --release --locked -p ergondesu-mcp

cd apps/desktop
pnpm install --frozen-lockfile
pnpm check:minimatch
pnpm lint
pnpm typecheck
pnpm build
node ../../scripts/verify_offline_editor_notices.cjs --built
pnpm tauri build --no-bundle
```

Use Python 3.11 or later for the metadata checks (`tomllib`). The [CI workflow](../.github/workflows/ci.yml) runs on Windows and Linux.
Keep baseline/test changes separate from documentation cleanup; never reclassify
a new finding only to bypass a failing check.

Optional analyzers are not required for the built-in fixture suite. Actual
external-tool verification requires trusted installed tools and project inputs;
fake-process tests do not replace integration testing.

## Contributing

Keep native language semantics in adapters and shared orchestration in the core.
Preserve protocol compatibility, transactions, rollback and evidence provenance.
Cover diagnostics and transformations with meaningful fixtures; test malformed
output, unavailable tools and timeout behavior at external boundaries.
See [Engine extensions and adapters](PLUGINS.md) before adding an adapter.

Use [Documentation checks](DOCUMENTATION_CHECKS.md) for documentation-only work.
Do not update dependency lockfiles or runtime code as a side effect of editing
examples. See the [Genesis release notes](releases/v2.0.0.md) and [release workflow](../.github/workflows/release.yml). [Release evidence for v1.1.1](RELEASE_PREPARATION.md) covers the previous product name. Historical evidence remains available in the [archive](archive/README.md).
