# Architecture

shroud-speak is one async process (`tokio`) that owns every primitive in memory.
There are no subprocesses, no FIFOs, no temp files, no `torrc` on disk. The
predecessor's entire IPC layer — named pipes, `socat`, file-descriptor channels,
flag-file polling — has no analogue here; its job is done by in-process channels
and real socket APIs.

## Process Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                    shroud-speak process                      │
│                                                             │
│  cpal capture ──▶ ring buf ──▶ opus enc ──▶ Noise/AEAD ─┐  │
│                                                          ▼  │
│                                               arti DataStream│
│                                               (onion service)│
│                                                          ▲  │
│  cpal playback ◀── ring buf ◀── opus dec ◀── Noise/AEAD ─┘  │
│                                                             │
│  control: PTT state, PING/HANGUP, session FSM (tokio mpsc)  │
└─────────────────────────────────────────────────────────────┘
```

Nothing in the audio path touches the filesystem.

## Crate Layout

```
shroud-speak/
  Cargo.toml            # workspace root
  crates/
    shroud-core/        # SUBSTRATE: arti onion transport, Noise, session
                        # plumbing — medium-agnostic, no UI
    shroud-proto/       # generic frame envelope (type/len/payload) +
                        # (de)serialization, no I/O
    shroud-speak/       # VOICE APP: cpal audio pipeline, voice frame
                        # types, front-end binary
  docs/
```

> **Status:** `shroud-proto` is implemented and unit-tested (the generic
> `[type:u8][len:u16-be][payload]` envelope with `encode`/`decode`, a typed dependency-free
> `FrameError`, and length validation before allocation). `shroud-core` and `shroud-speak`
> are still scaffolding beyond the M0 onion spike.

`shroud-core` is a library from day one. The voice front-end is a thin shell over
the same engine. This defers the TUI-vs-daemon decision (see UI section below) to
M3/M5 at no cost; M0–M2 are identical either way. A future `shroud-text` or
`shroud-drop` reuses the same onion+Noise+framing spine rather than forking it.

## Dependency Map: TerminalPhone vs. shroud-speak

| Primitive (TerminalPhone) | Rust crate | Notes |
|---|---|---|
| `tor` daemon, torrc, hostname file | `arti-client` | `TorClient::launch_onion_service`; key in the arti keystore. No *true* in-memory ephemeral key in arti 0.23 ([#1186](https://gitlab.torproject.org/tpo/core/arti/-/issues/1186)) — M0 approximates it with a temp-dir state store wiped on exit |
| `socat` SOCKS4A / TCP-LISTEN, `mkfifo` | `arti-client` streams | `DataStream` read/write halves; no SOCKS hop |
| `openssl enc` (AES-CBC) + `openssl dgst` (HMAC) | `snow` (Noise) | AEAD transport; replaces encrypt-then-MAC entirely |
| `openssl ... -pbkdf2` (secret at rest) | `argon2` | memory-hard KDF; PBKDF2 was the weak link |
| `/dev/urandom`, `od`, `tr` | `getrandom` / `OsRng` | |
| `opusenc` / `opusdec` | `audiopus` | libopus binding, statically linkable |
| `arecord`/`aplay`/`rec`/`play`/`ffmpeg`/`termux-microphone-record` | `cpal` | single cross-platform capture+playback abstraction |
| `sox` voice effects | `fundsp` or hand-rolled | pitch / overdrive / flanger / echo / highpass / tremolo as DSP nodes |
| `stty` raw, ANSI, `tput` | `crossterm` | raw mode + key events + alt-screen |
| `qrencode` | `qrcode` | onion address → terminal QR code |
| config `source`, PID files, `$$` temps | in-memory structs | optional persisted config parsed, never `eval`'d |
| key zeroization (none) | `zeroize` + `mlock` | secrets wiped on drop, pages locked |
| `install_deps`, package-manager branches | — | deleted; no runtime deps |

## Audio Pipeline

Canonical internal format: **PCM S16LE, mono, 8 kHz** (matches TerminalPhone; good
for speech over a high-latency circuit). Opus is configured for speech mode at
approximately 16 kbps using 60 ms frames.

Three tokio tasks manage the pipeline:

- **TX task:** `cpal` input callback fills a lock-free ring (`rtrb`/`ringbuf`). A
  frame pump pulls 60 ms windows, applies optional DSP, opus-encodes,
  Noise-encrypts, frames the result, and writes it to the stream. Gated by PTT
  state — when PTT is not active the pump idles; the mic stays open but frames are
  dropped.

- **RX task:** reads frames from the stream, Noise-decrypts, opus-decodes, and
  pushes decoded PCM to a playback ring drained by the `cpal` output callback.

- **Control task:** owns the session finite-state machine and the PTT signal; fans
  control verbs over `tokio::sync::mpsc` channels.

**Latency note:** Tor adds 100–500 ms of one-way latency. Keep local buffering
minimal and size rings for one or two frames, not seconds. See issue #5 for the
open jitter-buffer design question.

## Transport and Crypto

**Tor layer (arti):** The onion service is hosted in-process using `arti-client`.
The same `TorClient` also dials the peer's `.onion`. The onion address encodes the
server's public key, so connecting to the correct address authenticates the
responder at the Tor layer.

**App layer (Noise via `snow`):** A Noise handshake (candidate patterns `NNpsk0`
or `XKpsk2`) keyed by a shared secret provides mutual authentication, forward
secrecy, and a clean key schedule on top of Tor. This replaces TerminalPhone's
hand-rolled cipher-announce + PBKDF2-per-chunk + HMAC-with-nonce-log scheme.
Replay protection comes from Noise transport nonce sequencing — the nonce-log file
disappears.

> **M0 transport learning — Tor streams have no half-close.** A Tor `END` cell terminates
> the stream in *both* directions; there is no TCP-style `shutdown(write)` that leaves the
> read side open. Dropping an accepted stream sends `END` with the default reason `MISC`
> (`tor-proto` `CloseStreamBehavior::default`), which the peer's reader surfaces as an
> *error*, not a clean EOF. The correct close is **read → write → flush → drop** (never
> `shutdown`-then-read). Length-framed protocols (see [Protocol](Protocol) / `shroud-proto`)
> should read by length and tolerate the `MISC` end rather than relying on EOF. Full detail
> in `REVIEW.md`.

**arti restricted discovery (client auth):** Can optionally gate who can even reach
the service, complementing (not replacing) the Noise PSK. Design decision deferred
to M2.

See the [Protocol](Protocol) page for wire-level details.

## UI / Process Model

Two viable shapes are under consideration:

1. **TUI monolith** — `crossterm` + `ratatui`. Closest to TerminalPhone, runs over
   SSH, minimal attack surface, single binary. PTT via key events. Simplest path
   to M3.

2. **Headless daemon + thin clients** — engine exposes a local control socket (UDS
   on Unix, named pipe on Windows). PTT becomes a control message. This makes
   physical hardware (a pocket-dial device, a door station) a first-class client of
   the same engine, and lets a TUI, CLI, or GUI all be thin front-ends.

**Settled recommendation:** Because `shroud-core` is a library from day one, the
decision is safely deferred to M3/M5. M0–M2 are identical under either approach.

## Platform Targets

| Platform | Build target |
|---|---|
| Linux | musl static (`x86_64-unknown-linux-musl`) |
| macOS | standard `aarch64-apple-darwin` / `x86_64-apple-darwin` |
| Windows | `x86_64-pc-windows-msvc` |
| Android/Termux | `aarch64-linux-android` |

All targets share the same codebase; audio is abstracted through `cpal` and Tor
through `arti-client`.
