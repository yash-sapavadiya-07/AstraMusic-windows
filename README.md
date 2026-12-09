<div align="center">

# Astra Music (Windows Desktop)

**100% Free, Ad-Free & Account-Free Music Player for Windows 10 / 11 (x64)**

[![Windows](https://img.shields.io/badge/Windows-v1.1.0%20(x64)-0078D6?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/yash-sapavadiya-07/Astra-Music/releases)
[![Engine](https://img.shields.io/badge/Engine-Go%20%2B%20Direct3D%2011-00ADD8?style=for-the-badge&logo=go&logoColor=white)](https://github.com/yash-sapavadiya-07/Astra-Music)
[![License](https://img.shields.io/badge/License-GPL--3.0-D71921?style=for-the-badge)](LICENSE)
[![Account](https://img.shields.io/badge/Account-Not%20Required-000000?style=for-the-badge)](https://github.com/yash-sapavadiya-07/Astra-Music)

*Stream, download, and enjoy music on Windows with **Nothing OS** & **Matugen** aesthetics, **60 Hz / 144 Hz** animation pacing, background tray playback, and zero ads or sign-in requirements.*

</div>

---

## Features

- **100% Free & Account-Free**: No Google or YouTube account sign-in required. Create local playlists, like songs (saved to **Liked Songs**), track listening history, and download any song, video, or episode for offline playback.
- **Nothing OS + Matugen Theme Engine**: Pure `#000000` OLED dark and `#F4F4F4` light surfaces with Nothing Red (`#D71921`) accents, **System / Light / Dark** modes, and dynamic **Artwork / Matugen** color extraction.
- **60 Hz (Default) & 144 Hz Refresh Rate**: Switch UI animation pacing anytime in **Settings → Appearance**.
- **High-Speed, Lag-Free Architecture**:
  - `512 MiB` decoded artwork cache & `128 MiB` source cache
  - `24` parallel artwork workers with `ApproxBiLinear` scaling
  - Keep-alive HTTP connection pooling (`64` idle connections)
  - Coalesced UI frame updates and tuned GC pacing
  - Pre-bundled `ffmpeg.exe`, `yt-dlp.exe`, and `qjs.exe` (no manual `PATH` setup needed)
- **Background Playback & Desktop Widget**:
  - Closing the window minimizes Astra Music to the Windows system tray so music keeps playing in the background (right-click tray icon for **Open Astra Music** / **Quit**).
  - Toggle the floating **Desktop widget** (mini player) directly from the bottom player bar.
- **Full-Screen 3D Art, Synced Lyrics & 10-Band EQ**:
  - Cursor-reactive 3D album art and click-to-seek synced lyrics.
  - 10-band Equalizer (`31 Hz – 16 kHz`), loudness normalization, crossfade, playback speed, and Windows System Media Transport Controls (SMTC).

---

## Installation (Windows 10 / 11 x64)

1. Download **`Astra-Music-1.1.0-windows-amd64-setup.exe`** from [Releases](https://github.com/yash-sapavadiya-07/Astra-Music/releases).
2. Run the installer and follow the setup wizard.
3. Launch **Astra Music** from your Desktop or Start Menu.

---

## Keyboard Shortcuts

| Action | Shortcut |
| --- | --- |
| Search songs, albums, artists, podcasts | `Ctrl+K` / `Ctrl+F` |
| Home / Explore / Library | `Ctrl+1` / `Ctrl+2` / `Ctrl+3` |
| Open Settings | `Ctrl+,` |
| Refresh view | `Ctrl+R` |
| Close player panel / Full screen | `Esc` |
| Zoom in / out / reset | `Ctrl+=` / `Ctrl+-` / `Ctrl+0` |

---

## Building from Source (Windows)

1. Install **Go `1.27+`**.
2. Apply the Windows `dux-go` patch (for `lyrics/command.go`):
   - Copy `github.com/duxlabs-dev/dux-go` to `.mygo/dux-go/module`, apply `patches/dux_go_lyrics_windows.patch`, and create `.mygo/dux-go/go.mod`.
3. Ensure `ffmpeg.exe`, `yt-dlp.exe`, and `qjs.exe` are placed in `resources/windows-amd64/bin/`.
4. Run tests and build the Windows installer:
   ```powershell
   $env:GOFLAGS = "-modfile=.mygo\dux-go\go.mod"
   go test ./internal/m3 ./internal/settings ./internal/artwork ./internal/report ./internal/danklyrics
   go tool mygo build -platform windows/amd64
   ```

---

## Developer

- **yashsapavadiya** — [GitHub](https://github.com/yash-sapavadiya-07) · [Website](https://yash-sapavadiya.netlify.app/)

---

## License

Astra Music is free and open-source software licensed under the **GNU General Public License v3.0 (GPL-3.0)**. See [LICENSE](./LICENSE) for details.
