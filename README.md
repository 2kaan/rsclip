<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/header-dark.png">
  <img src="docs/header-light.png" alt="RSClip" width="344">
</picture>

[![CI](https://img.shields.io/github/actions/workflow/status/2kaan/rsclip/ci.yml?branch=main&label=build)](https://github.com/2kaan/rsclip/actions/workflows/ci.yml)
[![License: GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-blue)](./LICENSE)

</div>

Instant replay for [RuneLite](https://runelite.net/) on Windows. RSClip keeps
the last 30 seconds of the game in memory (up to 5 minutes, if you want), and
pressing **F8** saves it as an MP4. The video is already encoded by then, so
saving is just a file write and a short audio encode.

- Captures only the game canvas, even when the window is covered or not
  fullscreen.
- Records only RuneLite's audio. You can add your microphone or other apps.
- Encodes on the GPU with NVENC, QSV or AMF, or falls back to x264.
- With several clients open, follows whichever one has focus.

## Install

You need Windows 11, [Rust](https://rustup.rs/) and
[FFmpeg](https://ffmpeg.org/download.html).

```powershell
winget install Gyan.FFmpeg
git clone https://github.com/2kaan/rsclip.git
cd rsclip
cargo run --release
```

Open RuneLite, press **▶** in RSClip, and press **F8** whenever you want a clip.
Clips go to `Videos\RSClips`. Buffer length, FPS, resolution, encoder and audio
sources are all in the settings screen.

If FFmpeg isn't on your `PATH`, put `ffmpeg.exe` next to `rsclip.exe`. NVENC
with FFmpeg 8 needs NVIDIA driver 570 or newer. On an older driver, use an
FFmpeg 7.1 build instead.

Windows 10 1903+ can record video, but RuneLite-only audio needs build 20348,
which only Windows 11 has.

## Troubleshooting

- **"RuneLite not found"**: RSClip looks for a window titled `RuneLite` or
  `RuneLite - <name>`.
- **No `(canvas)` tag**: RSClip couldn't find the game canvas, so it records
  the whole window. Some plugin layouts cause this.
- **Dropped frames going up**: the encoder can't keep up. Lower the FPS, pick a
  faster preset, or use a hardware encoder.

## License

[GPL-3.0-only](./LICENSE)
