# Lade.Fm

Lade.Fm is a Last.fm insights dashboard that turns your listening history into clear charts, trends, and shareable highlights. It includes real‑time activity views, period filters for top artists/albums/tracks, tag/genre insights, and an album collage generator.

## Features
- Real‑time charts for daily and hourly listening
- Top artists, albums, and tracks with period filters
- Genre/tag insights and diversity scoring
- Collage generator for sharing your top albums
- Mobile‑friendly responsive layout
- Shareable profile links (`/?user=<username>`) with a one‑click **Copy link** button
- Every artist, album, track and friend card links to its Last.fm page

## Getting Started
```bash
npm install
npm run dev
```

### Last.fm API key
The app falls back to a bundled key, but Last.fm can restrict or revoke shared keys (e.g. error 33, "Pro Required"). To use your own:

1. Create a key at https://www.last.fm/api/account/create
2. Copy `.env.example` to `.env.local` and set `VITE_LASTFM_API_KEY`
3. Restart `npm run dev`

On Vercel, add `VITE_LASTFM_API_KEY` under **Project → Settings → Environment Variables** and redeploy.

Build for production:
```bash
npm run build
```

## Deployment
This project is Vercel‑ready (includes `vercel.json`). You can push to GitHub and import directly into Vercel.

## License
See `LICENSE`. The project is free to use and modify, but you must not claim authorship or ownership.
