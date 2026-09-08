# akmiles-code.github.io

Professional / research landing page for **Ashley K. Miles** — a hub linking to tools,
presentation reference sets, CV, consulting information, ORCID, Scholar, and LinkedIn.

Live at <https://ashleykmiles.com>  
(the old `akmiles-code.github.io` address redirects here automatically, so QR codes printed before the move still work)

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

### The custom domain

The site is served from **ashleykmiles.com**. Two things make that work and both live in
this repo or in DNS — don't delete either:

- `CNAME` in the repo root contains the bare domain `ashleykmiles.com`. GitHub reads this
  file on every deploy. If it disappears, the custom domain switches off.
- DNS at the registrar: four `A` records for the apex pointing at `185.199.108.153`,
  `185.199.109.153`, `185.199.110.153`, `185.199.111.153`, and a `CNAME` for `www`
  pointing at `akmiles-code.github.io`.

In repo Settings → Pages, the custom domain field should read `ashleykmiles.com` with
**Enforce HTTPS** ticked. HTTPS may take up to 24 hours to become available after the DNS
records first resolve — that's GitHub provisioning a certificate, not an error.

All absolute URLs in the page `<head>` blocks (`canonical`, `og:url`, `og:image`) point at
`https://ashleykmiles.com`. If the domain ever changes, those need updating too, along with
the domain baked into `assets/og.png`.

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
