# akmiles-code.github.io

Professional / research landing page for **Ashley K. Miles** — a hub linking to tools,
presentation reference sets, CV, consulting information, ORCID, Scholar, and LinkedIn.

Live at <https://akmiles-code.github.io/>

---

## What's here

| File | What it is |
|---|---|
| `index.html` | Home. Bio, tools, links to everything else. |
| `references.html` | One panel per talk/poster, each linking to that event's reference set. |
| `consulting.html` | Independent consulting — services, engagement formats, fit. |
| `cv.html` | Full CV. Prints cleanly to PDF from the browser. |
| `explorer.html` | Graspetide Crosslink Explorer (self-contained tool). |
| `umap3d.html` | 3D graspetide precursor UMAP, ProtT5 embeddings (self-contained Plotly). |
| `404.html` | Shown for dead links — e.g. a QR code from an old poster. |
| `assets/style.css` | **The single stylesheet for every page.** Change a color here, it changes everywhere. |
| `assets/headshot.jpg` | Hero portrait (900×1200). |
| `assets/avatar.jpg` | Square crop, used for the link-preview card and touch icon. |
| `assets/og.png` | 1200×630 link-preview image (LinkedIn, Slack, iMessage, email). |
| `assets/favicon.svg` | Browser tab icon. |

There is **no build step**. Edit an HTML file, commit, push — GitHub Pages serves it
within a minute. You can also just double-click any `.html` file to preview locally.

---

## Common edits

### Add a new presentation reference set

Open `references.html`. Near the bottom there's a commented `TO ADD A NEW EVENT` template —
copy that block, fill it in, and paste it at the top of the most recent year heading.
Newest first, always.

### Update the CV

`cv.html` is the source of truth. Each entry follows the same shape:

```html
<div class="entry">
  <div class="eh"><div class="et">Title</div><div class="ed">Month Year – Month Year</div></div>
  <div class="eo">Institution · detail</div>
  <ul><li>Bullet</li></ul>
</div>
```

There is a commented-out **Funding & Awards** section near the top — fill in the F31 and
MDRF details and uncomment it.

### Change the look

Everything visual lives in `assets/style.css`, in the `:root` block at the top.
The dark-mode palette is right below it — if you change a brand color, change it in both.

### Add a custom domain

1. Buy a domain (e.g. `ashleykmiles.com`).
2. Create a file called `CNAME` in this repo containing only the bare domain, no protocol:
   `ashleykmiles.com`
3. At your registrar, add four `A` records pointing at `185.199.108.153`,
   `185.199.109.153`, `185.199.110.153`, `185.199.111.153`, and a `CNAME` record for
   `www` pointing at `akmiles-code.github.io`.
4. In repo Settings → Pages, set the custom domain and tick **Enforce HTTPS**.
5. Update the `og:url`, `og:image`, and `canonical` URLs in each page's `<head>` to the
   new domain, and update the `README` link above.

---

## Conventions

- **Newest first** in every list (references, publications, presentations).
- **One stylesheet.** Resist adding a `<style>` block to a page; put it in `style.css`.
- **Every image gets a real `alt`.** Decorative SVG icons get `aria-hidden="true"` instead.
- **Every page carries the same `<nav>`** — if you add a page, add it to the nav on all pages.
- Absolute URLs (`og:`, `canonical`) point at the live domain; in-page links stay relative
  so local preview works.

## License

Site content © Ashley K. Miles. Code released under the terms in `LICENSE`.
