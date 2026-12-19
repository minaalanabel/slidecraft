# SlideCraft

SlideCraft is an editorial AI presentation workspace. The app includes a marketing landing page, dashboard, generator, six templates, a responsive three-pane editor, LocalStorage persistence, AI-assisted editing actions, and PowerPoint export with PptxGenJS.

**Live Demo:** 

## Run locally

```bash
pnpm install
pnpm dev
```

The app runs at `http://localhost:3000`. The client uses LocalStorage for a fast first-run experience. The same project includes REST handlers in `server.mjs` for presentations and AI actions, exposed under `/api`.

## AI configuration

The included endpoints use a meaningful local fallback so the application works without credentials. To connect a provider, keep the provider key server-side in `.env.local` (never in `src/` or browser code) and replace the fallback implementation inside `POST /api/presentations/generate` and the `/api/ai/*` handlers with the provider SDK call. Validate the provider response against the slide shape before returning it to the browser.

## API surface

`GET /api/presentations` lists server-side presentations. `POST /api/presentations` creates one, `PUT /api/presentations/:id` updates one, and `DELETE /api/presentations/:id` removes one. `POST /api/presentations/generate` creates structured slide content from topic, description, audience, slide count, tone, and language. `POST /api/ai/improve`, `/api/ai/summarize`, and `/api/ai/slide` support editor actions.

## Build and deploy

```bash
pnpm build
```

This repository is deployed on Vercel and preconfigured to build the Vite frontend into `dist/` while serving `/api/*` through a serverless function:

- `vercel.json` runs `vite build`, outputs `dist`, rewrites `/api/(.*)` to `/api/index.js`, and routes all other paths to `/index.html`.
- `api/index.js` exports the Express app from `server.mjs` for Vercel; `server.mjs` skips local Vite middleware and `app.listen()` when `process.env.VERCEL` is set.
- `vite.config.js` enables the React Vite plugin for production builds.

If importing manually into Vercel, set **Application Preset** to **Other** and leave Build and Output Settings at their defaults (Vercel reads `vercel.json` and detects `pnpm` from `pnpm-lock.yaml`). Add any provider key as a Vercel environment variable, not in source control.

**Note:** `server.mjs` keeps server-side presentations in an in-memory `Map`, so serverless restarts clear server-side state—only browser `LocalStorage` persists across sessions.

## GitHub

```bash
git clone [https://github.com/minaalanabel/slidecraft.git](https://github.com/minaalanabel/slidecraft.git)
cd slidecraft
```
