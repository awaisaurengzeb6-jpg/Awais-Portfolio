# Awais Aurengzeb — Portfolio

A single-page portfolio site. Plain HTML/CSS/JS, no build step, no dependencies.

## Structure

```
portfolio-site/
├── index.html
├── css/style.css
├── js/main.js
└── README.md
```

## Run locally

Any static file server works, e.g.:

```
python -m http.server 4173
```

Then open `http://localhost:4173`.

## Deploy to GitHub Pages

1. Create a new GitHub repo (e.g. `awaisaurengzeb6-jpg.github.io` for a root user site,
   or any name like `portfolio` for a project site).
2. Push the contents of this folder to the repo's default branch:
   ```
   git init
   git add .
   git commit -m "Initial portfolio"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<repo-name>.git
   git push -u origin main
   ```
3. In the repo on GitHub: **Settings → Pages → Source → Deploy from a branch**,
   select `main` and `/ (root)`, then save.
4. Your site will be live at:
   - `https://<your-username>.github.io/` (if the repo is named `<your-username>.github.io`), or
   - `https://<your-username>.github.io/<repo-name>/` (for any other repo name).

All asset paths in `index.html` are relative, so the site works from either a root
domain or a project subpath without changes.

## Editing content

- **Copy & links**: edit directly in `index.html` (About text, project descriptions,
  email/GitHub/LinkedIn links).
- **Colors & type**: CSS custom properties at the top of `css/style.css` (`:root`).
- **Hero animation**: `js/main.js`, the signal-canvas section — node count, link
  distance, and ping frequency are all tunable constants.
