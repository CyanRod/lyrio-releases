<div align="center">

<img src="package/content/Assets/logo.png" width="88" alt="Lyrio logo">

# Lyrio

**A Dynamic-Island-style notch, music player, Friends hub, KAJO voice assistant and optional glass dock for Windows 11.**

[![Latest release](https://img.shields.io/github/v/release/CyanRod/lyrio-releases)](https://github.com/CyanRod/lyrio-releases/releases/latest)
[![Licence: MIT](https://img.shields.io/badge/licence-MIT-blue)](LICENSE)
![Windows 11](https://img.shields.io/badge/Windows-11-0078D4)

### [⬇ Download Lyrio-Setup.exe](https://github.com/CyanRod/lyrio-releases/releases/latest/download/Lyrio-Setup.exe)

[Portable ZIP (x64)](https://github.com/CyanRod/lyrio-releases/releases/latest/download/Lyrio-portable-x64.zip) · [SHA-256 checksums](https://github.com/CyanRod/lyrio-releases/releases/latest/download/SHA256SUMS.txt) · [All releases](https://github.com/CyanRod/lyrio-releases/releases)

</div>

Lyrio sits at the top of your Windows 11 screen as a compact pill. Hover or
click to open it into a fast, native Rust + Direct2D island with your music,
everyday tools, friends and voice assistant — all packaged in a **single
self-contained executable** (offline fonts and 3D gesture art included).

## Highlights

- **Now (Music & Clock):**
  - Full-width hero player when a track has no lyrics (or when clock is off).
  - Smooth VSync-driven synced lyrics (LRCLIB), 7 audio-reactive player backdrops and 5 closed-notch animations.
  - **Song Moments:** bookmark a track timestamp/lyric line and share it to Friends, Sparks, clipboard or PNG card.
  - **Player-only mode:** turn off **Clock while music plays** to hide the time across the closed notch, expanded player and standby.
  - **Standby & Clock themes:** 20 bundled offline fonts, presets, custom colours, seconds/date toggles and starry sky.
- **Launchpad Tools (2-row drawer):** hover the **`⊞`** trigger (or press `Ctrl+Tab` / `Alt+←/→`) to jump across **Calendar**, **Todo**, **Timer**, **Weather**, **Notes**, **System**, **Search** (`Alt+Space`), **Clipboard**, **Send nearby** (file shelf) and **Utilities** (screenshots & format conversion).
- **Friends & 3D Gestures:** private circles with presence, live track sharing, 33 embedded animated Fluent 3D gestures and Sparks photo memories.
- **KAJO Voice Assistant & DeskDive:** floating-eye OLED assistant right inside the notch, optional Xiaozhi / Gemini / OpenAI-compatible / DeepSeek / Ollama integration, WASAPI voice trigger and guarded Windows automation with a physical mouse/keyboard brake.
- **Optional Glass Dock:** replace the Windows taskbar with a compact glass dock (off until enabled in Settings).
- **Signed Auto-Updates:** installed copies check `CyanRod/lyrio-releases` every 10 minutes and verify every update with an ECDSA P-256 signature before installing.

## Installation

### Installer (`Lyrio-Setup.exe`)
1. Download `Lyrio-Setup.exe` from the latest release.
2. Run it and choose where to install (default: `%LocalAppData%\Programs\Lyrio`).
3. If Windows SmartScreen warns about an unrecognized app (GitHub builds are not Authenticode-signed yet), click **More info → Run anyway**.

### Portable (`Lyrio-portable-x64.zip`)
1. Extract the zip anywhere you like.
2. Run `Lyrio\lyrio.exe`. Settings and local files stay inside `Lyrio\data\`.

### Verify integrity (SHA-256)
Compare the downloaded file hash against `SHA256SUMS.txt`:

```powershell
Get-FileHash .\Lyrio-Setup.exe -Algorithm SHA256
```

## Privacy & Credits

- Read [PRIVACY.md](PRIVACY.md) for local storage details and optional online services.
- Lyrio is released under the [MIT License](LICENSE). See [NOTICE.md](NOTICE.md) for attribution to **PixelPerch** by Rover1218 (MIT), **Microsoft Fluent Emoji animated** (MIT), and the bundled offline clock fonts.

## Feedback & Bug Reports

Please report issues or feature ideas in [CyanRod/lyrio-releases/issues](https://github.com/CyanRod/lyrio-releases/issues).
