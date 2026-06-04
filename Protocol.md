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

> **Security note:** `len` is attacker-controlled and is used before allocation.
> The frame parser must be fuzz-tested. See issue #9.

## Defined Frame Types

| Type ID | Name | Direction | Payload |
|---|---|---|---|
| `0x01` | `Hello` | both | Session greeting; carries version and capabilities |
| `0x02` | `Audio` | both | AEAD ciphertext of one Opus frame (60 ms, ~16 kbps) |
| `0x03` | `PttStart` | sender | Push-to-talk key down; receiver begins playback buffer |
| `0x04` | `PttStop` | sender | Push-to-talk key up |
| `0x05` | `Ping` | both | Liveness check |
| `0x06` | `Pong` | both | Liveness reply |
| `0x07` | `Hangup` | both | Graceful session termination |
| `0x08` | `Msg` | both | UTF-8 text message (optional feature) |
| `0x09` | `Relay` | both | Relay routing verb (group/relay mode, M4+) |
| `0x0A` | `Group` | both | Group management verb (M4+) |

The `Cipher` negotiation verb from TerminalPhone is dropped; cipher negotiation is
handled entirely in the Noise handshake.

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
