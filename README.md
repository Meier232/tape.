# tape

A retrowave cassette-style offline mp3 player PWA with playlists, shuffle and loop (off / all / one). Tracks you add are stored on-device (IndexedDB); nothing is uploaded anywhere.

## Deploy (GitHub Pages)
1. Create a new GitHub repo and push these files to the `main` branch root.
2. Repo **Settings → Pages → Build and deployment**: Source = *Deploy from a branch*, Branch = `main` / `(root)`.
3. Open `https://<your-username>.github.io/<repo>/` in **Safari** on your iPhone.
4. Share button → **Add to Home Screen**.

## Notes
- If you change any file, bump `CACHE` in `sw.js` (e.g. `tape-v2`) so installed copies update.
- iOS may evict storage for web apps you don't use for a long time; keep your originals backed up.
