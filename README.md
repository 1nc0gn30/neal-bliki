<div align="center">
  <img src="assets/hero-banner.svg" alt="Neal Bliki banner" width="100%" />
</div>

# neal-bliki

Personal site and blog/wiki for Neal Frazier. Web development notes, local SEO references for the 757 Hampton Roads area, and an interactive Pixel Pets demo.

Live site: [https://nealfrazier.tech](https://nealfrazier.tech)

[![React](https://img.shields.io/badge/React-19.0-61DAFB?logo=react&logoColor=black)](https://react.dev)
[![Vite](https://img.shields.io/badge/Vite-6-646CFF?logo=vite&logoColor=white)](https://vite.dev)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind-4.0-38B2AC?logo=tailwind-css&logoColor=white)](https://tailwindcss.com)

---

## Stack

React 19, Vite 6, Tailwind CSS 4, React Router 7. Scripts are defined in [package.json](package.json). Deploy target is Netlify ([netlify.toml](netlify.toml)).

## Architecture

Single-page app. Routes render client-side in [src/App.tsx](src/App.tsx). The `prebuild` step ([scripts/](scripts/): `generate-prerender-manifest.ts`, `generate-llms-txt.ts`, `generate-rss-feed.ts`) prepares per-route data. Then `vite build` runs with the per-route prerender plugin in [vite.config.ts](vite.config.ts). Each route gets static HTML with its own title, description, canonical tag, Open Graph tags, and JSON-LD. Output is `dist/`, served with an SPA fallback (`/*` → `/index.html`, status 200).

## Routes

| Path | Content |
| :--- | :--- |
| `/` | Homepage and service summary |
| `/locations` | 757 city selector |
| `/locations/:cityId` | City landing page |
| `/portfolio` | Work showcase |
| `/pets` | Pixel Pets demo |
| `/pets/docs` | Pets integration notes |
| `/ai-tech-stack` | AI tooling notes |
| `/calculator` | Project cost estimator |
| `/process` | Build process notes |
| `/graph` | Entity graph visualizer |
| `/audit` | SEO health checker |
| `/builds` | Deployed work list |
| `/wiki`, `/wiki/:id` | Knowledge base |
| `/blog`, `/blog/:id` | Posts |
| `/offerings`, `/contact` | Services and contact |
| `/ai`, `/social` | AI index and social feed |
| `/netlify`, `/jamstack` | Hosting notes |

## Machine-readable files

In [`public/`](public/): [`robots.txt`](public/robots.txt), [`sitemap.xml`](public/sitemap.xml), [`llms.txt`](public/llms.txt), [`llms-full.txt`](public/llms-full.txt), [`feed.xml`](public/feed.xml), [`api/`](public/api) (`index.json`, `services.json`, `tools.json`, `graph.json`, `faq.json`, `pixel-pets.json`).

---

## Local development

Requires Node.js 22+.

```bash
git clone https://github.com/1nc0gn30/neal-bliki.git
cd neal-bliki
npm install
npm run dev      # Vite dev server on port 3000
npm run lint     # tsc --noEmit type check
npm run build    # prebuild scripts + vite build
```

Verified 2026-12-10: `npm run lint` passes. `npx vite build` passes (about 4s, emits `dist/` with `index.html`, `robots.txt`, and `sitemap.xml`). Full `npm run build` runs the same Vite step after the `prebuild` scripts, so run it on a standard machine for production output. In this sandbox the `prebuild` scripts stop on a `tsx` IPC socket error (`listen EPERM`).

## Deploy

Configured in [netlify.toml](netlify.toml):

- Build command: `npm run build`
- Publish directory: `dist`
- SPA fallback: `/*` → `/index.html` (status 200)
- Security headers: `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`
- `llms.txt`, `api/*`, and `.well-known/*` served with CORS enabled

---

## Design tokens

Defined in [src/index.css](src/index.css); unchanged by this edit.

- Fonts: Space Grotesk (sans), Fraunces (serif), IBM Plex Sans, JetBrains Mono (mono)
- `--bg: #ffffff`, `--bg-soft: #f7f8fb`, `--text: #111111`, `--text-muted: #4b5563`, `--border: rgba(17, 17, 17, 0.14)`
- Accents: `--google-blue: #4285f4`, `--google-red: #ea4335`, `--google-yellow: #fbbc05`, `--google-green: #34a853`

---

## Note

`index.html` and some `public/` metadata still reference `www.nullai.tech` as canonical while the live host audited here is `nealfrazier.tech` (which redirects to `www.nealfrazier.tech`). That mismatch is intentionally left untouched per the README-only scope; updating the canonical domain is a separate change.
