# Star Star EPK — Vue 3 starter

A responsive Vue 3 + Vite EPK landing page for Starpitchee ("I Am Star Star").

## Requirements
- Node.js 18+ (20+ recommended)
- npm

## Run locally
```bash
npm install
npm run dev
```
Open the local URL printed by Vite (usually http://localhost:5173).

## Production build
```bash
npm run build
npm run preview
```
The production site is generated in `dist/`.

## Deploy to Vercel
The repository includes `vercel.json` for Vite SPA deployment.

1. Import the project in Vercel.
2. Vercel will detect the Vite framework and use `npm run build`.
3. The deploy output directory is `dist`.
4. Use the generated Vercel URL or connect the project to a custom domain.

## Add authentic talent images
Place approved, high-resolution images in `public/images/` using these exact filenames:
- `hero-portrait.jpg` — main hero portrait
- `content-01.jpg` — TikTok video thumbnail (3.5M views)
- `content-02.jpg` — TikTok video thumbnail (1.9M views)
- `content-03.jpg` — Facebook reel thumbnail (578K views)

The page intentionally shows neutral placeholders until authentic assets are added. Do not use AI-generated likenesses or unlicensed images. Use direct post URLs when available; current content cards link to the official profiles.

## Update content
- `src/data.js`: platform metric cards, engagement figures, demographics and social links.
- `src/App.vue`: page copy, featured post links and section content.
- `src/style.css`: all visual styling and responsive breakpoints.

## Data notes
Metrics are transcribed from the screenshots supplied in the conversation. Facebook is a 28-day snapshot with dates not visible; Instagram period is Nov 16–Dec 15; TikTok LIVE period is Nov 17–Dec 14. Instagram dashboard views may include Facebook distribution, so platform views are not added together. Verify the latest values and reporting periods with management before publishing.

## Deployment
Build with `npm run build`, then deploy the contents of `dist/` to the hosting environment configured for `starstar.alchemydev.io`. Confirm the domain's hosting and DNS configuration with the project administrator.
