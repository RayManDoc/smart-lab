# Design rationale

**Audience.** Prospective students, collaborators, funders and reviewers who want to know quickly what SMART does, who is in it and what it has produced. The site is therefore short, flat (seven top-level pages) and leads with work rather than text.

**Tone.** A clean academic look: serif headings (Source Serif 4) for a scholarly feel, a highly legible sans-serif body (Source Sans 3), generous white space and no decorative imagery that competes with figures. The lab's own maps and charts are the visual content.

**Colour.** Taken from the multicolour SMART lettering in the lab logo, set in one place (`assets/smart.scss`):

| Role | Colour | Source in the logo |
|---|---|---|
| Primary: headings, navbar text, buttons, footer | `#8A0629` maroon | "S" and the tagline |
| Card rules, accents | `#02969A` teal, `#8E4481` purple, `#F5AD06` amber, `#F36247` coral | "M", "A", "R", "T" |
| Links | `#00767A` | a slightly darker teal, so link text passes WCAG AA on white |
| Panels | `#FBEFEF` blush | the pale pink map of Africa |

The navbar is white so the full-colour logo needs no redraw, and its bottom border is a five-colour band echoing the letters. Headings use Lexend, a rounded geometric sans close to the wordmark; body text is Source Sans 3. Bright colours are kept to accents so the red–blue scales in the research maps still stand out.

**Logo.** The home page shows the full logo beside the lab's name and mission. The navbar uses the Africa-and-petals emblem with the coloured SMART wordmark, cut from the same artwork, so it stays legible at 50 px. The white background of the supplied PNG was converted to transparency.

**Structure choices.**
- Research and News use Quarto listings, so adding a page or post updates the index pages and the home page automatically.
- Project pages follow a fixed pattern (overview, approach, key findings, figures in tabs, outputs, caveats) so future projects look consistent.
- Placeholders are styled as dashed amber boxes so nothing unfinished can be mistaken for real content. No bios, affiliations, emails or publications have been invented.
- No code runs at render time, so anyone can build the site with Quarto alone, and it can be hosted on any static host (GitHub Pages, Netlify, Quarto Pub, a university server).
