# Genesis Automation website

A static, scroll-driven site. No build step: `index.html` plus the `assets/` folder is the whole thing.

## Publish on GitHub Pages

1. Create a new repository on GitHub, for example `genesis-website`.
2. Upload everything in this folder (`index.html`, `assets/`, `.nojekyll`, `README.md`) to the repository root.
3. Open **Settings → Pages**, set **Source** to *Deploy from a branch*, choose branch `main` and folder `/ (root)`, then save.
4. After a minute the site is live at `https://<your-username>.github.io/genesis-website/`.

## Edit

* Copy and layout live in `index.html`. Photos and videos are in `assets/`.
* The enquiry form has no server. It opens a ready-made WhatsApp or email message. To receive enquiries automatically, connect a form service (such as Formspree) in the `#sendwa` / `#sendml` handlers.
* Phone: +91 70080 49055 · Email: genesis.hia68@gmail.com
