# Development

## Run from source

```powershell
git clone https://github.com/PhyoeBlitz/music-downloader
cd music-downloader
python -m venv .venv
.\.venv\Scripts\python -m pip install -r requirements-dev.txt
.\.venv\Scripts\python gui.py                              # app
.\.venv\Scripts\python download_music.py --csv songs.csv   # command line
.\.venv\Scripts\python -m pytest                           # tests
.\.venv\Scripts\python -m ruff check .                     # lint
```

Needs Python 3.11+ and FFmpeg on PATH.

## Layout

| Path | What it is |
|---|---|
| `music_downloader/download_music.py` | Downloading, song lists, tags, command line |
| `music_downloader/gui.py` | The Tkinter app |
| `music_downloader/updater.py` | One-click updates |
| `music_downloader/i18n.py` | App text in every language |
| `gui.py`, `download_music.py` | Launchers, also the PyInstaller entry points |
| `tests/` | pytest tests |
| `docs/` | The website (GitHub Pages), with the Japanese page in `docs/ja/` |
| `bucket/` | Scoop manifest |
| `packaging/` | winget manifests and release tools |

## Translating

App text is in `music_downloader/i18n.py`: copy the `"en"` block, translate the values, and add
the language to `LANGUAGES`. Missing keys fall back to English. Check that buttons still fit at
the smallest window size.

## Building the exes

```powershell
.\.venv\Scripts\python -m PyInstaller --onefile --console  --name MusicDownloader    --icon music_downloader/assets/icon.ico --collect-all yt_dlp_ejs download_music.py
.\.venv\Scripts\python -m PyInstaller --onefile --windowed --name MusicDownloaderGUI --icon music_downloader/assets/icon.ico --add-data "music_downloader/assets/icon.ico;music_downloader/assets" --add-data "music_downloader/assets/icon.png;music_downloader/assets" --collect-all yt_dlp_ejs --collect-all tkinterdnd2 gui.py
```

## Releases

1. Set `__version__` in `music_downloader/download_music.py` and move the changelog's
   **Unreleased** section under the new version.
2. Merge to `main` and push a `v*` tag.
3. `.github/workflows/release.yml` builds the zip and `SHA256SUMS.txt`, publishes the GitHub
   release and the PyPI package, sends the version to winget, and updates the Scoop manifest and
   the version on both website pages.

Every Monday `.github/workflows/update-ytdlp.yml` checks for a new yt-dlp and publishes a patch
release when there is one.

## Contributing

See [CONTRIBUTING.md](https://github.com/PhyoeBlitz/music-downloader/blob/main/CONTRIBUTING.md) and the
[Code of Conduct](https://github.com/PhyoeBlitz/music-downloader/blob/main/CODE_OF_CONDUCT.md). Report security problems privately as
described in [SECURITY.md](https://github.com/PhyoeBlitz/music-downloader/blob/main/SECURITY.md).
