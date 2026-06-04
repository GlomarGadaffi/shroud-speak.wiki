# Known Issues

This page tracks the repository's issues. Issues are sourced from
[GitHub Issues](https://github.com/GlomarGadaffi/shroud-speak/issues). As of the
**`v0.0.1-alpha` (M0) release**, 12 issues have been filed (#1 closed). Several are now
partially or fully addressed by M0 — see the status lines below.

Issues are grouped by type below.

---

## Status changes since M0 / v0.0.1-alpha

| Issue | Change |
|---|---|
| #3 (LICENSE) | **Resolved on disk** — `LICENSE` added in PR #13; the issue can be closed. |
| #8 (supply-chain) | **Partial** — `.gitignore` + committed `Cargo.lock` done; CI + `cargo-deny`/`cargo-audit` + pinned toolchain remain. |
| #10 (SECURITY.md) | **Partial** — a `SECURITY.md` exists in the repo; review it against the disclosure-policy checklist. |
| #11 (unlinkability) | **Partial** — the M0 spike runs an **ephemeral** onion (fresh `.onion` per session); make it the product default at M4 and document linkability (done on the Threat Model page). |
| #12 (arti HS security) | **Partial** — vanguards feature compiled in and on by default for HS circuits; arti 0.23 has no runtime accessor to *assert* active vanguards, so a log-based check is still needed. |

### New (M0 findings, not yet filed as issues)
- **Tor has no half-close.** An `END` cell closes the stream both ways; dropping an accepted
  stream sends `END/MISC` (`CloseStreamBehavior::default`), surfaced as a read error. Close
  with read → write → **flush** → drop. (See `REVIEW.md`.) Relevant to the `shroud-proto`
  reader and #9.
- **Windows/static build:** arti's transitive `rusqlite` must use `libsqlite3-sys` `bundled`
  or the link fails on a missing system `sqlite3.lib`. Now set in `shroud-core`.
- **No true in-memory ephemeral onion** in arti 0.23 ([arti #1186](https://gitlab.torproject.org/tpo/core/arti/-/issues/1186));
  M0 approximates with a temp-dir state store wiped on exit.

---

## Security

### #2 — PSK derivation: use a memory-hard KDF

**Summary:** The current design uses HKDF to derive the Noise PSK from the
user-supplied shared secret. HKDF is deliberately fast, which makes it unsuitable
for low-entropy passphrases.

**Attack vectors:**
- **Online guessing:** An adversary with network access to the onion service can
  attempt repeated Noise handshakes with no rate-limiting.
- **Offline brute force:** A captured `NNpsk0` handshake can be brute-forced
  offline against a dictionary of weak passphrases.

**Proposed fix:** Derive the PSK using Argon2id (already a planned dependency for
at-rest secrets). Alternatively, enforce high-entropy secrets and document the
minimum entropy requirements clearly.

**Milestone:** M2

---

### #6 — App-layer DoS: unbounded Noise handshakes / argon2 work

**Summary:** An adversary who can reach the onion service can initiate repeated
Noise handshakes. Each handshake triggers Argon2id computation, which is
intentionally expensive. Without rate-limiting or connection throttling, this
creates a CPU/memory exhaustion vector.

**Milestone:** M3

---

### #7 — Anti-forensic hardening: core dumps, RLIMIT_MEMLOCK, swap

**Summary:** Memory-locked secrets (`mlock`) and zeroized keys (`zeroize`) are
planned, but the implementation must also:
- Disable core dumps via `RLIMIT_CORE` (or `prctl(PR_SET_DUMPABLE, 0)` on Linux)
- Handle the case where `mlock` fails gracefully (e.g., unprivileged process on
  some Linux configurations)
- Document the swap-exposure risk on Windows and macOS where swap behavior is
  outside the process's control

**Milestone:** M3

---

### #9 — Fuzz the shroud-proto frame parser

**Summary:** The frame format is `[ type : u8 ] [ len : u16-be ] [ payload ]`.
The `len` field is read from the network and used to allocate or read `len` bytes
before the payload is validated. Without fuzzing, this path may contain
length-confusion, integer overflow, or allocation-before-validation bugs.

**Status update (v0.0.1-alpha):** `shroud-proto` is now implemented and its `decode`
validates `len` against the bytes actually available **before** allocating, and rejects
oversize payloads on encode — covered by unit tests. This removes the
allocation-before-validation footgun, but **fuzzing is still wanted** to harden the parser
against adversarial inputs.

**Required action:** Integrate `cargo-fuzz` or `afl.rs` targeting the
`shroud-proto` frame parser before M3 ships.

**Milestone:** M2 / pre-M3

---

### #10 — Add a SECURITY.md / responsible-disclosure policy before going public

**Summary:** The repository has no `SECURITY.md` file and no responsible-disclosure
policy. Before the project receives public attention (likely around M3 / v0.1.0),
a policy must be in place so security researchers know how to report findings.

**Milestone:** M3

---

### #11 — Session unlinkability: reused onion address + reused PSK links every session

**Summary:** Persistent onion addresses combined with a reused PSK create a stable
identifier. A known contact can correlate all sessions to the same endpoint over
time. The roadmap lists ephemeral onion addresses as an M4 opt-in feature, but the
threat model does not currently document this linkability.

**Proposed changes:**
1. Make ephemeral-by-default the design target (not opt-in) for M4.
2. Update the Threat Model page to explicitly document session linkability as a
   current limitation.

**Status update (v0.0.1-alpha):** the M0 spike already runs an **ephemeral** onion (a fresh
`.onion` per session, state wiped on exit), so per-session unlinkability is demonstrated at
the transport layer. Remaining: make ephemeral the *product* default at M4, and pair it with
per-session PSK derivation. The Threat Model page documents the linkability limitation.

**Milestone:** M4 (documentation update done)

---

### #12 — M0: verify arti's onion-service security features are present and ON

**Summary:** The architecture depends on `arti-client` providing vanguards (to
resist guard-discovery attacks), DoS protection, and optional client-auth
(restricted discovery). These features must be confirmed present and enabled in the
version of arti used before M0 is considered complete.

**Status update (v0.0.1-alpha):** the `vanguards` feature is compiled in and is on by
default for HS circuits in arti 0.23. However, arti 0.23 exposes **no public runtime
accessor** to assert the active vanguard state (`TorClient::config()` does not exist), so
"confirmed ON at runtime" is not yet satisfied — a log-based check of circuit construction
is the remaining work. DoS hardening and client-auth (restricted discovery) decisions
remain for M2.

**Milestone:** M0 (partial)

---

## Design

### #4 — Group/relay mode: identity and trust model underspecified for N>2

**Summary:** The roadmap mentions relay and group mode for M4, but the identity and
trust model for N>2 participants has not been specified. Questions include: who can
add participants, how is the shared secret distributed, and what prevents a relay
node from impersonating a peer?

**Milestone:** M4 (specification required before implementation begins)

---

### #5 — Real-time over Tor: a 1–2 frame ring will underrun under Tor's latency variance

**Summary:** Tor adds 100–500 ms of one-way latency. The real problem is jitter:
variance in per-packet timing causes a minimal 1–2 frame (60–120 ms) playback
buffer to underrun frequently, producing audio dropouts.

**Key issues:**
- Current testing covers local loopback only; real Tor circuit behavior has not
  been measured.
- PTT (half-duplex) mode does not eliminate playout-buffer underruns.
- The architecture documentation optimistically targets minimal ring sizes.

**Proposed resolution:**
- Implement an adaptive jitter buffer using Opus packet-loss concealment (PLC).
- Accept a higher steady-state playout delay than originally targeted.
- Add end-to-end latency testing over actual Tor circuits as a gate for M3.

**Milestone:** M3

---

## Documentation

### #3 — Add the MIT LICENSE file (good first issue)

**Summary:** The README and `Cargo.toml` both declare MIT license, but there is no
`LICENSE` file in the repository. GitHub cannot automatically detect the license
without it, and many package registries and legal compliance tools require the file
to be present.

**Fix:** Add a standard `LICENSE` file containing the MIT license text.

**Status update:** ✅ **Done** — the MIT `LICENSE` file was added in PR #13 and is present
on `main`. This issue is resolved and can be closed.

**Milestone:** Immediately / good first contribution

---

## Engineering / CI

### #8 — Supply-chain hygiene: .gitignore, pin deps, Cargo.lock, cargo-deny/cargo-audit

**Summary:** Several supply-chain and project hygiene items are missing:
- `.gitignore` appropriate for a Rust workspace
- `Cargo.lock` committed to the repository (important for binary crates)
- Dependency pinning and a scheduled `cargo-audit` / `cargo-deny` check in CI
- A CI pipeline (GitHub Actions) for `cargo test`, `cargo clippy`, and `cargo fmt`

**Milestone:** M0

---

## Issue Summary by Milestone

| Milestone | Issues | Status |
|---|---|---|
| Immediate | #3 | ✅ resolved (LICENSE on disk) |
| M0 | #8, #12 | partial (#8: gitignore+lock done, CI left; #12: vanguards on, runtime-assert left) |
| M2 | #2, #9 | #9 mitigated (len validated pre-alloc), fuzzing left; #2 open |
| M3 | #5, #6, #7, #10 | #10 partial (SECURITY.md exists); rest open |
| M4 | #4, #11 | #11 partial (ephemeral demonstrated at M0) |
