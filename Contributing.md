# Contributing

> **Current status:** Pre-alpha. **M0 (in-process onion transport) is complete and runs**
> — released as `v0.0.1-alpha`. There is still no audio (M1) or crypto (M2). High-value
> contributions: M1 (cpal/opus audio), M2 (`snow` Noise over `shroud-proto`), CI, fuzzing,
> and design review of the decide-before-M2 items in `REVIEW.md`.

## Before You Start

1. Read the [Architecture](Architecture) page to understand the crate layout and
   design decisions.
2. Read the [Threat Model](Threat-Model) page — security properties are
   first-class requirements, not afterthoughts.
3. Check the [Known Issues](Known-Issues) page and the
   [open issues list](https://github.com/GlomarGadaffi/shroud-speak/issues)
   to see what is already being tracked.

## Prerequisites

- [Rust toolchain](https://rustup.rs/) — stable channel, 2021 edition (built/tested with 1.96)
- `cargo` (included with Rust)
- A **C toolchain** — arti's transitive `rusqlite` builds SQLite from source (the workspace
  pins `libsqlite3-sys`'s `bundled` feature), and `libopus` is statically linked via
  `audiopus` at M1. On Windows: MSVC Build Tools + Windows SDK. On Linux/macOS: a system C
  compiler. **CMake** is needed for `libopus` (M1).
- On Linux: `libasound2-dev` (ALSA) or PipeWire for `cpal` audio (M1)

## Building

```bash
git clone https://github.com/GlomarGadaffi/shroud-speak.git
cd shroud-speak
cargo build --workspace
```

Run the M0 onion spike (bootstraps Tor, hosts an onion, self-dials, echoes — needs network):

```bash
cargo run -p shroud-core --example m0_spike
# SHROUD_M0_SECS sets the sustained-traffic duration (default 60; M0 target >= 300)
```

For a static musl binary on Linux:

```bash
rustup target add x86_64-unknown-linux-musl
cargo build --release --target x86_64-unknown-linux-musl
```

> **Note:** The MIT `LICENSE` file is now present (PR #13); issue #3 is resolved.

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
| [#8](https://github.com/GlomarGadaffi/shroud-speak/issues/8) | CI (GitHub Actions: test/clippy/fmt) + `cargo-deny`/`cargo-audit` + pinned toolchain (`.gitignore` and `Cargo.lock` already done) |
| [#9](https://github.com/GlomarGadaffi/shroud-speak/issues/9) | Wire up `cargo-fuzz` for the `shroud-proto` parser (now implemented) |
| [#10](https://github.com/GlomarGadaffi/shroud-speak/issues/10) | Review/flesh out `SECURITY.md` disclosure policy (a file already exists) |

(#3 — the MIT `LICENSE` — is already resolved.)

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
