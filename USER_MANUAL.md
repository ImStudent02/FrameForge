# FrameForge v1.4

Tiny CLI wrapper around FFmpeg for creating static-artwork music videos.

## System Requirements

### Portable Builds (with bundled FFmpeg)
- **Windows Portable:** 64-bit Windows (x86_64 / Windows 10 or 11).
- **Linux Portable:** 64-bit Linux (x86_64).
- **ARM64 / macOS / Other Architectures:** The bundled FFmpeg binaries are built for **x86_64**. On ARM64 (e.g., Raspberry Pi, Apple Silicon) or other architectures, install FFmpeg for your system architecture (`brew install ffmpeg`, `sudo apt install ffmpeg`, etc.) and use the lightweight script release.

### Lightweight Release (without bundled FFmpeg)
- Download and install **FFmpeg** (which includes `ffmpeg` and `ffprobe`), and add it to your system **PATH** so FrameForge can run it from any folder:
  - **Windows:** Install via `winget install Gyan.FFmpeg` (this sets it up automatically), or download FFmpeg, extract it, and add its `bin` folder to Windows Environment Variables (`Path`).
  - **Linux:** `sudo apt install ffmpeg` (Ubuntu/Debian) or your distro's package manager.
  - **macOS:** `brew install ffmpeg`
- **Windows:** `frameforge_v1.4.bat` (uses built-in PowerShell)
- **Linux / macOS:** `frameforge.sh` (Bash 4+)

---

## Usage

### Windows
1. Double-click `frameforge_v1.4.bat` (or run it from Command Prompt / PowerShell).
2. Enter the **Image path** and **Audio path** (you can drag and drop files into the window).
3. Choose an aspect ratio (`1–7`).
4. Enter an **Output directory** (or press Enter to save in the current directory).

### Linux
1. Extract the archive and open a terminal in the extracted folder.
2. Make the script executable (first time only):
   ```bash
   chmod +x frameforge.sh
   ```
   *(If using the portable build, also ensure `ffmpeg` and `ffprobe` are executable: `chmod +x ffmpeg ffprobe`.)*
3. Run the script:
   ```bash
   ./frameforge.sh
   ```
4. Enter the **Image path**, **Audio path**, **aspect ratio**, and **Output directory** (leave blank for the current directory).

---

## Behavior (v1.4)

- Reads the source image dimensions automatically and expands the canvas to match the selected aspect ratio (even dimensions, black padding).
- Keeps the entire image visible without cropping.
- Encodes a static H.264 video (`1 fps`, `-preset medium`, `-tune stillimage`, `-crf 18`, `yuv420p`) synced to the audio duration.
- Encodes audio to AAC (`192k`) for broad MP4 compatibility.
- Saves `<audio_filename>.mp4` in the chosen output directory and verifies both video and audio streams with `ffprobe`.
