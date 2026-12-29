# atlas-008-shortcircuit-xt

**Splice deck** · Cut a clip into eight playable slices.

![Atlas 008 Splice deck CLAP editor with Offset, Speed, Gate and Reverse controls](docs/screenshot.png)

[More in Samplers and loops](https://github.com/offlineartisan/gedk-atlas#samplers-and-loops) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [surge-synthesizer/shortcircuit-xt](https://github.com/surge-synthesizer/shortcircuit-xt) (MIT) as a real-time stereo CLAP plugin (Sampler / MIDI / Utility) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Open-source Shortcircuit XT sampler plugin

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-008-shortcircuit-xt/releases) page:

- **Linux (`x86_64`)**: `atlas-008-shortcircuit-xt-linux-x86_64.clap.tar.gz` — extract `atlas-008-shortcircuit-xt.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-008-shortcircuit-xt-macos-arm64.clap.tar.gz` — extract `atlas-008-shortcircuit-xt.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=8 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_008_shortcircuit_xt.so` to `atlas-008-shortcircuit-xt.clap`.
On macOS, package `target/release/libatlas_008_shortcircuit_xt.dylib` into `atlas-008-shortcircuit-xt.clap/Contents/MacOS/atlas-008-shortcircuit-xt`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
