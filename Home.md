# shroud-speak

> Encrypted push-to-talk voice communication over Tor onion services, delivered as a
> single self-contained Rust binary.

**Status:** Pre-alpha — design and scaffolding phase. Nothing runs yet.
**License:** MIT
**Language:** Rust (100%)

---

## What This Is

shroud-speak is a walkie-talkie-style encrypted voice tool. Two peers hold a shared
secret, exchange onion addresses out-of-band, and talk. No accounts. No servers. No
IP addresses exchanged. No files written to disk. Audio lives in RAM and is gone
when the call ends.

It is a complete rewrite of an earlier Bash tool (TerminalPhone) that stitched
together `tor`, `socat`, `opusenc`, `arecord`, and `openssl` through named pipes.
That approach worked, but it leaked temp files, used weak ad-hoc crypto, and required
about ten external binaries. shroud-speak replaces all of it with one async Rust
process.

## Why It Exists

- **Network-adversary confidentiality:** Tor hides IP addresses; Noise protocol
  provides authenticated encryption with forward secrecy on top.
- **No metadata generation:** Ephemeral onion addresses, RAM-only audio, no log
  files — "the cheapest metadata to protect is the kind that was never generated."
- **One binary:** `cargo build --release` produces a single static executable with
  no runtime dependencies.

## Navigation

| Page | What It Covers |
|---|---|
| [Architecture](Architecture) | Crate layout, audio pipeline, transport & crypto design |
| [Protocol](Protocol) | Wire frame format and all defined frame types |
| [Threat Model](Threat-Model) | What is defended, what is explicitly out of scope |
| [Roadmap](Roadmap) | Milestones M0–M5 and current status |
| [Known Issues](Known-Issues) | Open security, design, and engineering concerns |
| [Contributing](Contributing) | How to build, test, and submit changes |

## Quick Links

- [GitHub repository](https://github.com/GlomarGadaffi/shroud-speak)
- [Open issues (11)](https://github.com/GlomarGadaffi/shroud-speak/issues)
- [Releases](https://github.com/GlomarGadaffi/shroud-speak/releases) — none yet

---

> **Note to contributors:** The project has no LICENSE file on disk yet (issue #3).
> The MIT license is declared in `README.md` and `Cargo.toml` but the `LICENSE`
> file is missing. This is a good first issue.
