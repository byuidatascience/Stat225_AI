# STAT 225 · Introductory Statistics with R

This repository contains the course website for an introductory statistics course built around R, Positron, Quarto, and Codex.

## Website workflow
- Open [`Stat225_AI.Rproj`](Stat225_AI.Rproj) in Positron to work from the course project root.
- Edit course source in [`site/`](site/).
- Render the published HTML into [`docs/`](docs/).
- Configure GitHub Pages to deploy from the `main` branch and the `/docs` folder.

### Render the Quarto site

The Quarto project file is [`site/_quarto.yml`](site/_quarto.yml), not the repository root. From the repository root, run:

```powershell
quarto render site
```

Or change the working directory to `site/` in Positron and run:

```powershell
quarto render
```

The Quarto-rendered HTML is written directly to the root of `docs/`, which is the GitHub Pages deployment folder. The visual design is defined in [`docs/styles.css`](docs/styles.css), while the page structure and course content are maintained in the `.qmd` files under [`site/`](site/).

Do not edit the generated HTML files in `docs/` directly. Edit the corresponding `.qmd` file, then render the site so Quarto rebuilds the published page.

## Course arc
1. **Unit 1 — Statistical design:** population, sample, sampling schemes, bias, observational studies, experiments, and variable types.
2. **Unit 2 — Data to evidence:** importing data in R/Positron, descriptive statistics, visualizations, and a repeated focus on the design behind each dataset.

See [`AGENTS.md`](AGENTS.md) for the constraints that keep Codex-generated R examples beginner-friendly.
