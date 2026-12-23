# Troubleshooting

Each run writes `music-downloader.log` in the output folder (**File → Open log file**), and
failed songs are listed with a tip in `failed.csv`.

| Message | Fix |
|---|---|
| `Could not find ffmpeg` | `winget install Gyan.FFmpeg` and restart the app, or put `ffmpeg.exe` and `ffprobe.exe` next to the exes |
| `Sign in to confirm you're not a bot` | Wait a while, lower **Parallel downloads** to 1, or use [[YouTube sign-in\|YouTube-sign-in]] |
| `Sign in to confirm your age` | Use [[YouTube sign-in\|YouTube-sign-in]] |
| `This video is unavailable` / `Private video` | The link no longer works: find the song again and replace the link |
| `The cookies.txt file was not found` | Choose the file again, or switch sign-in to **None** |
| Could not read browser cookies | Close Chrome / Edge first, use Firefox, or use `cookies.txt` |
| Not a YouTube link | Only YouTube and YouTube Music links are supported |
| Downloads suddenly all fail | [[Update\|Updating]] to the latest version |
| "Windows protected your PC" | See [[Installation#windows-protected-your-pc\|Installation]] |
| `music-downloader` is not recognized | Open a new terminal, or use `python -m music_downloader` |

## Covers don't show

- Check **Embed album cover** was on, or run **Existing files → Add album covers**.
- Apple Music / iTunes: remove the songs from the library and import them again; it caches old artwork.

## Still stuck?

[Open an issue](https://github.com/PhyoeBlitz/music-downloader/issues/new) (**Help → Report a problem**) with the version (**Help → About**)
and the lines from the log around the error. Remove cookies or personal paths before posting.
