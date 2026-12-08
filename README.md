# SMART website

Quarto website for **SMART, the Spatial & Multivariate Analysis Research Team**.

## Render

Live site: https://raymandoc.github.io/smart-lab/

Install [Quarto](https://quarto.org/docs/get-started/) (1.4 or later; built and tested with 1.6.43). No R or Python packages are needed because no page runs code.

```bash
quarto preview     # live preview in the browser while editing
quarto render      # builds the static site into _site/
```

## Structure

| File | Page |
|---|---|
| `_quarto.yml` | Site settings: navbar, footer, theme, fonts |
| `index.qmd` | Home: hero, what we do, featured project, latest news |
| `about.qmd` | Who we are, mission (draft), focus areas (proposed) |
| `team.qmd` | Founder cards with photo, role, affiliation and bio placeholders |
| `research/index.qmd` | Auto-listing of every project page in `research/` |
| `research/ncd-mortality-sa.qmd` | First showcase: NCD mortality ESDA, South Africa 1997–2024 |
| `publications.qmd` | Papers, software, talks (placeholders) |
| `news/index.qmd`, `news/posts/` | News listing; add a folder per post |
| `contact.qmd` | Contact details (placeholders) |
| `assets/smart.scss` | Theme colours and component styles |
| `assets/img/` | Logo, favicon, team photos, research figures |
| `DESIGN.md` | Design rationale |

Everything marked with a dashed amber box on the rendered site is a placeholder that still needs real content. Search for `placeholder` in the `.qmd` files to find them all.

## Adding content

- **A new project:** copy `research/ncd-mortality-sa.qmd`, change the front matter (`title`, `description`, `date`, `image`, `categories`) and text. It appears on the Research page automatically.
- **A news post:** create `news/posts/YYYY-MM-slug/index.qmd` with `title`, `date`, `description` and `categories`.
- **Team photos:** put square images in `assets/img/team/` and update the image paths in `team.qmd`.

## Logo

The logo files are in `assets/img/`:

- `smart-logo-full.png`: the full logo (transparent background), shown on the home page.
- `smart-logo.png`: the Africa and petals emblem, shown in the navbar beside the SMART wordmark.
- `favicon.png`: the petals, for the browser tab.

They were cut from the original artwork. If a vector (SVG) or higher-resolution version becomes available, overwrite these files with the same names.

## Publishing (GitHub Pages)

`.github/workflows/publish.yml` renders the site on every pull request, and renders and publishes it to GitHub Pages on every push to `main`. One-time setup: Settings > Pages > Source = **GitHub Actions**.

## Figures

Figures and the animation in `assets/img/research/` are copies of outputs from the lab's NCD mortality project. They show only aggregated, age-standardised rates by province (from Stats SA's published microdata), so the site needs no data to build and contains no unit records.
