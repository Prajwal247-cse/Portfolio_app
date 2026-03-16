# Prajwal B — Portfolio

A personal portfolio website built with pure HTML, CSS, and JavaScript. No frameworks, no dependencies, no build step required.

## 🚀 Run Locally

Just open the file in your browser:

```bash
# Option 1 — Direct open
open index.html

# Option 2 — Using Python (recommended, fixes font loading)
python3 -m http.server 3000
# Then visit http://localhost:3000
```

## 📁 Project Structure

```
portfolio-app/
├── index.html       # Main portfolio file (everything is here)
└── README.md        # This file
```

## 🌐 Deploy to GitHub Pages

1. Push this repo to GitHub
2. Go to your repo → **Settings** → **Pages**
3. Under **Source**, select `main` branch and `/ (root)`
4. Click **Save**
5. Your portfolio will be live at `https://<your-username>.github.io/<repo-name>`

## 🛠 Push to GitHub

```bash
git init
git add .
git commit -m "Initial portfolio commit"
git branch -M main
git remote add origin https://github.com/Prajwal247-cse/<repo-name>.git
git push -u origin main
```

## ✏️ Customisation

All content is in `index.html`. Search for the section you want to edit:
- **Hero text** — search for `hero-name`
- **Skills** — search for `id="skills"`
- **Projects** — search for `id="projects"`
- **Contact links** — search for `id="contact"`
