# YouTube sign-in

Only needed for **age-restricted** songs, or when YouTube says *"Sign in to confirm you're not a
bot"* even with few parallel downloads. Your cookies are sent only to YouTube.

## From your browser (easiest)

Sign in to YouTube in your browser, then choose it under **YouTube sign-in → From browser**, or:

```powershell
music-downloader --csv songs.csv --cookies-from-browser firefox
music-downloader --csv songs.csv --cookies-from-browser "chrome:Profile 1"
```

The app offers `firefox`, `chrome`, `edge`, `brave`, `opera` and `vivaldi`; the command line also takes the other browsers yt-dlp supports, such as `chromium` and `safari`.

**Firefox works best.** Chrome and Edge lock their cookie file while they're open and encrypt it on
newer versions, so reading it often fails; close the browser first, or use `cookies.txt`.

## cookies.txt

1. Install a browser extension that exports cookies in Netscape format (for example
   "Get cookies.txt LOCALLY").
2. Open youtube.com while signed in and export the cookies.
3. Choose the file under **YouTube sign-in → cookies.txt**, or use `--cookies cookies.txt`.

YouTube rotates cookies, so export a fresh file if age-restricted songs start failing again.

> **Keep cookies.txt private.** Anyone with it can use your YouTube account. Don't share it or
> put it in a shared folder or a git repository.
