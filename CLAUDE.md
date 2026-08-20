# CLAUDE.md — app-competition-analytics

*Competition Analytics.* Shiny app estimating a two-firm demand system from survey
evidence and solving for the price equilibrium. Companion to *Is This Worth Doing?*
(`../book-is-this-worth-doing`) and sibling to `../app-profit-analytics`, which handles
the single-firm case. Deployed at rconnect.byu.edu/CompetitionAnalytics.

**This directory is authoritative** as of 20 Aug 2026. The copy at
`~/Documents/teaching/ent-analytics-book/shiny_app/CompetitionAnalytics/` is a stale
backup carrying a `SUPERSEDED.md`; this repo holds that directory's full history,
extracted with `git subtree split`.

## Running it locally

```
Rscript -e 'shiny::runApp(".", port = 7799, launch.browser = FALSE)'
```

Dependencies, read from the `library()` calls rather than guessed —
**bslib · dplyr · DT · ggplot2 · minpack.lm · purrr · readr · shiny · shinyjs ·
shinyWidgets · stringr · tidyr**, plus `scales`, `stats` and `tibble` used namespaced.

`minpack.lm` is the one to miss: it supplies Levenberg–Marquardt for the sigmoid fits and
is not part of any common bundle. A missing package makes the app bind its port and then
return HTTP 500 on the first request, with the cause only in the console log — so a 500
here usually means a missing dependency rather than broken app code.

## Architecture

Modular, unlike its sibling. `global.R` sources `utils/` then `modules/`; `server.R` wires
them. Analysis lives in `utils/`, not in the modules:

| file | holds |
|---|---|
| `helpers_transform.R` | survey responses → a demand table on a common price grid |
| `helpers_fit.R` | linear / exponential / sigmoid fits, `pseudo_r2` |
| `helpers_equilibrium.R` | best responses and the equilibrium solve |
| `helpers_profit.R` | profit surfaces |

**The transformation is the part worth understanding**, and it is the piece the book's
method layer was rewritten to match on 20 Aug 2026. Both paths move every respondent onto
a *common price grid before anything is fitted*:

- **yes/no** — a net-surplus choice rule, ties split evenly. Two WTP columns are enough;
  no quantity scenarios are needed.
- **how-many** — bilinear interpolation inside each respondent's own four-corner box,
  with two behaviours a fitted line gets wrong: above a respondent's own maximum they buy
  nothing rather than a negative quantity, and the rival's price stops mattering above
  *the rival's* maximum, because someone who would not buy the rival at any price is
  already fully yours.

That ordering is what removes the confound. Regressing each respondent's own price-quantity
points directly conflates price with who was answering — high-WTP respondents are asked
about high prices *and* buy more — and attenuates both slopes toward zero. Measured on
`../book-is-this-worth-doing/data/fresh-prep_fast-food.csv`: **R² 0.916 via the grid
against 0.116 on raw points**, and the two disagree about whether the venture makes money.

## What this app gets right that ProfitAnalytics did not

Worth knowing because the fix travelled the other way on 20 Aug. `helpers_fit.R` computes
`pseudo_r2(df_pos$Q, yhat)` with `yhat` back-transformed through `exp()`, so all three
models are scored on the quantity scale. ProfitAnalytics used `summary(model)$r.squared`
on a fit to `log(quantity)` and flattered its exponential by about 0.31 — ported from here.

## Fixed 20 Aug 2026

- **Adoption double-count.** `sf = (market * adoption / 100) / n` appeared four times —
  once per firm in `output$scale_summary` and again in the exported `scale_A`/`scale_B`.
  The demand curve already estimates what share buys at each price, so an exogenous
  adoption rate applied it twice. Now `market / n`; both sliders removed rather than left
  inert. Same bug as ProfitAnalytics issue 1.
- **WTP auto-detect.** Patterns were anchored `^wtp_a$` while real files carry `wtpA`,
  giving "Auto-detected 8 of 10". Now `^wtp_?a$` and equivalents, in both branches.

## Known issues (none currently open)

Nothing recorded. When something is found, note it here with the file and line, what it
does to a result, and whether a shipped dataset exercises it — the last of those decided
priority twice on 20 Aug.

## Conventions

Per global CLAUDE.md: preserve the author's voice; propose dependencies rather than
installing them. Analysis belongs in `utils/` as pure functions with no Shiny in them, so
it can be tested and read without launching the app. **Rules that exist in two places are
the recurring defect in this codebase and its sibling** — where a filter or formula must
be duplicated, say so in a comment at both sites.
