# FrameForge v2.2

Tiny Windows CLI wrapper around FFmpeg for creating 1-frame, bit-exact audio music videos.

> **Note:** v2.2 is currently **Windows only**. For Linux or macOS, use v1.4.

## System Requirements

### Portable Build (with bundled FFmpeg)
- **Windows Portable:** 64-bit Windows (x86_64 / Windows 10 or 11).
- Includes bundled `ffmpeg.exe` and `ffprobe.exe` in the archive—no separate installation required.
- **ARM64 / Other Architectures:** The bundled FFmpeg binaries are built for **x86_64**. On ARM64 Windows systems, install FFmpeg for your architecture and use the lightweight script release.

### Lightweight Release (without bundled FFmpeg)
- **OS:** Windows 10 or 11 (uses built-in PowerShell).
- **Script:** `frameforge_v2.2.bat`
- Download and install **FFmpeg** (which includes `ffmpeg` and `ffprobe`), and add it to your system **PATH** so FrameForge can run from any folder:
  - **Quick install:** Run `winget install Gyan.FFmpeg` in Command Prompt or PowerShell (sets up `PATH` automatically).
  - **Manual install:** Download FFmpeg, extract it, and add its `bin` folder to Windows Environment Variables (`Path`).

---

## Usage

### Windows
1. Extract the archive (if using the portable build, keep `frameforge_v2.2.bat`, `ffmpeg.exe`, and `ffprobe.exe` in the same folder).
2. Double-click `frameforge_v2.2.bat` (or run it from Command Prompt / PowerShell).
3. Enter the **Image path** and **Audio path** — you can type, paste, or drag and drop files directly into the window (raw paths, `"..."`, and `'...'` are all supported).
4. Choose an aspect ratio (`1–7`, or press **Enter** for the default `16:9` Landscape; choose `7` for a custom `W:H` ratio such as `7:5`).
5. Enter an **Output directory** (or press **Enter** to save in the current directory).

---

## Behavior (v2.2)

- Accepts raw, double-quoted (`"..."`), or single-quoted (`'...'`) drag-and-drop paths for the image, audio, and output directory.
- Reads source image dimensions and audio duration automatically via `ffprobe`, expanding the canvas to match the selected preset (`16:9` default) or custom `W:H` aspect ratio (even dimensions, black padding) without cropping.
- Dynamically calculates a simplified fractional frame rate (`1 / duration` fps) and encodes a single-frame H.264 video (`-frames:v 1`, `-preset medium`, `-tune stillimage`, `-crf 23`, `yuv420p`) spanning the full audio length.
- Preserves bit-exact audio quality by stream-copying compatible codecs (`mp3`, `aac`, `flac`, `opus`, `vorbis`, `alac`, and 32/64-bit PCM) untouched (`-c:a copy`), and losslessly wrapping other uncompressed audio (such as standard WAV) as FLAC (`-compression_level 5`).
- Saves `<audio_filename>.mkv` in the chosen output directory (or current directory if left blank), verifies video/audio streams, frame count, FPS, and sample rate with `ffprobe`, and removes incomplete files on failure.
