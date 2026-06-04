# Contributing

> **Current status:** Pre-alpha. The codebase is in the design and scaffolding
> phase. Nothing runs yet. Contributions at this stage are most valuable on
> documentation, design review, and early infrastructure.

## Before You Start

1. Read the [Architecture](Architecture) page to understand the crate layout and
   design decisions.
2. Read the [Threat Model](Threat-Model) page — security properties are
   first-class requirements, not afterthoughts.
3. Check the [Known Issues](Known-Issues) page and the
   [open issues list](https://github.com/GlomarGadaffi/shroud-speak/issues)
   to see what is already being tracked.

## Prerequisites

- [Rust toolchain](https://rustup.rs/) — stable channel, 2021 edition
- `cargo` (included with Rust)
- A C compiler for `libopus` (statically linked via `audiopus`)
- On Linux: `libasound2-dev` (ALSA) or PipeWire for `cpal` audio

## Building

```bash
git clone https://github.com/GlomarGadaffi/shroud-speak.git
cd shroud-speak
cargo build
```

For a static musl binary on Linux:

```bash
rustup target add x86_64-unknown-linux-musl
cargo build --release --target x86_64-unknown-linux-musl
```

> **Note:** The project has no LICENSE file on disk yet (issue #3). This will
> be resolved before M0.

## Running Tests

```bash
cargo test
cargo clippy -- -D warnings
cargo fmt --check
```

Fuzz testing of `shroud-proto` is planned but not yet wired up (issue #9). Once
added, it will live under `fuzz/` and be run with `cargo fuzz`.

## Good First Issues

| Issue | Description |
|---|---|
| [#3](https://github.com/GlomarGadaffi/shroud-speak/issues/3) | Add the MIT `LICENSE` file |
| [#8](https://github.com/GlomarGadaffi/shroud-speak/issues/8) | Add `.gitignore`, commit `Cargo.lock`, set up CI |
| [#10](https://github.com/GlomarGadaffi/shroud-speak/issues/10) | Write `SECURITY.md` with responsible-disclosure policy |

## Submitting Changes

1. Fork the repository and create a branch from `main`.
2. Make your change. If it touches security-relevant code, explain your reasoning
   in the PR description — not just what changed but why it is safe.
3. Ensure `cargo test`, `cargo clippy`, and `cargo fmt --check` all pass.
4. Open a pull request. Reference the issue number it addresses (e.g., `Closes #3`).

## Design Contributions

For design questions (crypto, protocol, architecture), open an issue before writing
code. Many of the open issues (#2, #4, #5, #11, #12) require design consensus
before implementation can begin.

## Security Vulnerabilities

There is currently no `SECURITY.md` or formal disclosure policy (issue #10). Until
one is published, please open a GitHub issue marked with the `security` label. For
sensitive findings, contact the maintainer directly through the information on their
GitHub profile.

## Code Style

- Format with `rustfmt` (default configuration).
- Lint with `clippy` at warning level (`-D warnings`).
- Unsafe code requires a `// SAFETY:` comment explaining the invariant upheld.
- Secrets and key material must use types that implement `zeroize::Zeroize` and
  must not appear in `Debug` output.
