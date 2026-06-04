# shroud-speak

> Encrypted push-to-talk voice communication over Tor onion services, delivered as a
> single self-contained Rust binary.

**Status:** Pre-alpha — **M0 complete** (in-process onion transport), released as
[`v0.0.1-alpha`](https://github.com/GlomarGadaffi/shroud-speak/releases/tag/v0.0.1-alpha).
Transport only; no audio (M1) or Noise crypto (M2) yet.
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

> **M0 proven on live Tor.** A `TorClient` hosts an onion service in-process, self-dials
> its own `.onion`, and round-trips bytes with **no external `tor` process** — verified
> with an ephemeral onion plus sustained traffic and a reconnect. Try it:
> `cargo run -p shroud-core --example m0_spike`. See [Roadmap](Roadmap) and `REVIEW.md`.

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
- [Open issues](https://github.com/GlomarGadaffi/shroud-speak/issues)
- [Releases](https://github.com/GlomarGadaffi/shroud-speak/releases) — `v0.0.1-alpha` (M0, prerelease)

---

> **Note to contributors:** The MIT `LICENSE` file is now present on disk (added in PR #13);
> issue #3 is effectively resolved and can be closed. A `SECURITY.md` also exists in the repo.
