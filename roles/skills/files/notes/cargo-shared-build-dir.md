# Shared Cargo build-dir on this machine

`~/.cargo/config.toml` sets `build.build-dir = "/home/me/.cache/cargo-build/shared"` for every Rust project and worktree. Dependencies compile once and are reused across checkouts; each project's `target/` keeps only its final binaries. Concurrent builds wait on Cargo's lock; that's accepted.

- Never run a bare `cargo clean`: it deletes the whole shared build-dir for every project. Use `cargo clean -p <crate>` or delete the project's own `target/`.
- Don't override it per project, and don't give agents their own `CARGO_TARGET_DIR` or build-dir.
- Nothing garbage-collects it. If disk runs low, `rm -rf ~/.cache/cargo-build` is safe; the next build just takes longer.
