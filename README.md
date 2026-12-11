# Video editor landing page

Single-page website for a freelance video editor: portfolio, before/after comparison, an interactive editing timeline demo, work process, pricing, reviews, FAQ and a Telegram contact button.

**Live:** https://mipecx.github.io/editor-s_website/

Vanilla JavaScript · Vite · GitHub Pages

## How it is built

- **Data-driven content.** All texts, prices and portfolio items live in `data.js`. `app.js` renders every section from that data, so you can edit the content without touching the markup.
- **Mobile layout.** Separate layout for phones, including phones in landscape mode.
- **Design versions.** The `main`, `v2`, `v3` and `v4` branches hold alternative designs. One GitHub Actions workflow builds all of them into a single Pages artifact: `main` is served at the root, the others at `/v2/`, `/v3/` and `/v4/`, so the client can compare them side by side.

## Run locally

```bash
npm install
npm run dev
```

`npm run build` writes the production build to `dist/`.
