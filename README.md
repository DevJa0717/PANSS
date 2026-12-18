# PANSS Scoring Tool

A browser-based scoring tool for the 30-item Positive and Negative Syndrome Scale. It is a single static page: no server, no database, no network calls. Everything typed in stays in the browser tab and is gone on refresh or close. The report is saved with **Download PDF** (the browser's Save as PDF).

## Hosting

The site deploys to GitHub Pages through `.github/workflows/pages.yml` on every push to `main`.

One-time setup: **Settings → Pages → Build and deployment → Source: GitHub Actions**. GitHub Pages for a private repository needs a paid GitHub plan (Pro, Team or Enterprise); otherwise make the repository public. The page's content is public either way once Pages is on.

For a custom domain, add it under **Settings → Pages → Custom domain** and point a CNAME record at `<user>.github.io`.

## Privacy safeguards

- A Content-Security-Policy meta tag blocks the page from loading or sending anything to another origin.
- `noindex` keeps search engines from listing the page.
- The service worker (`sw.js`) caches only the app's own files so it opens offline and can be installed to a phone or desktop home screen. It never sees form entries.

## Run locally

Open `index.html` in a browser, or run `python3 -m http.server` in this folder and go to http://localhost:8000.

## Archive

Earlier versions of the page are kept in `archive/` (not deployed to the site). `archive/index-2026-12-16.html` is the version that was live before the SharePoint print fix.
