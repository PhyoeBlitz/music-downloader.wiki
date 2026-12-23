# Updating

At startup the app asks GitHub for the latest version number. When there's a new one, a notice
**"⬆ Version x is available - click here to update"** appears. Click it, confirm, and the app
updates itself, closes and starts again.

| Installed with | What the one-click update does |
|---|---|
| Zip | Downloads the new zip from GitHub, checks it against `SHA256SUMS.txt`, replaces the exes |
| Scoop | Runs `scoop update music-downloader` |
| winget | Runs `winget upgrade --id PhyoeBlitz.MusicDownloader` |
| pip (Windows) | Runs `python -m pip install --upgrade blitz-music-downloader` |
| pip (macOS, Linux), run from source | Opens the download page |

Only one copy is kept: the update replaces the old version.

## By hand

```powershell
winget upgrade PhyoeBlitz.MusicDownloader
scoop update music-downloader
pip install --upgrade blitz-music-downloader
```

- **Help → Check for updates** checks now.
- **Help → Check for updates at startup** turns the startup check off.
- Command line: `music-downloader --check-update`.

## Why updates matter

YouTube changes often, and old versions of yt-dlp stop working. Every Monday the project checks
for a new yt-dlp and, if there is one, publishes a patch release automatically. If downloads
suddenly fail, update first.
