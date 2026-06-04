# Roadmap

The development philosophy is **risk retired, not feature appeal**. Each milestone
delivers something demonstrably functional. Nothing past M0 is worth building until
M0 proves the premise.

## Current Status

| Milestone | Name | Status |
|---|---|---|
| M0 | Embedded onion service | ✅ **Done** — released `v0.0.1-alpha`, verified on live Tor |
| M1 | Local audio loopback | Not started |
| M2 | Noise crypto over plain TCP | Not started (`shroud-proto` frame codec landed early) |
| M3 | First real call (v0.1.0) | Not started |
| M4 | Hardening and relay | Not started |
| M5 | Platform distribution | Not started |

One prerelease has shipped: [`v0.0.1-alpha`](https://github.com/GlomarGadaffi/shroud-speak/releases/tag/v0.0.1-alpha)
(M0 milestone — transport only, no audio or crypto yet).

---

## M0 — Embedded Onion Service ✅ DONE

**Goal:** Prove that an in-process onion service works without an external Tor daemon.

**This was the highest-risk milestone** — and it passed. `arti-client`'s
`TorClient::launch_onion_service` hosts an onion in-process, the same client self-dials
its `.onion`, and bytes round-trip both directions with no `tor` daemon, no `torrc`, no
SOCKS proxy. Verified on the **live Tor network** (see `crates/shroud-core/examples/m0_spike.rs`,
run with `cargo run -p shroud-core --example m0_spike`).

**Delivered:**
- ✅ In-process onion host + self-dial + bidirectional byte echo on live Tor.
- ✅ **Ephemeral onion (S8):** fresh `.onion` per session via a temp-dir state store wiped
  on exit. (True in-memory keys await [arti #1186](https://gitlab.torproject.org/tpo/core/arti/-/issues/1186).)
- ✅ **Sustained + reconnect (A4):** long-lived stream with periodic keepalives
  (`SHROUD_M0_SECS`, default 60s; target ≥ 300s) + fresh re-dial.
- ✅ `shroud-proto` frame codec implemented + 11 unit tests (originally M2 work).
- ✅ Supply-chain (issue #8, partial): `.gitignore` + committed `Cargo.lock`. CI and
  `cargo-deny`/`cargo-audit` still to add.

**Still open from M0 scope:**
- Vanguards are *compiled in and on by default*, but arti 0.23 exposes no runtime accessor
  to **assert** active vanguard layers (issue #12) — read circuit logs for a stronger check.
- A *forced circuit rebuild* test (stronger than a fresh re-dial).

**M0 learnings (see `REVIEW.md`):** Tor streams have **no half-close** — an `END` cell closes
both directions, and dropping an accepted stream sends `END/MISC`
(`CloseStreamBehavior::default`), so close cleanly with read → write → **flush** → drop.
Windows/static builds need `libsqlite3-sys` `bundled` (arti's transitive `rusqlite`).

---

## M1 — Local Audio Loopback

**Goal:** Validate the full audio pipeline locally, without any networking.

**Deliverable:** `cpal` capture → `audiopus` encode → `audiopus` decode → `cpal`
playback over an in-process channel. Measures encode/decode latency and confirms
the audio stack compiles on all target platforms.

---

## M2 — Noise Crypto over Plain TCP

**Goal:** Isolate and validate the cryptographic layer before combining it with Tor.

**Deliverable:** Two instances of `shroud-speak` complete a Noise handshake and
exchange AEAD-encrypted frames over plain TCP (loopback). Confirms `snow` integration,
PSK derivation with Argon2id, and frame parsing correctness.

**Open questions addressed here:**
- PSK derivation security (Argon2id vs HKDF) — issue #2
- Frame parser fuzzing — issue #9
- arti client-auth decision — issue #12

---

## M3 — First Real Call (v0.1.0)

**Goal:** Combine M0 + M1 + M2 into a working 1:1 encrypted voice call over Tor.

**Deliverable:** Two peers, each with a shared secret and the other's onion address,
can hold a PTT voice call. This is the first public release candidate.

**Open questions addressed here:**
- Jitter buffer strategy for Tor's latency variance — issue #5
- Anti-forensic hardening (core dumps, `RLIMIT_MEMLOCK`, swap) — issue #7
- App-layer DoS from unbounded Noise handshakes — issue #6
- SECURITY.md and responsible-disclosure policy — issue #10
- MIT LICENSE file on disk — issue #3

---

## M4 — Hardening and Relay

**Goal:** Add traffic-analysis resistance and multi-party relay support.

**Planned features:**
- Fixed-size padded frames
- Optional cover traffic (constant-cadence silent frames)
- Ephemeral onion addresses by default (addresses session linkability — issue #11).
  *The M0 spike already runs ephemeral (temp-dir state wiped on exit); M4 should make this
  the product default and revisit once arti supports true in-memory keys ([#1186](https://gitlab.torproject.org/tpo/core/arti/-/issues/1186)).*
- Relay and group mode with specified identity and trust model (issue #4)

---

## M5 — Platform Distribution

**Goal:** Deliver installable binaries for all supported platforms.

**Target platforms:**
- Linux: musl static binary, `.deb` / `.rpm` packages
- macOS: universal binary, Homebrew formula
- Windows: MSVC binary, installer
- Android/Termux: `aarch64-linux-android` binary, Termux package

---

## Explicitly Out of Scope

The following will not be built as part of the shroud platform:

- User federation or directory services
- Group video
- Mobile GUI applications
- Server-side infrastructure

Onion addresses are exchanged out-of-band by design. There is no signaling server.
