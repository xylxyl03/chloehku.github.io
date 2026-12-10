# Chloe Chan — Personal Website

A single-page personal site built from Chloe Chan's CV. Plain HTML, CSS and a few lines of JavaScript — no build step, no dependencies.

## Files

| File | What it is |
|---|---|
| `index.html` | All the page content and structure |
| `styles.css` | All the styling, including mobile and print layouts |
| `.nojekyll` | Tells GitHub Pages to serve the files as-is, skipping Jekyll processing |
| `README.md` | This file |

## Running locally

Double-click `index.html` — it opens straight in a browser. Nothing needs installing.

## Deploying with GitHub Pages

1. Create a new **public** repository on GitHub. Name it `chloe-chan-site`, or `<your-username>.github.io` if you want the site at your root domain.
2. On the empty repository page, click **uploading an existing file**.
3. Drag in `index.html`, `styles.css`, `.nojekyll` and `README.md`, then click **Commit changes**.

   Drag the files themselves, not the folder. GitHub's uploader ignores folders dropped from the desktop, and it may skip `.nojekyll` because it starts with a dot — if it does not appear in the file list, that is fine, the site still works.

4. Go to **Settings → Pages**. Under *Build and deployment*, set **Source** to *Deploy from a branch*, **Branch** to `main`, and folder to `/ (root)`. Save.
5. Wait one to two minutes, then reload the Pages settings. The URL appears at the top: `https://<your-username>.github.io/chloe-chan-site/`.

## Custom domain

In **Settings → Pages → Custom domain**, enter your domain and save. Then add a `CNAME` record at your DNS provider pointing to `<your-username>.github.io`. GitHub will offer to enforce HTTPS once DNS resolves.

## Editing content

Everything is in `index.html`, in plain text between tags. Search for a phrase and replace it. The sections are marked by `id`: `profile`, `impact`, `experience`, `projects`, `education`, `leadership`, `skills`.

Colours live at the top of `styles.css` under `:root`. Change `--accent` to shift the whole palette.

## Swapping in a photo

The round avatar currently shows the initials "CC". To use a real photo, drop a square image into the folder as `assets/portrait.jpg`, then in `index.html` replace the `<div class="portrait">` block with:

```html
<img class="portrait" src="assets/portrait.jpg" alt="Chloe Chan">
```

`styles.css` already handles the size and the circular crop.

---

Content from Chloe Chan's CV. Contact: chloe.chan.marketing@hku.com
