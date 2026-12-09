<div align="center">

# Astra Music — Windows Desktop

**100% Free, Ad-Free, Account-Free & GPU-Accelerated Music Player for Windows 10 / 11 (x64)**

[![Platform](https://img.shields.io/badge/Windows-10%20%2F%2011%20(x64)-0078D6?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/yash-sapavadiya-07/Astra-Music/releases)
[![Version](https://img.shields.io/badge/Release-v1.1.0-D71921?style=for-the-badge)](https://github.com/yash-sapavadiya-07/Astra-Music/releases)
[![Engine](https://img.shields.io/badge/Engine-Go%20%2B%20Direct3D%2011-00ADD8?style=for-the-badge&logo=go&logoColor=white)](https://github.com/yash-sapavadiya-07/Astra-Music)
[![Account](https://img.shields.io/badge/Account-Not%20Required-111111?style=for-the-badge)](https://github.com/yash-sapavadiya-07/Astra-Music)
[![Price](https://img.shields.io/badge/Price-100%25%20Free-000000?style=for-the-badge)](https://github.com/yash-sapavadiya-07/Astra-Music)
[![License](https://img.shields.io/badge/License-GPL--3.0-D71921?style=for-the-badge)](./LICENSE)

*Stream, search, like, organize, and download music natively on Windows with **Nothing OS** & **Matugen** themes, **60 Hz / 144 Hz** animation pacing, background tray playback, and zero Electron bloat.*

</div>

---

## Why Astra Music Desktop?

- **Zero Electron Overhead** — Built natively in **Go** with **Direct3D 11** hardware-accelerated rendering, fast cold starts, and low memory footprint.
- **100% Free & Account-Free** — No Google or YouTube account sign-in required. Browse, stream, create playlists, like songs, and download tracks offline right away.
- **All-In-One Bundled Installer** — Ships pre-bundled with **`ffmpeg.exe`**, **`yt-dlp.exe`**, and **`qjs.exe`** (QuickJS), so playback and downloads work out of the box without manual `PATH` setup.
- **Signature Astra Music Aesthetic** — Crafted around **Nothing OS** (`#000000` OLED dark, `#F4F4F4` paper light, `#D71921` Nothing Red accents) alongside dynamic **Artwork / Matugen** palettes.

---

## Release Artifacts

| Artifact | Platform | Size | Description |
| :--- | :--- | :--- | :--- |
| **`Astra-Music-1.1.0-windows-amd64-setup.exe`** | Windows 10 / 11 (x64) | `70.2 MB` | Full NSIS installer with bundled `ffmpeg.exe`, `yt-dlp.exe`, and `qjs.exe` |
| **`Astra Music.exe`** | Windows 10 / 11 (x64) | `26.9 MB` | Native Direct3D 11 desktop application binary |

---

## Core Features

### 1. 100% Account-Free Library, Likes & Playlists
- **Instant Library Access**: Open **Library** directly with zero sign-in prompts or cookie gates.
- **Local Playlists**: Create playlists from any song or from the **New playlist** dialog, add/remove tracks anytime, and play them directly from **Library → Local Playlists**.
- **Local Liked Songs**: Like or unlike any track from the player bar, song row, or context menu — saved automatically to **Liked Songs** on your device.
- **Free Offline Downloads**: Download any playable song, music video, or podcast episode for offline listening with zero paywalls or account restrictions.

### 2. Nothing OS + Matugen Theme Engine & Refresh Rate
Switch themes and display pacing anytime from **Settings → Appearance**:

| Theme / Mode | Surface | Accent | Description |
| :--- | :--- | :--- | :--- |
| **Nothing OS (Dark)** | `#000000` Pure OLED | `#D71921` Nothing Red | High-contrast true-black OLED canvas with crisp white ink and Nothing Red controls |
| **Nothing OS (Light)** | `#F4F4F4` Minimal Paper | `#D71921` Nothing Red | Clean paper-white surface with deep black ink and Nothing Red accents |
| **Artwork / Matugen** | Dynamic | Adaptive | Extracts colors dynamically from currently playing album artwork or `colors.json` |
| **System / Light / Dark** | Auto / Manual | Custom | Follows Windows theme automatically or locks to Light / Dark mode |
| **Refresh Rate** | `60 Hz` / `144 Hz` | — | Switch UI animation pacing between **60 Hz (Default)** and **144 Hz** |

### 3. High-Speed, Lag-Free Architecture
Engineered for smooth scrolling, instant artwork loading, and stutter-free playback:
- **Artwork Memory & Source Cache**: `512 MiB` decoded bitmap cache and `128 MiB` compressed source cache.
- **24 Parallel Artwork Workers**: Concurrent thumbnail fetching and decoding with fast `ApproxBiLinear` scaling.
- **Keep-Alive HTTP Connection Pooling**: `64` max idle connections (`32` per host) for rapid thumbnail grid loading without repeated TLS handshakes.
- **Coalesced UI Updates & Smart Ticker**: Batches artwork completion redraws to at most once per `16 ms` frame and avoids unnecessary full-tree rebuilds during background playback.
- **Tuned Garbage Collection**: Balanced `GOGC=100` pacing and reduced background memory scavenge overhead (`5m` interval) to eliminate periodic UI micro-stutters.

### 4. Background Playback, System Tray & Desktop Widget
- **Play in Background on Close**: Closing the main window automatically minimizes **Astra Music** to the Windows system tray so your music keeps playing uninterrupted.
- **Windows Tray Menu**: Right-click the Astra Music tray icon anytime to **Open Astra Music** or **Quit**.
- **Floating Desktop Widget**: Click the **Desktop widget** button in the floating bottom player bar to pop out a compact, always-available mini-player widget.
- **Windows 11 System Media Integration**: Full support for Windows System Media Transport Controls (lock screen, volume flyout, Quick Settings, and keyboard media keys).

### 5. Immersive Player, Synced Lyrics & Audio DSP
- **Full-Screen 3D Album Art**: Cursor-reactive 3D tilted artwork view with ambient lighting and wavy or flat progress scrubber.
- **Real-Time Synced Lyrics**: Multi-provider synced lyrics with click-to-seek navigation.
- **10-Band Equalizer (`31 Hz – 16 kHz`)**: Fine-tune your sound with built-in presets, loudness normalization, configurable track crossfade (`1–12s`), and playback speed controls.

---

## Installation (Windows 10 / 11 x64)

1. Download **`Astra-Music-1.1.0-windows-amd64-setup.exe`** from the [Releases](https://github.com/yash-sapavadiya-07/Astra-Music/releases) page.
2. Double-click the installer and complete the setup wizard.
3. Launch **Astra Music** from your Desktop shortcut or Start Menu.
4. *(No extra setup required — `ffmpeg.exe`, `yt-dlp.exe`, and `qjs.exe` are already included!)*

---

## Keyboard Shortcuts

| Action | Shortcut |
| :--- | :--- |
| Search songs, albums, artists, podcasts | `Ctrl+K` / `Ctrl+F` |
| Play / Pause | `Space` |
| Next / Previous track | `Ctrl+Right` / `Ctrl+Left` |
| Home / Explore / Library | `Ctrl+1` / `Ctrl+2` / `Ctrl+3` |
| Open Settings | `Ctrl+,` |
| Refresh current view | `Ctrl+R` |
| Close player panel / Exit full screen | `Esc` |
| Zoom in / out / reset | `Ctrl+=` / `Ctrl+-` / `Ctrl+0` |

---

## Building from Source (Windows)

### Prerequisites
- **Go `1.27+`**
- Bundled media tools in `resources/windows-amd64/bin/` (`ffmpeg.exe`, `yt-dlp.exe`, `qjs.exe`)

### Steps
1. **Apply the Windows `dux-go` patch** (fixes `lyrics/command.go` Unix process-group build on Windows):
   - Copy `github.com/duxlabs-dev/dux-go` from your Go module cache into `.mygo/dux-go/module`.
   - Apply `patches/dux_go_lyrics_windows.patch`.
   - Create `.mygo/dux-go/go.mod` replacing `github.com/duxlabs-dev/dux-go` with `.mygo/dux-go/module`.
2. **Run tests**:
   ```powershell
   $env:GOFLAGS = "-modfile=.mygo\dux-go\go.mod"
   go test ./internal/m3 ./internal/settings ./internal/artwork ./internal/report ./internal/danklyrics
   ```
3. **Build the executable and NSIS setup installer**:
   ```powershell
   $env:GOFLAGS = "-modfile=.mygo\dux-go\go.mod"
   go tool mygo build -platform windows/amd64
   ```
   Output artifacts are generated in `build/windows-amd64/`.

---

## Developer

<div align="center">

**yashsapavadiya**  
*Software & Full-Stack Developer*

[![GitHub](https://img.shields.io/badge/GitHub-yash--sapavadiya--07-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/yash-sapavadiya-07)
[![Portfolio](https://img.shields.io/badge/Website-yash--sapavadiya.netlify.app-00C7B7?style=for-the-badge&logo=netlify&logoColor=white)](https://yash-sapavadiya.netlify.app/)

</div>

---

## License

Astra Music is free and open-source software licensed under the **GNU General Public License v3.0 (GPL-3.0)**. See [LICENSE](./LICENSE) for full terms.
