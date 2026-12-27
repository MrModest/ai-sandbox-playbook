# Reclaim disk space after a session

When a worktree, thread, or session finishes, check the space used by its checkout and any temporary paths it created. Use `df -h` for filesystem headroom and `du -sh -- <path>` for each candidate. Clean up when the work finishes, once builds and other sessions have stopped using those paths.

- Keep source changes, untracked work, logs needed for handoff, and requested outputs. Remove only disposable files from the finished work, such as generated build outputs, temporary clones, and test fixtures. Follow the repository's cleanup instructions when present.
- If the worktree is staying, remove its disposable build outputs in place. If the worktree itself has been approved for removal, use the tool that created it or use `git worktree remove` for a manually managed worktree. Check its status and preserve any commits the user still needs before removal.
- For Rust, read [Shared Cargo build-dir](cargo-shared-build-dir.md). The finished worktree's own `target/` may still hold final binaries. Check that it is local to that worktree and remove it when those binaries are disposable.

## Rust artifacts in the shared build directory

If shared project artifacts also need reclaiming, run the following from the relevant workspace root before removing the worktree:

```sh
cargo +stable clean --workspace --frozen --dry-run --verbose
cargo +stable clean --workspace --frozen --release --dry-run --verbose
```

If the preview matches the intended cleanup, run the same commands without `--dry-run` and `--verbose`. Use `--profile <name>` or `--target <triple>` for custom profiles or cross-compiled outputs. If the preview fails, stop and check the workspace and lockfile.

Workspace cleanup keeps compiled dependencies that are outside the selected workspace. It can remove shared artifacts for the same workspace packages across other checkouts, so skip it while another session is still using those packages. Keep `--workspace` on each command and leave the shared `deps/` directories intact.

Afterward, check available space again and report what was removed if the cleanup was significant.
