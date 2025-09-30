# Daddy Daughter Trapping Supplies — GitHub Pages Starter

## Quick Start with GitHub Desktop (Windows)

1) **Install & sign in** to GitHub Desktop: https://desktop.github.com

2) **Create a new repository** (File → New repository...)
   - Name: `daddy-daughter-trapping-supplies` (or `YOURNAME.github.io` if you want a user site)
   - Local path: choose a folder
   - Initialize with: README (optional)

3) **Open the repo folder** (Repository → Show in Explorer) and copy this starter into it.
   - Keep this structure intact.

4) Back in **GitHub Desktop**, you’ll see the changed files.  
   - Write a summary like “Initial site” and click **Commit to main**.
   - Click **Publish repository** (make it public).

5) **Enable GitHub Pages** in your browser:
   - Go to the repo on github.com → *Settings* → *Pages*
   - Source: **Deploy from a branch** → Branch: **main** → Folder: **/** (root) → **Save**

6) Visit the URL GitHub shows on the Pages screen once the site is built.

### Add products
- Drop `product1.png` (up to `product10.png`) into `assets/img/products/` and commit.
- The Shop page shows a card **only** if the image file exists.

### Set external store
- Edit `_data/settings.yml` and set `external_store_url` to your real store link.
- Commit and push — buttons will activate automatically.

### Troubleshooting
- If products don’t appear: ensure the images are exactly named `productN.png` in `assets/img/products/`.
- If the site 404s: re-check Settings → Pages source (main / root).
- If Liquid errors show: confirm `_includes/product-card.html` exists and `_config.yml` includes `assets` under `include:`.
