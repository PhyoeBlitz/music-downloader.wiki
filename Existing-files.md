# Existing files

Fix songs you already downloaded, without downloading them again. In the app, choose the song
list and folder they were downloaded with, then use the **Existing files** menu.

## Add album covers

**Existing files → Add album covers** (`--add-artwork`) embeds covers into files that don't
have one. Files that already have a cover are skipped. Handy for songs downloaded before covers
were supported; import them into Apple Music again afterwards.

```powershell
music-downloader --csv songs.csv --out D:\Music --add-artwork
```

## Rename between numbered and plain names

| Menu item | Option | Result |
|---|---|---|
| Rename to plain names | `--rename plain` | `01_Duality_0001.mp3` → `Duality.mp3` |
| Rename to numbered names | `--rename numbered` | `Duality.mp3` → `01_Duality_0001.mp3` |

Use the same song list, in the same row order, as when the files were downloaded. Preview first
on the command line:

```powershell
music-downloader --csv songs.csv --out D:\Music --rename plain --dry-run
```
