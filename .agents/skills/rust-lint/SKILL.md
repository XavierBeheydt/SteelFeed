---
name: rust-lint
description: Lint Rust code with clippy. Use before committing Rust changes, or when asked to lint or check Rust code quality.
---

# Rust lint

Run from the repository root, as CI does:

```sh
cargo clippy --workspace --all-targets --locked -- -D warnings
```

The lints come from `[workspace.lints]` in the root `Cargo.toml`; don't pass
`-A`/`-W` flags. Fix the code; an `#[allow(...)]` is a last resort, on the
smallest item, with a comment saying why.
