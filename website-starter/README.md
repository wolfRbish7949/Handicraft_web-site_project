# website-starter

A plain HTML, CSS and JavaScript starter. No build step, no dependencies.

## Files

- `index.html` — the page markup
- `style.css` — all the styling
- `script.js` — small bits of behaviour
- `README.md` — this file

## Run it locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000

## Put it on GitHub

```bash
git init
git add .
git commit -m "First commit"
git branch -M main
git remote add origin https://github.com/<your-username>/<repo-name>.git
git push -u origin main
```

Create the empty repo on GitHub first (no README, no .gitignore) so the push has somewhere to go.

## Deploy it free

- GitHub Pages: repo Settings -> Pages -> deploy from `main` / root.
- Netlify or Vercel: connect the repo, no build command, publish directory `.`
