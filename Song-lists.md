# Song lists

A song list is a CSV file with a header row:

```csv
name,category,link
Duality,Slipknot,https://music.youtube.com/watch?v=B2lmOei7qfk
Psychosocial,Slipknot,https://music.youtube.com/watch?v=-XlW-cyAdiw
```

| Column | Meaning |
|---|---|
| `name` | Song title for the file name and title tag. Blank = use the video title |
| `category` | Folder name, e.g. the artist. Optional column |
| `link` | YouTube or YouTube Music link. Several links in one cell (separated by `,` `;` or a new line) are all downloaded |

- Links to other sites are skipped and listed as failed.
- Excel works: save as **CSV UTF-8** so Japanese and Burmese names keep their characters.
- Example lists are in [`examples/`](https://github.com/PhyoeBlitz/music-downloader/tree/main/examples).

## Making a list from a playlist or album

**File → Import playlist or album…** (or `--from-playlist` on the [[command line|Command-line]]):

1. Paste a YouTube Music **playlist**, **album**, or an **artist's releases page** link.
2. **Folders**: one folder per artist, or one folder for everything (type its name).
3. **Song list to create or add to**: a new CSV, or an existing one to extend.
4. Click **Import**. Big playlists take a minute.

Titles are cleaned up (`Slipknot - Duality (Official Audio)` becomes `Duality`), and songs
already in the list are skipped, so you can import into the same list again later.

```powershell
music-downloader --from-playlist "https://music.youtube.com/playlist?list=..." --csv new.csv
music-downloader --from-playlist URL1 URL2 --csv new.csv --category "Road trip"
```

## The song list editor

**Edit…** next to the song list (or **File → Edit song list…**) opens a table where you can add,
edit, delete and reorder songs without a spreadsheet program. Row order matters: it sets the
numbers in file names and the track numbers.

## Where songs are saved

```
<folder>/<category>/01_Duality_0001.mp3
```

The first number restarts for each category, the last one is unique across the list. Without
numbering: `<folder>/<category>/Duality.mp3`. See [[File names and tags|File-names-and-tags]].

## Running a list again

Finished songs are skipped instantly, so running the same list again only downloads new and
failed songs. Add songs to the end of the list to keep the existing numbers.

## failed.csv

When songs fail, `failed.csv` is written in the output folder:

| Column | Meaning |
|---|---|
| `name`, `category`, `link` | The song, as in your list |
| `error` | Why it failed, with a tip |

**Retry failed** (or running the list again) tries them again. When nothing fails, the file is
removed. Downloading a [[single song|Single-songs]] doesn't change it.

## Lists from other people

Song lists and playlists from other people are treated as untrusted: names that would leave the
output folder, odd characters and spreadsheet formulas are made safe before use.
