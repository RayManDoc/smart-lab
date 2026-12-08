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
| `index.qmd` | Home |
| `about.qmd` | Our story and mission |
| `team.qmd` | Founders: photo, affiliation, research interests |
| `research/ncd-mortality-sa.qmd` | The NCD project: overview, preliminary work, funding |
| `contact.qmd` | Contact |
| `assets/smart.scss` | Theme colours and styles |
| `assets/img/` | Logo, favicon, team photos, research figures |
| `DESIGN.md` | Design rationale |

The site is deliberately small while the group is new. Publications and News pages were removed for now; they are in the git history (commit `bb624d6`) if you want them back.

## Adding content

- **A new project:** copy `research/ncd-mortality-sa.qmd`, edit it, and link it from the navbar (or restore a Research listing page once there are several projects).
- **Team photos:** square images in `assets/img/team/`, referenced in `team.qmd`.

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
