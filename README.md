# Adapt Water, LLC

Static website for [adaptwater.net](https://adaptwater.net) — water consulting for the Pacific Northwest.

## Local Development

No build step required. Open `index.html` directly in a browser, or use any local server:

```bash
# Python
python3 -m http.server 8000

# Node (npx)
npx serve .
```

Then visit `http://localhost:8000`.

## Deployment (Netlify)

This site deploys automatically via Netlify connected to the GitHub repo (`@alexanderhjohnson`).

1. Push to `main` branch on GitHub
2. Netlify builds using `netlify.toml` (publish directory is root `.`)
3. Site is live at [adaptwater.net](https://adaptwater.net)

### Manual deploy

```bash
npx netlify-cli deploy --prod --dir .
```

## Structure

```
adapt-water/
├── index.html           # Single-page site
├── css/styles.css       # All styles
├── js/main.js           # Nav, mobile menu, scroll animations
├── assets/images/       # Image assets (placeholder-ready)
├── netlify.toml         # Netlify config
└── README.md
```
