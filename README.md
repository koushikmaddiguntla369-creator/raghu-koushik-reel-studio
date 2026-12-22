# Raghu Koushik Reel Studio — starter

## Included
- `index.html`: mobile-friendly Telugu-first video brief builder.
- `worker.js`: secure backend starter for a future video API connection.

## Important
This starter does **not** render AI video yet. GitHub Pages hosts static files; actual AI video rendering requires a video-generation provider API and a secure backend. The Worker intentionally returns a setup message until a provider adapter is configured.

## Publish the website with GitHub Pages
1. Open your repository.
2. Open `index.html` and replace its contents with this project's `index.html`, or upload the file.
3. Commit the change.
4. In repository Settings → Pages, choose Deploy from a branch, branch `main`, folder `/ (root)`, then Save.
5. Open the GitHub Pages URL.

## Backend setup (later)
1. Create a Cloudflare Worker and deploy `worker.js`.
2. Add the provider key using Worker Secrets (never commit it to GitHub).
3. Select a video API and implement its documented create-job, status-polling, and result-download flow.
4. Connect the frontend to the Worker endpoint.

## Free-first note
Check each provider's current free credits, pricing, output rights, and API access before connecting it. Free web-app credits do not always include API access.
