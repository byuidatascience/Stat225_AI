# AGENTS.md — STAT 225 course website

## Mission
This repository supports an introductory statistics course using R, Positron, Quarto, and Codex. Every example should be easy for a beginner to read, run, modify, and explain.

## Non-negotiable R constraints
When generating or editing R code for this repository, Codex must:

1. Prefer base R for importing, cleaning, summaries, tests, and modeling.
2. Use only simple `dplyr` verbs when a data-frame transformation is clearer: `select()`, `filter()`, `mutate()`, `arrange()`, `group_by()`, and `summarise()`.
3. Use `ggplot2` only for visualizations, with straightforward `ggplot()` + `aes()` + geoms such as `geom_point()`, `geom_bar()`, `geom_histogram()`, `geom_boxplot()`, and `geom_col()`.
4. Keep pipelines short. One idea per code block; no clever metaprogramming.
5. Avoid advanced packages, package stacks, custom functions, anonymous functions, NSE tricks, joins, reshaping, purrr, tidyr, data.table, and modeling frameworks unless an instructor explicitly adds an exception here.
6. Explain every non-obvious argument and keep object names descriptive.
7. Never invent a dataset column. State the expected columns before using them.
8. Prefer reproducible examples with `set.seed()` when random data are used.

## Quarto and site structure
- Course source belongs in `site/` as `.qmd`, `.R`, or supporting assets.
- Rendered GitHub Pages output belongs in `docs/`.
- Keep rendered HTML self-contained or reference assets with relative paths.
- Do not place secrets, local absolute paths, or Positron-specific machine state in committed files.
- The public site must work when opened from a repository subpath, not only from `localhost`.

## Teaching and content standards
- Use plain language and define statistical vocabulary in context.
- Separate population, sample, variables, and inference space explicitly.
- Every data example should prompt students to ask: Who was studied? How were they selected? What is missing? What can we reasonably generalize?
- Distinguish observational studies from experiments and avoid causal language unless random assignment supports it.
- Mark code as beginner-friendly. If a more advanced approach is useful, describe it conceptually instead of generating it.

## Codex behavior in this repo
- Before adding code, inspect nearby examples and preserve their level.
- Ask for clarification when a requested solution would require packages or techniques outside the constraints above.
- Do not silently upgrade a beginner example into an advanced workflow.
- When editing, make the smallest coherent change and explain what students can learn from it.
