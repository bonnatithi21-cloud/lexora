# Free public deployment

This ZIP is a static project, not an already published website. Publish only if you accept that this edition contains 80/4,000 entries. No hosting access was authorized in this session.

## GitHub Pages (recommended)
1. Make a free GitHub account at https://github.com/ and sign in.
2. Create a new public repository, for example `lexora`. Public is required for GitHub Pages on GitHub Free. Do not upload private backups.
3. Extract the ZIP. On the repository page choose **Add file → Upload files** (or **uploading an existing file** in an empty repository). Drag the *contents* of the extracted folder, including `data`, `js`, `icons`, not the outer folder. Ensure `index.html` is in the repository root. Commit the files to `main`.
4. Go to **Settings → Pages**. Under Build and deployment, choose **Deploy from a branch**, then branch `main`, folder `/ (root)`, then Save.
5. When deployment succeeds, open Settings → Pages and use the displayed **Visit site** URL. Typical pattern: `https://YOUR-USERNAME.github.io/lexora/` (example pattern only, not a deployed URL). Confirm that the dashboard loads. Share this actual URL or use Share app in the app.
6. Keep using the same URL/origin; when updating, replace source files with new versions, retaining stable vocabulary IDs. Bump the service-worker cache name and make sure its FILES list includes new assets. Back up data before updating. Do not upload backup JSON to GitHub.

Official documentation: https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site and https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site . Free hosting is subject to usage policies and limits; see https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits . Do not assume free-tier terms are permanent.

## Cloudflare alternative
Create a free Cloudflare account. In Workers & Pages, use Pages Direct Upload if offered, upload the extracted static project, and use the displayed project URL. No Workers backend is needed. Cloudflare now recommends Workers Static Assets for new static sites; use the GitHub route if Pages creation is unavailable. See https://developers.cloudflare.com/pages/get-started/direct-upload/ and https://developers.cloudflare.com/pages/platform/limits/ . Free plan quotas apply. Avoid enabling paid features or entering billing details unnecessarily.

## Install and offline
Open the live HTTPS URL. Wait for the initial page/assets to load, then reload once. In Chrome/Edge on desktop or Android, use the browser's Install app option when available. On iOS Safari, use Share → Add to Home Screen, subject to OS support. The app can also be used without installation. Turn internet off and reload to confirm the local cache; core data is designed for offline use. External pronunciation links require internet, and speech synthesis depends on installed voices. Installation and offline caching have not been browser-verified in this environment.
