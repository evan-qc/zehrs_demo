# Zehr's Lead Pipeline: demo

A single-file demo (`index.html`) showing how every residential landscaping inquiry for Zehr's Flowers & Landscaping can be captured, routed to the right estimator, and moved to a signed job.

**Live:** https://zehrs.evanjennings.com

## Routes
- `#/board`: office pipeline board (default). Metrics, filters, kanban with drag and drop, stale flags, lead drawer.
- `#/request`: public "Request a Free Landscape Estimate" form (works on a phone).
- `#/commercial`: Phase 2 teaser for commercial and public bids (illustrative data).

## How it works
- No build step, no backend. Tailwind Play CDN plus vanilla JS.
- Data lives in `localStorage` under `zehrs_demo_v1`. 18 seeded leads with dates relative to *now*, so the stale flags always show.
- A form submitted in one tab appears live on the board in another tab (via the `storage` event) with a toast and a highlight.
- "Reset demo" in the header restores the seed data.

## Deploy (GitHub Pages)
1. Merge to `main`, then turn on Pages from `main` / root:
   `gh api -X POST repos/{owner}/{repo}/pages -f "source[branch]=main" -f "source[path]=/"`
2. DNS: CNAME record `zehrs` → `{github-username}.github.io`.
3. Once the certificate is issued, turn on "Enforce HTTPS".
4. Fallback if DNS isn't live: delete `CNAME` and push. The demo then runs at `https://{github-username}.github.io/{repo}/`.

Demo prepared by Quantify · sample data.
