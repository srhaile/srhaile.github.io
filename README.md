# srhaile.github.io

Personal academic landing page for **Sarah R. Haile, PD PhD**, built with [Quarto](https://quarto.org) and automatically published to [https://srhaile.github.io](https://srhaile.github.io) via GitHub Actions.

## Structure

- `_quarto.yml` — Site navigation, theme (`cosmo`), and configuration
- `index.qmd` — Home / About page (`trestles` template)
- `research.qmd` — Research focus, Habilitation (2025), and PhD dissertation
- `publications.qmd` — Recent publications and links to ORCID, Google Scholar, and PubMed
- `projects.qmd` — Links to GitHub Pages sites and repositories (`epi_teaching`, `epi_interactive`, `mscpredmodel`, `honigwort`, `CanastaScorekeeper`)
- `contact.qmd` — Institutional address and online profiles
- `styles.css` — Light custom styling
- `.github/workflows/publish.yml` — Builds and deploys the site on every push to `main`

## Profile Photo & CV

During GitHub Actions builds, if `images/profile.jpg` or `files/Haile_Sarah_CV_short.pdf` are not committed in this repository, the workflow automatically fetches them from `sarah.haile.name` so they are served over HTTPS from `srhaile.github.io`. To override either file, simply commit your updated file at `images/profile.jpg` or `files/Haile_Sarah_CV_short.pdf`.

## Local Preview

If you have [Quarto](https://quarto.org/docs/get-started/) installed locally:

```bash
quarto preview
```
