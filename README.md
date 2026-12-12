# 🎬 FrameForge

> **Static Artwork + Audio → Ready-to-Upload MP4**  
> A lightweight, zero-bloat CLI tool for turning cover art and audio tracks into crisp, aspect-ratio-perfect videos using FFmpeg.

---

## ✨ Features

- **Smart Dynamic Canvas** — Automatically detects your image's resolution and pads it with clean black borders (`RGB 0,0,0`) to match your chosen aspect ratio without cropping a single pixel.
- **Even-Dimension Safe** — Rounds canvas dimensions to even numbers for universal `yuv420p` / H.264 compatibility.
- **Fast Static-Image Encoding (v1.4)** — Uses `1 fps` + `-tune stillimage` + `-preset medium` (`CRF 18`), encoding **10×–30× faster** than standard 25/30 fps renders with smaller file sizes.
- **Custom Output Directory** — Save your rendered `.mp4` wherever you want, or leave blank for the current folder.
- **Stream Verification** — Automatically checks the final `.mp4` with `ffprobe` to confirm both video and audio streams are valid.
- **Cross-Platform** — Native Batch script for Windows (`frameforge_v1.4.bat`) and Bash script for Linux/macOS (`frameforge.sh`).

---

## 📦 Releases

| Package | Platform | Notes |
| :--- | :--- | :--- |
| `FrameForge_v2.2_Windows.zip` | Windows | Lightweight script only (requires `ffmpeg` & `ffprobe` in `PATH`) — Windows only for now |
| `FrameForge_v2.2_Windows_Portable.7z` | Windows (x86_64) | Self-contained with bundled `ffmpeg.exe` & `ffprobe.exe` — Windows only for now |
| `FrameForge_v1.4.zip` | Windows / Linux / macOS | Lightweight scripts only (requires `ffmpeg` & `ffprobe` in `PATH`) |
| `FrameForge_v1.4_Windows_Portable.7z` | Windows (x86_64) | Self-contained with bundled `ffmpeg.exe` & `ffprobe.exe` |
| `FrameForge_v1.4_Linux_Portable.7z` | Linux (x86_64) | Self-contained with bundled `ffmpeg` & `ffprobe` |

---

## 🚀 Quick Start

1. Download the release for your OS (or clone this repo).
2. **Windows:** Double-click `frameforge_v1.4.bat`.
3. **Linux / macOS:**
   ```bash
   chmod +x frameforge.sh
   ./frameforge.sh
   ```
4. Follow the prompts: **Image path → Audio path → Aspect ratio → Output directory**.

For full setup instructions, system requirements, and architecture notes (including ARM64), see the **[User Manual v2.2](USER_MANUAL_v2.2.md)** or **[User Manual v1.4](USER_MANUAL_v1.4.md)**.
