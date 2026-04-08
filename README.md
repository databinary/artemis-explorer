# 🌕 Artemis Image Explorer

An AI-powered NASA mission image browser. Browse the full Artemis program archive and get instant AI analysis of any image — mission context, scene breakdown, historical significance, and a fun fact.

**Live demo:** _add your deployed URL here_

![Artemis Explorer Screenshot](screenshot.png)

---

## Features

- 🔭 **Live NASA archive** — pulls directly from the [NASA Image and Video Library API](https://images.nasa.gov/docs/images.nasa.gov_api_docs.pdf) (no API key required for browsing)
- ✦ **AI image analysis** — powered by Claude's vision model (claude-sonnet-4)
- 🔍 **Filter by mission type** — launches, lunar surface, crew, Orion capsule, SLS rocket
- 🔑 **Client-side only** — your Anthropic API key is stored in `sessionStorage` and never sent to any server other than Anthropic
- 📦 **Zero dependencies** — single HTML file, no build step required

---

## Getting started

### Option 1 — Open locally

Just open `index.html` in any browser. No build step, no server needed.

```bash
open index.html
```

### Option 2 — Deploy to Vercel

```bash
npm i -g vercel
vercel
```

### Option 3 — Deploy to Netlify

Drag and drop `index.html` onto [netlify.com/drop](https://app.netlify.com/drop).

### Option 4 — GitHub Pages

1. Push this repo to GitHub
2. Go to **Settings → Pages → Source → main branch**
3. Your app will be live at `https://yourusername.github.io/artemis-explorer`

---

## API key

You'll need a free [Anthropic API key](https://console.anthropic.com/settings/keys) to use the AI analysis feature. The key is:

- Entered once on first visit via the key gate screen
- Stored in `sessionStorage` (cleared when the browser tab closes)
- Sent directly from your browser to `api.anthropic.com` — never to any third-party server

Click **KEY ACTIVE** in the header at any time to clear your key and re-enter.

---

## Tech stack

| Layer | Technology |
|-------|-----------|
| Frontend | Vanilla HTML/CSS/JS |
| Images | NASA Image and Video Library API |
| AI Analysis | Anthropic Claude (claude-sonnet-4) |
| Fonts | Space Mono + DM Sans (Google Fonts) |
| Hosting | Static — Vercel / Netlify / GitHub Pages |

---

## NASA image API

Images are fetched from NASA's public API:

```
https://images-api.nasa.gov/search?q=artemis+moon&media_type=image
```

All images are **public domain** as works of the U.S. federal government.

---

## License

MIT — free to use, fork, and deploy.
