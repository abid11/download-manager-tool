# Download Manager Tool

Live: https://download-manager-tool.vercel.app/

An honest browser download manager. Paste one or more direct file URLs and download them in a queue with a progress bar, live speed (MB/s), ETA, and pause/resume/cancel.

## How it works

- Downloads run directly between your browser and the file server. Nothing is proxied or stored.
- The tool checks the file size (HEAD) and probes HTTP Range support with a one-byte request.
- Multi-connection chunked downloads are used **only** when the server supports Range requests **and** CORS and exposes the file size. Otherwise a single connection is used, with an automatic single-connection fallback if chunks are refused.
- Pause/resume continues from the byte reached only where Range is supported; otherwise resuming restarts the file, and the UI says so.

## Honest limits

- It cannot exceed your internet speed or the server's speed.
- It cannot download YouTube/streaming media, protected, login-only or paywalled content, and does not bypass DRM.
- CORS may block some sites; the UI explains this and offers the direct link as a fallback.
- Only download files you have the right to download.
- Files are assembled in browser memory before saving, so very large files may fail on low-memory devices.

## Site

Static site (no build step): `index.html` with clean paths via `vercel.json`, `/blog` with 10 articles, `/privacy`, `/about`, `/contact`, cookie notice, `sitemap.xml`, `robots.txt`, canonical URLs, PWA manifest and AdSense preparation placeholders (`ads.txt` and meta tag — replace the placeholder publisher ID after approval).

Contact: m.huzaifa1abid@gmail.com
