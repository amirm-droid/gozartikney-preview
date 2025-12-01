# Gozartikney — Static Preview (for GitHub Pages)

This repository is a **static, client-side preview** of the Gozartikney ticketing platform.
It is for demonstration and UI/UX testing and includes:
- Event listing
- Interactive seat map and client-side locking/selection
- Cart and mock checkout (stored in localStorage)
- Music and articles pages

## How to publish to GitHub Pages (quick)
1. Create a new repository on GitHub (public), e.g. `gozartikney-preview`.
2. Upload the files from this ZIP (root should contain `index.html` and `assets/`).
3. In repository: Settings → Pages → Source: `main` branch `/ (root)`.
4. Save — after a minute your site will be available at:
   `https://<your-username>.github.io/gozartikney-preview/`

## Notes
- This is a static demo. To make a production site (handle real payments, concurrency, persistence) you'll need a backend (I can provide).
- For a production-grade scalable site capable of handling thousands of concurrent users, deploy the full backend + Redis + Postgres on VPS or cloud with load balancer.

