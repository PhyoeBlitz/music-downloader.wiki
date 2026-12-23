# Command line

The command is `music-downloader` (winget, Scoop, pip), `MusicDownloader.exe` (zip), or
`python -m music_downloader`. `-h` lists every option.

## Examples

```powershell
music-downloader --csv songs.csv                                  # download to .\downloads
music-downloader --csv songs.csv --out D:\Music --no-numbering    # plain names: Song.mp3
music-downloader --csv songs.csv --format m4a                     # original quality
music-downloader --csv songs.csv --cookies-from-browser firefox   # age-restricted songs
music-downloader --csv songs.csv --artist-from-category           # category = artist tag
music-downloader --url "https://music.youtube.com/watch?v=..."   # one song, no list
music-downloader --from-playlist "https://music.youtube.com/playlist?list=..." --csv new.csv
music-downloader --csv songs.csv --rename plain --dry-run         # preview a rename
music-downloader --csv songs.csv --add-artwork                    # add covers, no re-download
```

## Downloading

| Option | Description |
|---|---|
| `--csv FILE` | Song list (required unless `--url`) |
| `--url URL…` | Download these songs without a list, named after the song |
| `--out DIR` | Output folder (default `downloads`) |
| `--format mp3\|m4a` | `mp3` (default) or `m4a` (original audio, no re-encoding) |
| `--quality KBPS` | MP3 bitrate (default 192) |
| `--workers N` | Songs downloaded in parallel (default 2, keep it low) |
| `--no-numbering` | Save as `Song.mp3` instead of `01_Song_0001.mp3` |
| `--no-artwork` | Don't embed album covers |
| `--youtube-tags` | Keep YouTube's title in the tags instead of the list's name and track number |
| `--artist-from-category` | Write the category as artist and album artist |
| `--cookies-from-browser BROWSER[:PROFILE]` | Use your browser's YouTube sign-in |
| `--cookies FILE` | Use an exported `cookies.txt` |
| `--js-runtime NAME` | `auto` (default), `node`, `deno`, `bun`, `quickjs`, `quickjs-ng` or `none` |
| `--log FILE` / `--no-log` | Log file (default `<out>/music-downloader.log`, appended) / no log |

## Other modes (no downloading)

| Option | Description |
|---|---|
| `--from-playlist URL…` | Create or extend `--csv` from playlists, albums or an artist's releases page |
| `--category NAME` | With `--from-playlist`: one folder for everything. With `--url`: the folder inside `--out` |
| `--rename plain\|numbered` | Rename files already in `--out` |
| `--dry-run` | With `--rename`: only show what would change |
| `--add-artwork` | Embed covers into files already in `--out` |
| `--check-update` | Check GitHub for a newer version |
| `--version` | Show the version |

## Stopping and resuming

Press **Ctrl+C** to stop (twice to quit immediately). Run the same command again to continue:
finished songs are skipped, so only new and failed songs are downloaded.

## Scripting tips

- Quote links in PowerShell: `&` in a URL otherwise starts a new command.
- Several lists into one library: run each with the same `--out`.
- The command line only checks for updates with `--check-update`.
