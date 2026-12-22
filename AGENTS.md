# Contributor Guide for AI Agents

`aigarden` is a Rust CLI that enforces link integrity, context-size budgets, and freshness for generated content in mixed AI-human repositories. See `docs/design.md` for architecture and rules, and `docs/roadmap.md` for out-of-scope features.

This is an early pre-1.0 project with a single user: make breaking changes cleanly and skip compatibility shims.

## Toolchain and Commands

The toolchain is pinned in `rust-toolchain.toml`. Run workflows using `mise`:

- `mise run setup`: Run once per clone. Installs the toolchain pinned in `rust-toolchain.toml` and fetches the locked dependencies.
- `mise run check`: The required gate. Runs `cargo fmt --check`, `cargo clippy --all-targets -- -D warnings`, and `cargo test`.
- `mise run build` / `format` / `lint` / `test`: Run individual pipeline steps.
- `cargo insta test --review`: Run snapshot tests and review modifications interactively.
- `cargo insta accept`: Accept reviewed snapshot diffs.

## Repository profile

Shared skills and agents (from aiplaybook `user/`) read repo facts only from this section; a missing required key halts the skill.

- **Gate:** `mise run check`, the only gate: PRs run no CI checks
- **Handoffs:** `handoffs/` (gitignored, primary checkout), `handoff_<YYYY_MM_DD>_<description>.md`
- **Branch:** topic branch in a worktree, never `main`
- **Landing:** squash, only when told to; landing a new `version` in `Cargo.toml` publishes a release
- **Data:** this repo is public, so anyone can read every PR title, body and comment
- **Docs:** `README.md`, `docs/design.md`, `docs/roadmap.md`

## Branches and Pull Requests

Use the shared `commit` and `pr` skills. They are installed from aiplaybook `user/`, not kept here; the [repository profile](#repository-profile) sets what they do in this repo.

`.github/workflows/release.yml` runs on pushes to `main`. `.github/workflows/claude.yml` only answers `@claude` mentions, so don't wait on its runs. Put lasting diagrams in `docs/design.md`.

## Engineering Rules

- **Write failing tests first.** Snapshot tests with `insta` and `insta-cmd` form the backbone. Capture rule diagnostics and full CLI execution output as snapshots.
- **Never hand-edit snapshot files.** Regenerate them via `insta` and inspect the diff.
- **Prefer `#[expect(...)]` over `#[allow(...)]`.** Unneeded suppressions will warn automatically.
- **Fail fast.** Validate configurations at startup. Never squash errors into silent skips or empty passes; zero matched files is a bug.
- **Route output through the diagnostics layer.** Do not use `print_stdout`, `print_stderr`, or `dbg!`, which trigger Clippy warnings. Return errors up the stack.

## Documentation Standards

Keep docstrings between 1 and 3 lines, focused on callers of primary interfaces. Explain the *why* directly at the relevant line. Add a one-line purpose note for each dependency and non-default configuration setting. Comment test cases liberally.
