# tape

A retrowave cassette-style offline mp3 player PWA with playlists, shuffle, loop (off / all / one), 11 skins (settings gear), and tap-the-tape zoom. Adapts to phones, tablets and desktop. Tracks you add are stored on-device (IndexedDB); nothing is uploaded anywhere.

## Deploy (GitHub Pages)
1. Create a new GitHub repo and push these files to the `main` branch root.
2. Repo **Settings → Pages → Build and deployment**: Source = *Deploy from a branch*, Branch = `main` / `(root)`.
3. Open `https://<your-username>.github.io/<repo>/` in **Safari** on your iPhone.
4. Share button → **Add to Home Screen**.

## Notes
- If you change any file, bump `CACHE` in `sw.js` (e.g. `tape-v2`) so installed copies update.
- iOS may evict storage for web apps you don't use for a long time; keep your originals backed up.

## Features
- Skins (⚙): 11 looks, saved on the device. Tap the tape to zoom.
- Playlists, favorites (♥), recent, search.
- Song title, artist and cover art are read from the mp3's tags.
- Resumes the last song and position when you reopen the app.
- Sleep timer (15 / 30 / 60 min or end of song).
- Backup / restore (⚙ → backup): export everything to one `.tapebackup` file and restore it later. Do this now and then.
- Light / dark mode: tap the sun/moon next to the gear. Every skin has both looks (gear -> appearance can return to each skin's default).
- Library sorting: a-z, z-a, newest added, oldest added, artist, album (button next to search).
- Albums tab: songs are grouped by the album name in their tags, in track order. Tap an album to open it, or play it straight from the list; playing an album plays only that album.
- Merge albums: open an album, tap "merge…" and pick the split-up albums that belong with it. "split" undoes it. Merges are included in backups.
- Merge shortcut: in the albums tab, press and hold an album to open the merge picker with that album as the one to keep.
