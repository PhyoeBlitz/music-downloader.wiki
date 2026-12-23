# Installation

| Method | Systems | FFmpeg included | Start menu | Updates |
|---|---|---|---|---|
| **winget** | Windows 10/11 | Yes | Yes | One click, or `winget upgrade` |
| **Scoop** | Windows 10/11 | Yes | Yes | One click, or `scoop update` |
| **pip** | Windows, macOS, Linux (Python 3.11+) | No | No | One click on Windows, or `pip install -U` |
| **Zip** | Windows 10/11 | No | No | One click |

## winget

```powershell
winget install PhyoeBlitz.MusicDownloader
```

The winget listing is waiting for approval. Until it's available, use Scoop, pip or the zip.

## Scoop

```powershell
scoop bucket add music-downloader https://github.com/PhyoeBlitz/music-downloader
scoop install music-downloader
```

## pip

```powershell
pip install blitz-music-downloader
```

Install FFmpeg yourself:

| System | Command |
|---|---|
| Windows | `winget install Gyan.FFmpeg` |
| macOS | `brew install ffmpeg` |
| Debian / Ubuntu | `sudo apt install ffmpeg` |

If `pip` isn't found, use `python -m pip install blitz-music-downloader` (or `py -m pip` on Windows).

## Zip

1. Download **MusicDownloader-windows.zip** from the [latest release](https://github.com/PhyoeBlitz/music-downloader/releases/latest).
2. **Unblock it before extracting**: right-click → **Properties** → tick **Unblock** → OK,
   or in PowerShell: `Unblock-File .\MusicDownloader-windows.zip`.
3. Extract it anywhere, for example `C:\Tools\MusicDownloader`.
4. Install FFmpeg: `winget install Gyan.FFmpeg`, or copy `ffmpeg.exe` and `ffprobe.exe` next to the exes.

| File | What it is |
|---|---|
| `MusicDownloaderGUI.exe` | The app |
| `MusicDownloader.exe` | Command-line version |
| `README.txt` | Setup and usage |
| `CHANGELOG.md` | What's new |
| `sample.csv` | Example song list |

Each release also has `SHA256SUMS.txt`. To check the zip:

```powershell
(Get-FileHash .\MusicDownloader-windows.zip).Hash
```

## Starting it

| Installed with | App | Command line |
|---|---|---|
| winget, Scoop, pip | `music-downloader-gui` | `music-downloader` |
| Zip | `MusicDownloaderGUI.exe` | `MusicDownloader.exe` |
| pip, if the commands aren't on PATH | `python -m music_downloader.gui` | `python -m music_downloader` |

After installing with winget or Scoop, open a **new** terminal so the commands are found.

## "Windows protected your PC"

The exes aren't code-signed, so Windows SmartScreen warns about them. Click **More info → Run
anyway**, or unblock the zip before extracting (step 2 above). Installs with winget or Scoop don't
show the warning.

## Optional: Node.js

yt-dlp uses a JavaScript runtime to solve YouTube's player challenges. With
[Node.js](https://nodejs.org) (or Deno or Bun) installed, downloads are more reliable. See
`--js-runtime` in [[Command line|Command-line]].

## Uninstalling

| Installed with | Command |
|---|---|
| winget | `winget uninstall PhyoeBlitz.MusicDownloader` |
| Scoop | `scoop uninstall music-downloader` |
| pip | `pip uninstall blitz-music-downloader` |
| Zip | Delete the folder |

Settings are kept in `%APPDATA%\MusicDownloader`; delete that folder to remove them too.
Your downloaded music is never touched.
