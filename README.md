# Sideline Clips — Windows Desktop Pilot

Turn split camera recordings (camcorder, GoPro, phone MP4s) and phone timestamp notes into trimmed highlight MP4 clips — **100% locally on your Windows PC**, with no uploads or subscriptions.

## Download (Windows 10/11 64-bit)

- **[Download Sideline Clips v0.2.0 Windows Installer (`Sideline.Clips_0.2.0_x64-setup.exe`, 60.3 MB)](https://github.com/AbdElrahmanGbr/sideline-clips-releases/raw/main/Sideline.Clips_0.2.0_x64-setup.exe)**
- [View Latest Release Notes](https://github.com/AbdElrahmanGbr/sideline-clips-releases/releases/latest)
- **SHA-256**: `362ADEDB7AEFB7C4DBFED8FADA46D0641D4EC875170D6E36F3A29A7257565B23`

> **Windows SmartScreen note:** Because this early pilot build isn't code-signed yet, Windows may show *"Windows protected your PC"*. Click **More info → Run anyway** to install. FFmpeg and FFprobe are bundled with the app, and Microsoft Edge WebView2 installs automatically if needed.

## How to Use It

1. **New Game…**: Select your camera's MP4 files in order. Confirm continuous split chapters (such as 9-minute camcorder chunks) or enter elapsed starts if you paused between halves.
2. **Markers & Alignment…**: Paste your timestamp notes (12-hour or 24-hour, e.g. `7:42 PM Great pass` or `19:42:15 Goal`), locate one known play in your video to sync your phone clock to the camera, and save.
3. **Confirm minute-only notes**: If you only noted the minute (like `7:42 PM`), scrub that minute in the footage and confirm the exact moment.
4. **Preview, Trim & Export**: Preview seamlessly across chapter splits, fine-tune start/end trim, and click **Export Highlight (MP4)** (with mid-export cancel & retry support).

*Standard H.264 MP4 camera files play natively; HEVC/H.265 cameras may require the Windows HEVC Video Extensions codec for raw alignment scrubbing.*
