# Threat Model

> **Status:** Draft. This document defines what shroud-speak protects and what it
> does not. Read this before drawing security conclusions about the tool.

shroud-speak addresses **network-adversary confidentiality and metadata resistance**.
It does not address endpoint compromise.

## Threats Addressed

| Threat | Mitigation |
|---|---|
| Network eavesdropping | Tor stream encryption + Noise AEAD (double-encrypted) |
| IP address / location discovery | Tor v3 onion services; no IP exchange between peers |
| Peer impersonation | Noise PSK mutual authentication; onion address encodes server pubkey |
| Replay attacks | Noise transport nonce sequencing; per-session key schedule |
| At-rest secret exposure | Argon2id KDF for stored secrets; `zeroize` + `mlock` for in-memory keys |
| Forensic audio recovery | RAM-only ring buffers; no temp files, no disk writes |

## Threats Explicitly Out of Scope

The following are **not** defended against. Using shroud-speak does not help with
these threats.

**Compromised endpoint:** If the device running shroud-speak is rooted, infected
with malware, or physically seized with a live memory image, channel encryption
provides no protection. The tool cannot defend against keyloggers, screen capture,
or a malicious OS.

**Coerced disclosure:** Legal compulsion, physical coercion, or social engineering
to reveal the shared secret or session content is outside the tool's scope.

**Global network adversary:** An adversary who can monitor a large fraction of
internet traffic simultaneously may be able to correlate Tor circuit timing even
without breaking encryption. Tor does not defeat a global passive adversary.

**Voice recognition:** The tool anonymizes transport metadata but does not alter
voice characteristics. A capable adversary with a voice reference can identify
speakers in plaintext audio.

**Operational security errors:** Sharing the pre-shared key over an insecure channel
(e.g., unencrypted email or SMS) before a call undermines all cryptographic
protections. Operational choices are outside technical scope.

**Live memory forensics:** Key material is page-locked (`mlock`) and zeroized on
drop (`zeroize`), but a sufficiently privileged attacker with physical or kernel
access can still recover keys from live memory. The guarantees are best-effort on
all platforms.

## Platform Caveats

Protections vary across operating systems:

- **Linux / Termux:** Strongest guarantees. `mlock` is effective, and the tool can
  disable core dumps via `RLIMIT_CORE`. See issue #7 for hardening details.
- **macOS:** `mlock` works but is subject to OS memory pressure. Swap encryption
  is enabled by default on Apple Silicon, which mitigates some exposure.
- **Windows:** Page-file and hibernation file behavior may expose locked memory
  regions despite best efforts. See issue #7.
- **Android / Termux:** Elevated risk from OS-level screenshot and backup
  mechanisms, depending on device configuration.

## Session Linkability

A persistent onion address combined with a reused PSK creates a stable identifier
that allows known contacts to correlate sessions over time. If unlinkability between
sessions is required, ephemeral onion addresses with per-session key derivation
should be used. This mode is planned for M4 but is not yet implemented. See
issue #11.

## Design Philosophy

> "The cheapest metadata to protect is the kind that was never generated."

The project deliberately excludes features that create persistent metadata. Onion
addresses are exchanged out-of-band. There are no user accounts, no contact lists,
no call logs, and no server-side state.

The threat model is published openly rather than obscured. Honest communication
about limitations is a first-order security property.
