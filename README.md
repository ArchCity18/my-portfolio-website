# Archilles — Portfolio Site

Static, framework-free site (HTML5 / CSS3 / vanilla JS). Deployable anywhere that serves static files — Vercel, Netlify, GitHub Pages, or a plain web server.

## Structure
```
index.html        Home
projects.html      Full project catalog
kora.html          Kora Industries showcase
about.html         Bio & background
contact.html       Contact form + info
css/styles.css     All styling (single stylesheet)
js/main.js         Nav, form validation, small interactions
```

## Before you deploy
- **Email**: `contact.html` uses a placeholder `hello@example.com` — swap in your real email.
- **Contact form**: runs client-side only right now (no backend). To actually receive messages, wire it to a service like Formspree or EmailJS, or your own API endpoint — the validation logic in `js/main.js` (`validateForm`) can stay as-is.
- **Social links**: GitHub/LinkedIn links in the footer point to placeholder URLs — update with your actual profiles.
- **Fonts**: loaded from Google Fonts (Space Grotesk, Inter, JetBrains Mono) via CDN — no local font files needed.

## Deploy on Vercel
1. Push this folder to a GitHub repo (or drag-and-drop into Vercel's dashboard).
2. Import the repo in Vercel — no build step needed, it's static.
3. Set the output directory to the project root.

## Local preview
Just open `index.html` in a browser, or run a simple local server:
```
python3 -m http.server 8000
```
