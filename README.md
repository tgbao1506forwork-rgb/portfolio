# Portfolio — Thai Gia Bao

Personal portfolio website built with **R + Quarto**.
Data-driven Marketing & Growth Strategy · Business Administration, Ho Chi Minh City University of Law.

## Structure

| Path | Purpose |
|---|---|
| `_quarto.yml` | Site config: navbar, footer, theme, includes |
| `theme.scss` | Bootstrap/Sass variables (brand palette, fonts) |
| `assets/css/extra.css` | All custom layout, component and animation CSS |
| `assets/head.html` | Google Fonts + meta tags |
| `assets/after-body.html` | Scroll reveal, counters, lightbox, filters, progress bar |
| `assets/img/` | All images, copied and resized from `~/Desktop/Ảnh` |
| `assets/docs/` | PDFs (certificates, papers, proposal) |
| `index.qmd` | About Me |
| `education.qmd` | Education & Research |
| `projects.qmd` | Projects & Competitions (grid + filter) |
| `projects/*.qmd` | 8 project detail pages |
| `experience.qmd` | Activities & Experience |
| `contact.qmd` | Contact |

## Rebuild locally

```bash
quarto render      # build into _site/
quarto preview     # live preview with auto-reload
```

## Publish to GitHub Pages

```bash
git remote add origin https://github.com/<user>/<repo>.git
git branch -M main
git push -u origin main
quarto publish gh-pages
```
