# Wire Protocol

> **Status:** Draft. All details subject to change before M3.

The protocol operates in three layers:

```
Application frames
      │
      ▼
Noise transport (AEAD — snow)
      │
      ▼
Tor onion-service stream (arti)
```

Everything below rides inside a Tor onion-service stream, so the transport is
already confidential and authenticated at the network layer.

## Handshake

The working assumption is the `NNpsk0` Noise pattern. Mutual authentication derives
from knowledge of the shared secret rather than static identity keys.

For human-chosen passphrases the PSK is derived using **Argon2id** to resist
brute-force attacks (see issue #2 for the security rationale; HKDF alone is
insufficient for low-entropy inputs).

`XKpsk2` is under consideration for scenarios where persistent static keys are
acceptable — decision deferred to M2.

## Frame Format

After the Noise handshake, each message contains exactly one application frame:

```
[ type : u8 ] [ len : u16-be ] [ payload : len bytes ]
```

- `type` — one byte identifying the frame type (see table below)
- `len` — two-byte big-endian unsigned integer: byte length of `payload`
- `payload` — `len` bytes of frame-type-specific data

Unknown frame types are **silently discarded** (not fatal errors) to enable
forward compatibility.

> **Implemented:** the `shroud-proto` crate now provides this envelope (`encode` /
> `encode_into` / `decode`) with a typed `FrameError` and **length validation before
> allocation**, covered by unit tests. The decoder is type-agnostic — it never rejects a
> frame for its type byte, leaving the "ignore unknown types" rule to the application.

> **Security note:** `len` is attacker-controlled. `decode` validates it against the bytes
> actually available *before* allocating (mitigating the allocation-before-validation
> footgun), but the parser should still be **fuzz-tested**. See issue #9.

> **Transport note (M0):** these frames ride a Tor stream, which has **no half-close** — an
> `END` cell closes both directions and a dropped stream sends `END/MISC`. A frame reader
> must read by `len` and treat the `MISC` end as end-of-stream, not rely on a clean EOF.
> See [Architecture](Architecture) and `REVIEW.md`.

## Defined Frame Types

> **Canonical source:** the authoritative frame-type table lives in
> [`PROTOCOL.md`](https://github.com/GlomarGadaffi/shroud-speak/blob/main/PROTOCOL.md) in the
> repo; this page mirrors it. (An earlier draft of this page used different IDs — now
> reconciled to the repo values below.) IDs are not frozen until M2.

| Type ID | Name | Direction | Payload |
|---|---|---|---|
| `0x01` | `Hello` | both | Post-handshake greeting; onion addr (optional) / version |
| `0x02` | `PttStart` | both | Push-to-talk key down |
| `0x03` | `PttStop` | both | Push-to-talk key up |
| `0x04` | `Audio` | both | One Opus frame; only valid between `PttStart`/`PttStop` |
| `0x05` | `Ping` | both | Liveness / RTT probe (u32 seq) |
| `0x06` | `Pong` | both | Echo of `Ping` seq (u32) |
| `0x07` | `Hangup` | both | Graceful session termination |
| `0x08` | `Msg` | both | UTF-8 text (out-of-band coordination) |
| `0x10` | `Relay` | server→client | Relay greeting verb (group/relay mode, M4+) |
| `0x11` | `Group` | both | Group management verb (M4+) |

The `Audio` payload is the AEAD ciphertext of one Opus frame (the Noise transport supplies
the AEAD). Unknown types MUST be ignored, not treated as fatal. The `Cipher` negotiation verb
from TerminalPhone is dropped; cipher choice is fixed by the Noise suite, not announced.

## Traffic-Analysis Protections

The following features are **disabled by default** and deferred to M4, pending
performance analysis on real Tor circuits:

- **Payload padding:** Frames padded to a fixed size to obscure Opus frame
  boundaries and audio content length.
- **Cover traffic:** Constant-cadence silent frames sent during PTT-off periods to
  prevent activity-pattern analysis.
- **Fixed-bitrate streaming:** Maintain a constant send rate regardless of PTT
  state.

## Audio Payload

The `Audio` frame payload is the AEAD ciphertext of one Opus-encoded PCM frame:

- Sample format: PCM S16LE, mono, 8 kHz
- Frame duration: 60 ms
- Bitrate: approximately 16 kbps (speech mode)
- Encoding: Opus via `audiopus` (libopus binding)

One Noise transport message wraps exactly one audio frame.
