# Contributing to LeSearch-AI

Thanks for your interest in contributing to LeSearch. This file is the default contribution guide for every repo under the `LeSearch-AI` organization; individual repos may override it with their own `CONTRIBUTING.md`.

## Before you start

1. **Read [the PRD](https://github.com/LeSearch-AI/lesearch/blob/main/docs/PRD.md)** — it defines what LeSearch is and isn't. Features that don't map to an existing FR/NFR need a discussion first.
2. **Check open issues** — especially the [seed issues in `docs/issues/`](https://github.com/LeSearch-AI/lesearch/tree/main/docs/issues). Duplicate work is avoidable.
3. **Open a discussion** for any design-shaped change before coding. Small bug fixes can skip straight to a PR.

## Development setup

For `lesearch` (Rust workspace):

```bash
git clone https://github.com/LeSearch-AI/lesearch.git
cd lesearch
cargo check --workspace
cargo clippy --workspace --all-targets   # must be 0 warnings
cargo test --workspace
```

MSRV is **1.85** (Rust edition 2024). Set your toolchain accordingly:

```bash
rustup toolchain install 1.85
rustup default 1.85
```

## Commits

- **Format:** [Conventional Commits](https://www.conventionalcommits.org/) — `type(scope): summary`
- **Types:** `feat`, `fix`, `chore`, `docs`, `refactor`, `test`, `perf`
- **Scope:** crate name (e.g. `daemon`, `protocol`, `storage`) or area (`a2a`, `ci`)
- **Signed-off-by:** every commit MUST end with a DCO sign-off line (`git commit -s`). This certifies you have the right to contribute the code under the repo's license.

## Pull requests

- **Branch from `main`**, target `main`. No force-pushes to `main`.
- **Keep PRs scoped** — one concern per PR. Refactors go in separate PRs from feature work.
- **Gates**: `cargo clippy --workspace --all-targets` must emit zero warnings, `cargo test --workspace` must pass, new code needs coverage.
- **Docs**: user-facing changes need a README/CHANGELOG entry. ADRs (`docs/adrs/NNNN-*.md`) for architectural decisions.
- **Reviews**: at least one maintainer approval required; self-approval not allowed.

## Security issues

**Do not open public issues for security vulnerabilities.** See [`SECURITY.md`](SECURITY.md) for disclosure policy.

## License

By contributing, you agree your contributions will be licensed under the host repo's license — Apache 2.0 for code, CC BY 4.0 for documentation. No CLA required; DCO sign-off is sufficient.

## Questions

Open a Discussion on the relevant repo, or email **aryayt55@gmail.com**.
