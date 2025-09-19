# YT Thumbnail Inspiration (MVP)

An AI-powered Pinterest-like explorer for YouTube thumbnails. Enter a title/idea, we refine it with Gemini, fetch and rank high-performing thumbnails via YouTube Data API, and show them in a masonry grid with infinite scroll and quick save to a local collection.

## Quick Start

1. Create `.env.local` in the project root with:

```
GEMINI_API_KEY=YOUR_GEMINI_API_KEY
YOUTUBE_API_KEY=YOUR_YOUTUBE_DATA_V3_KEY
```

2. Run the dev server:

```
npm run dev
```

If `npm` is not available in your shell, install Node.js LTS from `https://nodejs.org/` and restart your terminal.

## Deploy to Vercel

1. Push this repo to GitHub (or import in Vercel).
2. In Vercel project settings, add Environment Variables:
   - `GEMINI_API_KEY`
   - `YOUTUBE_API_KEY`
3. Build & deploy. Next.js API routes will use these server-side.

Notes:
- Ensure `i.ytimg.com` and `img.youtube.com` are allowed in `next.config.ts` (already configured).
- No external packages required for MVP; works in serverless.

## Features in this MVP
- Query refinement via `/api/refine` (Gemini 1.5 Flash)
- YouTube search and ranking via `/api/search` (views+likes+comments heuristic)
- Masonry grid, infinite scroll, preview modal
- Save to local collection (`localStorage`)

## Notes
- Next.js images allow YouTube thumbnail domains via `next.config.ts`.
- Environment variables are read server-side only; do not expose keys in client code.
- This is an MVP; further work includes clustering, moodboards, export, and AI remix.
