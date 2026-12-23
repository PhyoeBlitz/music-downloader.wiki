# Single songs

Download one song (or a few) straight from its link, with no song list.

## In the app

1. Choose **Save to folder**.
2. Paste the link into **Song link**.
3. Click **⬇ Download song**, or press Enter.

The song is saved as `Duality.mp3` (or `.m4a`) in your folder, with the format, quality,
album cover and sign-in options you picked.

## On the command line

```powershell
music-downloader --url "https://music.youtube.com/watch?v=B2lmOei7qfk"
music-downloader --url URL1 URL2 --out D:\Music --category Slipknot
```

`--category` saves into that folder inside `--out` (here `D:\Music\Slipknot\`).

## How it differs from a song list

| | Single song | Song list |
|---|---|---|
| File name | Song title from YouTube: `Duality.mp3` | Your name, numbered unless you turn it off |
| Tags | YouTube's title and artist | Your names and track numbers (by default) |
| `failed.csv` | Not changed | Written when songs fail |

## Links that work

YouTube and YouTube Music song links: `music.youtube.com/watch?v=…`, `youtube.com/watch?v=…`,
`youtu.be/…`. For playlists and albums, use **File → Import playlist or album…**
(see [[Song lists|Song-lists]]).
