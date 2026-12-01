# Kalimero Catering

One-page website for Kalimero Catering (Hebrew, right-to-left).

- `index.html` – the whole site (HTML, CSS and JS in one file)
- `img/` – photos
- `video/` – background and chapter videos

Open `index.html` in a browser to view it locally, or publish the folder with GitHub Pages or Netlify.

## Local preview

From this folder, run:

```bash
python3 -m http.server 4173
```

Then open `http://localhost:4173`.

The site uses no build step or JavaScript dependencies. Images below the fold and non-active video chapters are loaded lazily to keep the first visit lightweight.

Design and development: Sundos Gutty – https://sundos-gutty-portfolio.netlify.app/
