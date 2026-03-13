# Deployment (Pretty URLs)

This site is a static multi-page site. To get clean URLs (no `.html`), it must be served by a web server (not opened via `file://`).

## What “pretty URL” means here

- `/` → `index.html`
- `/projects/` → `projects/index.html`
- `/about/` → `about/index.html`
- `/tools/` → `tools/index.html`
- `/contact/` → `contact/index.html`

Legacy endpoints like `/projects.html` are kept working via redirect stubs and (optionally) server redirects.

## Deploy options

### GitHub Pages
- Push this repo and enable GitHub Pages from the repo settings.
- Use the root as the Pages source.
- Visit:
  - `/projects/` (works)
  - `/projects` (usually redirects to `/projects/`, depends on Pages/CDN)

### Netlify
- Deploy as a static site (no build command needed).
- `_redirects` is included to normalize `/projects` → `/projects/` and `.html` → folder routes.

### Vercel
- Deploy as “Other” / static.
- `vercel.json` is included to normalize `/projects` → `/projects/` and `.html` → folder routes.

### Firebase Hosting
- `firebase.json` is included with redirects.
- Deploy with `firebase deploy`.

### Apache (shared hosting)
- Upload everything, including `.htaccess`.
- `.htaccess` enables:
  - `/projects` → `/projects/`
  - `/projects.html` → `/projects/`

### IIS (Windows Server)
- Upload everything, including `web.config`.
- `web.config` enables:
  - `/projects` → `/projects/`
  - `/projects.html` → `/projects/`

### Nginx (example)
Configure `index.html` as the directory index and add redirects if you want strict trailing slashes.

## Local testing (important)
If you double-click `index.html` in a browser, `/projects/` style links won’t work reliably.

Run a local server instead:
- Python: `python -m http.server 8000`
- Node: `npx serve .`

Then open `http://localhost:8000/`.

