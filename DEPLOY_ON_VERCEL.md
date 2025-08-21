# Deploy on Vercel

1. Create a new project on https://vercel.com and **Import** this folder from GitHub (recommended) or drag-and-drop the zip.
2. Vercel will auto-detect `vercel.json` and run:
   - `npm install`
   - `npm run build`
3. The static site will be served from `dist/public`, and API routes from `api/index.ts` (Node.js 20).

## Environment variables
- Copy `.env.example` to `.env` on Vercel's dashboard if needed.

## Local dev
```bash
npm install
npm run dev
```