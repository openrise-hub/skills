# Strict AI-Guardrail Linting Rules (Rust / Clippy + Rustc)

Apply these lints in `Cargo.toml` across all crates so future edits and coding agents cannot introduce panics in production paths, silent error drops, `unwrap()` calls, unchecked indexing, or bloated functions.

## Core Rule Set (`Cargo.toml`)

```toml
[lints.rust]
unsafe_code = "forbid"
missing_debug_implementations = "warn"
unreachable_pub = "warn"
unused_results = "warn"
elided_lifetimes_in_paths = "warn"

[lints.clippy]
all = { level = "deny", priority = -1 }
pedantic = { level = "deny", priority = -1 }
nursery = { level = "warn", priority = -1 }
unwrap_used = "deny"
expect_used = "deny"
panic = "deny"
todo = "deny"
unimplemented = "deny"
indexing_slicing = "deny"
dbg_macro = "deny"
print_stdout = "deny"
print_stderr = "deny"
cognitive_complexity = "deny"
too_many_lines = "deny"
too_many_arguments = "deny"
```

Add `clippy.toml` at the workspace root to lock complexity thresholds:

```toml
cognitive-complexity-threshold = 15
too-many-lines-threshold = 90
too-many-arguments-threshold = 5
```

## Best Practices & Idioms

- **Exhaustive domain modeling:** Use `enum` with typed variants instead of structs with optional/boolean flag bags; never use `_ =>` catch-all arms on internal enums so new variants fail to compile until handled.
- **Typed errors:** Use `thiserror` for library/domain errors and `anyhow` only at top-level CLI/binary boundaries; propagate with `?` instead of `.unwrap()` or `.expect()`.
- **Scoped test allowances:** Allow `unwrap_used`, `expect_used`, and `indexing_slicing` only inside `#[cfg(test)]` modules, never in production code.
- **No `#[allow(clippy::...)]` workarounds** without a concrete structural reason.

## Verification Commands

```bash
cargo fmt --check
cargo clippy --all-targets --all-features -- -D warnings
cargo test --all-features
```
