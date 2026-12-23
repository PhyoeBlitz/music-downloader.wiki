# File names and tags

## Numbered or plain names

| Setting | File name |
|---|---|
| Numbered (default) | `Slipknot/01_Duality_0001.mp3` |
| Plain (**Number file names** off, `--no-numbering`) | `Slipknot/Duality.mp3` |

In a numbered name, `01` is the song's position in its category and `0001` is a code unique
across the whole list. The code is always written to the Comment tag, so plain files can still be
matched to the list. You can switch later without downloading again: see [[Existing files|Existing-files]].

## Tags

| Tag | Default | With **Use CSV names** off (`--youtube-tags`) | With **Use category as artist** (`--artist-from-category`) |
|---|---|---|---|
| Title | The list's `name` | YouTube's title | |
| Track number | Position in the category | Not set | |
| Artist | From YouTube | From YouTube | The category |
| Album artist | The song's main artist | The song's main artist | The category |
| Comment | The search code (`0001`) | The search code | |

Album artist is the **main** artist, so songs with featured artists stay under one artist in
Apple Music instead of being split.

## Album covers

The YouTube thumbnail is cropped square and embedded in the file, in a form Apple Music / iTunes,
Windows Media Player and most players read. Turn it off with **Embed album cover** or `--no-artwork`.

## MP3 or M4A

| | MP3 | M4A |
|---|---|---|
| Quality | Re-encoded, 192 kbps by default (`--quality`) | YouTube's original AAC audio, no re-encoding |
| Size | Larger | Smaller |
| Plays in | Everything | Apple Music, iTunes, phones, most players |

Choose M4A for the best quality; MP3 for the widest compatibility.
