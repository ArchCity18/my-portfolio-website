# Archilles — Portfolio Site

Static, framework-free site (HTML5 / CSS3 / vanilla JS). Deployable anywhere that serves static files — Vercel, Netlify, GitHub Pages, or a plain web server.

## Structure
```
index.html        Home
projects.html      Full project catalog
kora.html          Kora Industries showcase
about.html         Bio & background
contact.html       Contact form + info
styles.css        All styling (single stylesheet)
main.js           Nav, form validation, small interactions
```

## Contact
The contact form validates client-side; reach me through GitHub: https://github.com/ArchCity18

## Deploy on Vercel
1. Push this folder to a GitHub repo (or drag-and-drop into Vercel's dashboard).
2. Import the repo in Vercel — no build step needed, it's static.
3. Set the output directory to the project root.

## Local preview
Just open `index.html` in a browser, or run a simple local server:
```
python3 -m http.server 8000
```
