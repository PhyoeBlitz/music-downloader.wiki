# Using the app

![The Music Downloader app](https://raw.githubusercontent.com/PhyoeBlitz/music-downloader/main/docs/screenshot.png)

## Your first download

1. **Song list (CSV)**: choose your list with **Browse…**, or drop the CSV onto the window.
   No list yet? Use **File → Import playlist or album…** or **File → New song list…**
   (see [[Song lists|Song-lists]]).
2. **Save to folder**: where the music goes. You can drop a folder onto the window too.
3. Pick the **Options** (below).
4. Click **⬇ Download**. The log shows each song; the progress bar shows how many are done.
5. Click **■ Stop** at any time. Finished songs are kept, and the next run continues where it stopped.
6. If songs failed, click **↻ Retry failed (n)**. **File → Open log file** shows why each one failed.

For one song without a list, paste its link into **Song link** and click **⬇ Download song**
(see [[Single songs|Single-songs]]).

## Options

| Option | What it does |
|---|---|
| **Format** | **MP3**, or **M4A (original quality)**: YouTube's own audio, no re-encoding |
| **MP3 quality (kbps)** | MP3 bitrate, 192 by default |
| **Number file names (01_Song_0001)** | Off saves plain names like `Duality.mp3` |
| **Embed album cover** | Adds the cover (YouTube thumbnail, cropped square) |
| **Use CSV names as song titles** | Title tag from the list, track number from the row order |
| **Use category as artist** | Writes the category as artist and album artist |
| **Parallel downloads** | Songs at once (2 by default). Keep it low to avoid YouTube's bot check |
| **YouTube sign-in** | Only for age-restricted songs. See [[YouTube sign-in\|YouTube-sign-in]] |

Details on names and tags: [[File names and tags|File-names-and-tags]].

## Buttons

| Button | What it does |
|---|---|
| **Edit…** | Opens the song list editor |
| **⬇ Download** / **■ Stop** | Start or stop downloading the list |
| **↻ Retry failed (n)** | Downloads only the songs in `failed.csv` again |
| **Existing files** | Add album covers, or rename between numbered and plain names. See [[Existing files\|Existing-files]] |
| **Open folder** | Opens the output folder |

## Menus

| Menu | Items |
|---|---|
| **File** | Import playlist or album…, New song list…, Edit song list…, Open log file, Exit |
| **Language** | English, 日本語, မြန်မာ |
| **Help** | Check for updates, Check for updates at startup, Website, Report a problem, About |

## Settings

The app remembers your song list, folder and options in
`%APPDATA%\MusicDownloader\settings.json` (on macOS and Linux: `~/.config/MusicDownloader/`).
