# Pod Tops — iOS PWA

## Install on iPhone

1. Open **pod-tops.html** in Safari on your iPhone (transfer the whole `artifacts` folder or host the files).
2. Tap the Share button (square with arrow).
3. Tap **Add to Home Screen**.
4. Name it “Pod Tops” and tap Add.

It will open full-screen like a native app (no Safari chrome).

## Add your Listen Notes API key

1. Open the app.
2. Tap the gear icon (top right).
3. Paste your Listen Notes API key and tap Save.
4. Reload the app.

Get a free key at https://www.listennotes.com/api/

## Files

- `pod-tops.html` — main app
- `manifest.json` — PWA config
- `sw.js` — service worker
- `icon-192.png` / `icon-512.png` — home screen icons

## Notes

- Currently uses curated mock data for top topics and episodes from leading Business / AI / Crypto shows.
- With a valid Listen Notes key the app is ready to switch to live search (code path is prepared).
- “Open in Apple Podcasts” uses deep links so playback stays native on iOS.
- “Listen from key moment” uses an in-page player for demo; real episodes will use enclosure URLs or Apple Podcasts timestamped links.
