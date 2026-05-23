# Qin AIM Lab — Website

Source for the **Qin AIM Lab** website: the **AI** and **M**ulti-Omics Research
for Precision Medicine Lab at the School of AI, Wuhan University, led by
**Prof. Qian Qin (秦谦)**.

The lab develops AI-driven computational biology methods and multi-omics
platforms for regulatory genomics, clinical and cancer genomics, single-cell and
spatial multi-omics, and long-read sequencing — with current emphasis on Xenium
spatial-transcriptomics methodology and long-read RNA/DNA-seq analysis.

🔗 **Live site:** https://qinqian.github.io/qqinlab/

## Key contents

The site is a [Jekyll](https://jekyllrb.com/) site built on the
[al-folio](https://github.com/alshedivat/al-folio) theme. Its main sections and
where they come from:

| Section                 | URL                 | Source / data                               |
| ----------------------- | ------------------- | ------------------------------------------- |
| Home / lab overview     | `/`                 | `_pages/about.md`                           |
| PI biography & training | home page           | `_pages/about_pi.md`                        |
| People                  | `/people/`          | `_pages/profiles.md`, `_data/coauthors.yml` |
| Publications            | `/publications/`    | `_bibliography/papers.bib` (jekyll-scholar) |
| Projects                | `/projects/`        | `_pages/projects.md` (themes + software)    |
| Repositories            | `/repositories/`    | `_data/repositories.yml`                    |
| CV                      | `/cv/`              | `_data/cv.yml` via `_layouts/cv.liquid`     |
| News                    | `/news/`            | `_news/`                                    |
| Blog / Books            | `/blog/`, `/books/` | `_posts/`, `_books/`                        |

Notable lab and related software surfaced on the Repositories page includes
`minisv.py` (long-read somatic SV calling), `CTAT-LR-fusion`, `pyrovelocity`,
`lisa2`, and `chilin` (see `_data/repositories.yml`).

Site-wide configuration lives in `_config.yml`; social links in
`_data/socials.yml`. To minimize scraping, no email is shown on the home page or
in the footer — the only contact address is on the CV page (`_data/cv.yml`),
rendered with the `[at]`/`[dot]` convention so no plaintext address appears in
the page or its source.

## Local development

This is an al-folio site; the recommended workflow uses Docker. See
[`AGENTS.md`](AGENTS.md) and [`INSTALL.md`](INSTALL.md) for full details.

```bash
docker compose pull && docker compose up   # serves at http://localhost:8080
docker compose up --build                  # rebuild after dependency/Dockerfile changes
```

Before committing, format with Prettier:

```bash
npx prettier . --write
```

## Future improvements

- **Publications** — populate `_bibliography/papers.bib` with the full
  publication list and mark key papers `selected = {true}` for the home page.
- **People** — add current lab members with photos and bios to the People page.
- **Projects** — add illustrated project pages for the Xenium spatial
  transcriptomics and long-read RNA/DNA-seq methodology work.
- **CV** — attach a CV PDF (set `cv_pdf` in `_data/socials.yml`).
- **Branding** — add a lab logo and favicon; verify images render well in dark
  mode.
- **Deployment** — finalize GitHub Pages deploy and a custom domain (CNAME).
- **Quality** — keep the Prettier / lychee link-check CI green and audit
  accessibility (Axe) and SEO.

## Acknowledgements

Built with the [al-folio](https://github.com/alshedivat/al-folio) Jekyll theme
by Maruan Alshedivat and contributors. The theme's MIT license is retained in
[`LICENSE`](LICENSE).
