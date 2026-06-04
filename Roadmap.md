# Roadmap

The development philosophy is **risk retired, not feature appeal**. Each milestone
delivers something demonstrably functional. Nothing past M0 is worth building until
M0 proves the premise.

## Current Status

| Milestone | Name | Status |
|---|---|---|
| M0 | Embedded onion service | Not started |
| M1 | Local audio loopback | Not started |
| M2 | Noise crypto over plain TCP | Not started |
| M3 | First real call (v0.1.0) | Not started |
| M4 | Hardening and relay | Not started |
| M5 | Platform distribution | Not started |

No releases have shipped. The project is in the design and scaffolding phase.

---

## M0 — Embedded Onion Service

**Goal:** Prove that an in-process onion service works without an external Tor daemon.

**This is the highest-risk milestone.** If `arti-client`'s
`TorClient::launch_onion_service` cannot sustain the required throughput and
connection behavior, the architecture must be reconsidered before any other work.

**Deliverable:** A minimal Rust binary that starts an onion service in-process,
accepts a connection, and echoes data back — with no `tor` daemon, no `torrc`, no
SOCKS proxy.

**Open questions addressed here:**
- Vanguards, DoS protection, and client-auth availability in arti (issue #12)
- Supply-chain hygiene: pinned deps, `Cargo.lock`, `cargo-deny`/`cargo-audit` (issue #8)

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
- Ephemeral onion addresses by default (addresses session linkability — issue #11)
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
