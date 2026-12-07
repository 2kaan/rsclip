<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/header-dark.png">
  <img src="docs/header-light.png" alt="RSClip" width="344">
</picture>

**Instant replay for RuneLite on Windows. Press a hotkey to save the last 30 seconds as an MP4.**

[![CI](https://img.shields.io/github/actions/workflow/status/2kaan/rsclip/ci.yml?branch=main&label=build)](https://github.com/2kaan/rsclip/actions/workflows/ci.yml)
[![License: GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-blue)](./LICENSE)
[![Platform](https://img.shields.io/badge/platform-Windows%2011-0078D6?logo=windows11&logoColor=white)](#requirements)

</div>

RSClip keeps the last N seconds of your [RuneLite](https://runelite.net/) game
canvas in a buffer while you play. Press **F8** and the buffer is saved as an
MP4. The video is already encoded, so saving is a stream copy plus a short
audio encode, not a re-encode.

## Features

- Captures the RuneLite window through Windows Graphics Capture, so windowed,
  borderless and partly covered windows all work. No fullscreen needed.
- Crops to the game canvas, leaving out the side panels, and keeps tracking it
  if you resize the window or toggle the sidebar mid-recording.
- With several RuneLite clients open, captures whichever one has focus, and
  switches mid-recording when you click into another.
- Encodes H.264 with NVENC, QSV or AMF, and falls back to libx264 if none
  works, including when a detected encoder fails to start.
- Cuts the buffer on keyframes by video PTS, so every clip starts on a
  decodable frame and has an exact length.
- Records only RuneLite's audio, using WASAPI process loopback, so Discord and
  your browser stay out. A microphone and other apps can be added as extra
  channels.
- Lines audio up with video by wall-clock time, so sound stays in sync.
- Records at the canvas's native size by default, tagged BT.709. Scaling with
  the aspect ratio kept is optional.
- After you stop, or if RuneLite closes, the buffer can still be saved until
  you start a new session.
- The save hotkey (F8) and an optional start/stop hotkey work while the game
  has focus.

## Quick start

Requires Windows 11, [Rust](https://rustup.rs/) and [FFmpeg](https://ffmpeg.org/download.html).

```powershell
winget install Gyan.FFmpeg
git clone https://github.com/2kaan/rsclip.git
cd rsclip
cargo run --release
```

Then:

1. Launch RuneLite.
2. Press **▶** in RSClip.
3. Press **F8**. RSClip saves the last 30 seconds to `Videos\RSClips`.

There are no command-line flags. Everything is set in the settings screen and
saved between runs. If you don't install FFmpeg system-wide, put `ffmpeg.exe`
next to `rsclip.exe`. RSClip uses that copy before the one on `PATH`.

### Common setups

| Scenario | Settings |
|---|---|
| **Default** | 30 s buffer, 60 FPS, native canvas resolution, CRF 23 |
| **Long buffer** | Buffer up to 300 s |
| **High frame rate** | FPS up to 360 |
| **Fixed 1080p output** | Turn off *native resolution* and set 1920×1080. The aspect ratio is kept, and the scale filter is selectable (Lanczos by default). |
| **4K output** | Turn off *native resolution* and set 3840×2160 (up to 7680×4320). Use a hardware encoder: x264 at 4K60 drops frames on most CPUs. |
| **Specific client** | With several clients open, click into the one you want and capture switches to it. |
| **Fixed bitrate for uploads** | Rate control **CBR**, 6000 kbps by default (500 to 50000) |
| **Voice over gameplay** | Enable the microphone and pick the device. Add Discord or other apps as extra channels. |
| **No hardware encoder** | x264 preset `ultrafast` or `superfast` to keep CPU use down |

## Architecture

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/architecture-dark.png">
  <img src="docs/architecture-light.png" alt="RSClip pipeline: Windows Graphics Capture, bounded queue, ffmpeg encoder and GOP ring buffer on the video path; WASAPI audio rings; a save worker that stream-copies video and mixes audio into an MP4">
</picture>

**1. Frame capture** (`src/capture/screen.rs`)
RSClip uses Windows Graphics Capture rather than DXGI Desktop Duplication,
which is what lets it capture one window even when something covers it. The
`FrameArrived` callback runs on a WGC thread. It throttles to the target FPS,
copies the canvas region on the GPU into a staging texture, maps it, and writes
a packed BGRA frame at exactly the encoder's size. The output size is fixed for
the whole session so FFmpeg never restarts. If the source changes size, the
frame is scaled to fit and letterboxed.

**2. Frame queue** (`src/encoding/encoder.rs`)
Frames go over a bounded `crossbeam` channel of depth 2, using a small pool of
recycled buffers so nothing is allocated per frame. The capture thread never
blocks: if the queue is full, the frame is counted as dropped. A writer thread
feeds FFmpeg at a constant rate. Writes up to 20 ms late get their scheduled
timestamp, which absorbs timer jitter. If the writer falls more than 100 ms
behind, it resyncs to wall time instead of sending a burst of duplicate frames.

**3. Audio** (`src/capture/audio.rs`, `wasapi.rs`)
Each source (game, microphone, extra apps) has its own ring buffer of f32 PCM,
anchored to wall time. Gaps in delivery longer than 30 ms are filled with
silence so the sample timeline keeps matching the clock. Game audio uses WASAPI
process loopback, which needs Windows build 20348 or later. When you save, the
mixer blends the sources over the clip's exact wall-clock span.

**4. Encoding** (`src/encoding/hw.rs`)
One `ffmpeg` process runs for the whole session, reading raw BGRA on stdin and
writing MPEG-TS on stdout. At startup RSClip tests each encoder with a dummy
frame and picks the first that works. The keyframe interval equals the FPS, so
the buffer can be cut once per second.

**5. Buffer and save** (`src/encoding/buffer.rs`, `remux.rs`)
A reader thread splits FFmpeg's output into 188-byte TS packets and groups them
into GOPs, each starting on a keyframe. Old GOPs are evicted by video PTS. On
the hotkey, RSClip snapshots the ring under a short lock and hands it to a save
worker, so capture keeps running. The worker remuxes the video to MP4 by stream
copy and encodes the mixed audio to AAC. If the clip's wall-clock span and its
encoded duration differ by more than 0.1%, the video is retimed to the
wall-clock span.

## Hardware encoding

| Vendor | Encoder | Notes |
|---|---|---|
| NVIDIA | `h264_nvenc` | Maxwell (GTX 750 / 900 series) or newer |
| Intel | `h264_qsv` | iGPU with Quick Sync (Haswell+), uses NV12 |
| AMD | `h264_amf` | GCN or newer, with the AMF driver |
| any | `libx264` | Software fallback if no hardware encoder works |

NVENC in FFmpeg 8.x needs NVIDIA driver 570 or newer. On an older driver,
update it, or put the `ffmpeg.exe` from an FFmpeg 7.1 build next to
`rsclip.exe`.

## Requirements

- Windows 11. Video capture works on Windows 10 1903+, but per-process audio
  needs build 20348+, which no Windows 10 client release has.
- FFmpeg on `PATH`, or `ffmpeg.exe` next to `rsclip.exe`.
- A GPU that supports Windows Graphics Capture. Most current cards do.

## Troubleshooting

- **"FFmpeg not found"**: install FFmpeg and add it to `PATH`, or copy
  `ffmpeg.exe` next to `rsclip.exe`.
- **No audio in clips**: per-process loopback needs Windows build 20348+. On
  older builds clips are video-only. Microphone capture works on any build.
- **"RuneLite not found"**: RSClip looks for top-level windows titled
  `RuneLite` or `RuneLite - <name>` with a `SunAwt*` window class.
- **No `(canvas)` tag**: RSClip falls back to capturing the whole window. Some
  plugin layouts hide the `SunAwtCanvas` child window it looks for.
- **Dropped frames rising**: frames are only dropped when the encoder's queue
  is full, so the encoder can't keep up. Lower the FPS, pick a faster preset,
  or use a hardware encoder.

## Contributing

```powershell
cargo fmt
cargo clippy --all-targets -- -D warnings
cargo test
cargo test -- --ignored   # tests that drive a real FFmpeg
```

Open areas: HEVC/AV1 output and Linux or macOS capture backends. For anything
bigger than a small fix, open an issue first.

## License

[GPL-3.0-only](./LICENSE)
