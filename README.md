# Greta Damo – personal website

One file, `index.html`, with no build step. Open it in a browser to see it.

## Files to add in this folder
- `photo.jpg` – your portrait (square works best).
- `cv.pdf` – your CV.

## What to edit in index.html
- Links: search for `YOUR_EMAIL` and for `href="#"` (Google Scholar, DBLP, GitHub) and paste your URLs.
- Text: About, News, Teaching and Service are plain text between tags. Edit them directly.
- Publications: each paper is one `<div class="pub">…</div>` block. Copy one block to add a paper.
- Colours: change the variables at the top of the `<style>` block (`--accent`, `--warm`, `--bg`…).

## Publish free on GitHub Pages
1. Create a GitHub repository named `<your-username>.github.io`.
2. Upload `index.html`, `photo.jpg` and `cv.pdf` (Add file › Upload files › Commit).
3. Settings › Pages › Source: "Deploy from a branch", branch `main`, folder `/ (root)`.
4. After a minute the site is live at `https://<your-username>.github.io`.
To change it later, edit `index.html` on GitHub (pencil icon) and commit: the site updates by itself.
