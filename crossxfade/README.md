# CROSSxFADE

A browser auto-DJ. Drop in a playlist of WAV or MP3 tracks and it:

1. Detects each track's BPM, beat grid, key (Camelot) and energy (1–10)
2. Orders the set by Camelot compatibility, BPM and an energy arc
3. Mixes it live at your target BPM: each new track starts on an 8-bar phrase near the end of the outgoing track's second drop or outro, high-passed. At the halfway point the bass swaps, and then the old track's lows are cut and it fades out.
4. Records the mix and exports a 320 kbps MP3

Everything runs in the browser. No audio is uploaded anywhere.

## Put it on GitHub Pages

1. Create a new public repository on github.com (for example `crossxfade`).
2. Upload `index.html` (and this README) with **Add file → Upload files**, then commit.
3. Go to **Settings → Pages**. Under "Build and deployment", set **Source** to *Deploy from a branch*, choose `main` and `/ (root)`, and click **Save**.
4. After a minute the site is live at `https://YOUR-USERNAME.github.io/crossxfade/`.

## Notes

- Use Chrome, Edge or Firefox on a computer. MP3 export loads the open-source `lamejs` encoder from a CDN, so it needs an internet connection.
- Tempo changes shift pitch (no key lock), like a turntable.
- Analysis is cached in your browser's local storage, so the same files load instantly next time.
