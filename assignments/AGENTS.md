# AGENTS.md — STAT 225 assignments

## Purpose

This repository supports an introductory statistics course using R, Positron, Quarto, and Codex. Every example should be easy for a beginner to read, run, modify, and explain.

## Teaching and content standards
- Use plain language and define statistical vocabulary in context.
- Separate population, sample, variables, and inference space explicitly.
- Every data example should prompt students to ask: Who was studied? How were they selected? What is missing? What can we reasonably generalize?
- Distinguish observational studies from experiments and avoid causal language unless random assignment supports it.
- Mark code as beginner-friendly. If a more advanced approach is useful, describe it conceptually instead of generating it.
- Every data example should prompt students to ask what are the data types for the variables of interest (categorical or quantitative) and what are the appropriate visualizations and inferences for different data types.  


## Non-negotiable R constraints

- Prefer simple base R for importing data, cleaning data, summaries, tests, and modeling.
- Use only straightforward `dplyr` verbs when they make a data-frame transformation clearer: `select()`, `filter()`, `mutate()`, `arrange()`, `group_by()`, and `summarise()`.
- Use `ggplot2` only for visualizations, with simple `ggplot()` and `aes()` calls and familiar geoms such as `geom_point()`, `geom_bar()`, `geom_histogram()`, `geom_boxplot()`, and `geom_col()`.
- Keep each code block short and focused on one idea.
- Use descriptive object names and explain non-obvious arguments in plain language.
- Never invent a dataset column. State the expected columns before using them.
- Prefer reproducible examples with `set.seed()` when random data are used.
- Avoid advanced packages, custom functions, anonymous functions, joins, reshaping, `purrr`, `tidyr`, `data.table`, metaprogramming, and modeling frameworks unless the instructor explicitly adds an exception.

## Quarto requirements

- Keep the YAML front matter at the top of each assignment file.
- Use `echo: true` so students can see the code that produced each result.
- Use `error: true` while assignments are being developed so errors are visible and teachable.
- Use plain language and define statistical vocabulary in context.
- Course source belongs in `site/` as `.qmd`, `.R`, or supporting assets.
- Keep rendered HTML self-contained or reference assets with relative paths.
- Do not place secrets, local absolute paths, or Positron-specific machine state in committed files.
- The public site must work when opened from a repository subpath, not only from `localhost`.

## Codex behavior

- When helping with an assignment, Codex should preserve the beginner level. It should explain code before suggesting changes, avoid silently adding packages or advanced techniques, and ask for clarification when a requested solution would go beyond these guidelines.
- Before adding code, inspect nearby examples and preserve their level.
- Ask for clarification when a requested solution would require packages or techniques outside the constraints above.
- Do not silently upgrade a beginner example into an advanced workflow.
- When editing, make the smallest coherent change and explain what students can learn from it.

