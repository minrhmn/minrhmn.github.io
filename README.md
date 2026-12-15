# Academic website

Built on [al-folio](https://github.com/alshedivat/al-folio). Every push to `main` rebuilds the site.

| To change | Edit |
| --- | --- |
| Bio, photo, interests | `_pages/about.md` |
| Publications | `_bibliography/papers.bib` |
| Current research | one file per project in `_projects/` |
| News | one file per item in `_news/` |
| Email, Scholar, GitHub, LinkedIn, CV links | `_data/socials.yml` |
| Site address and name | `_config.yml` |

## Adding a paper

Paste BibTeX into `_bibliography/papers.bib`, below the two `---` lines. Put PDFs in `assets/pdf/`.
Do not leave commented-out entries in that file: an `@` in a comment breaks the build.

```bibtex
@inproceedings{rahman2026example,
  title       = {Paper title},
  author      = {Rahman, Minhajur and Coauthor, First},
  booktitle   = {Conference name},
  year        = {2026},
  arxiv       = {2601.00000},
  pdf         = {rahman2026example.pdf},
  code        = {https://github.com/...},
  bibtex_show = {true},
  selected    = {true}
}
```

`selected = {true}` also shows the paper on the About page once `selected_papers` is `true` in `_pages/about.md`.

## Adding news

Create `_news/2026-12-15-example.md`, and set `announcements: enabled: true` in `_pages/about.md`:

```markdown
---
layout: post
date: 2026-12-15
inline: true
---

Paper accepted at ...
```
