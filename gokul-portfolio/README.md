# Gokul K — Portfolio

A single-page portfolio site built to showcase RF/antenna design, PCB design, embedded systems, and full-stack projects.

## Structure

```
gokul-portfolio/
├── index.html      # Page markup
├── css/
│   └── style.css   # All styling
├── js/
│   └── script.js   # Copy-to-clipboard behavior for the contact section
└── README.md
```

## Running locally

No build step needed — it's plain HTML/CSS/JS.

1. Open `index.html` directly in a browser, **or**
2. Serve it locally (recommended, so relative paths behave the same as on a real host):
   ```bash
   npx serve .
   # or
   python3 -m http.server
   ```

## Deploying on GitHub Pages

1. Push this folder to a GitHub repository (root of the repo, or a `/docs` folder).
2. Go to **Settings → Pages** in the repo.
3. Under "Build and deployment", choose the branch (e.g. `main`) and folder (`/` or `/docs`).
4. Save — GitHub will publish it at `https://<username>.github.io/<repo-name>/`.

## Editing content

All page content lives in `index.html` — education, skills, projects, credentials, and contact details are plain HTML blocks, so no templating is involved. Colors, fonts, and spacing are controlled via CSS variables at the top of `css/style.css`.

## Contact section

Email and phone have a **Copy** button (uses the Clipboard API with a fallback) so the details work even without a mail/phone app configured on the visitor's device.
