# atlas-083-drumcraker

**Strike layers** · Trigger drum layers by key and velocity.

![Atlas 083 Strike layers CLAP editor with Velocity, Pitch, Humanize and Decay controls](docs/screenshot.png)

[More in Drums and beats](https://github.com/offlineartisan/gedk-atlas#drums-and-beats) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [Wamphyre/DrumCraker](https://github.com/Wamphyre/DrumCraker) (MIT) as a real-time stereo CLAP plugin (Sampler / MIDI / Utility) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Low-latency DrumGizmo-compatible drum sampler (incl. FreeBSD)

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-083-drumcraker/releases) page:

- **Linux (`x86_64`)**: `atlas-083-drumcraker-linux-x86_64.clap.tar.gz` — extract `atlas-083-drumcraker.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-083-drumcraker-macos-arm64.clap.tar.gz` — extract `atlas-083-drumcraker.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=83 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_083_drumcraker.so` to `atlas-083-drumcraker.clap`.
On macOS, package `target/release/libatlas_083_drumcraker.dylib` into `atlas-083-drumcraker.clap/Contents/MacOS/atlas-083-drumcraker`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
