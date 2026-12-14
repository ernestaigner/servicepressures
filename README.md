# Service pressures: work hours and GHG emissions in the service sector

Analysis of work hours and GHG emissions (direct, embodied, enabled, work-life) in the service sector and its
subsectors (EXIOBASE 3.10.2). Sister analysis of `workpressures` (https://github.com/ernestaigner/workpressures), which
also holds the Python script that produces the EXIOBASE results. Data, figures and knitted reports are not in this
repository; they live next to it in the project folder (layout: README of `workpressures`).

## Files

| File | What |
|---|---|
| `analysis/AnalysisServicePressures.Rmd` | the analysis (successor of `excess_services_Jun11.Rmd`, in `archive/`) |
| `analysis/Sector_overview.xlsx` | sector / subsector / phase-out classification, order and labels of the 11 service subsectors |

## Inputs and outputs (relative to the project folder `Work/`)

- `data/Results Exiobase 7.12.26/`: EXIOBASE 3.10.2 results of 07-12-26, shared with `workpressures`, one folder
  `results_<year>` per year; read are `emissions_analysis_<year>.xlsx`, `workhours_analysis_<year>.xlsx` and
  `Link-supplier-buyer_first_order_<year>.xlsx` (1995-2022).
- `data/exiobase_3.10.2/wh_supplier_to_buyer/`: `WH_supplier_to_buyer_2022.xlsx` from the earlier results of
  02-06-26 (not part of the 07-12-26 run).
- `data/services/`: cache of the processed tables (`*.fst`), rewritten when an input file or `Sector_overview.xlsx` is
  newer than the cache, or with `rebuild_cache <- TRUE`.
- `plots/services/manuscript/`, `plots/services/other/`: numbered figures (PNG) and tables (HTML/CSV).

## Knit

Run chunks with the working directory set to `Work/`, and knit there:

```bash
Rscript -e 'rmarkdown::render("servicepressures/analysis/AnalysisServicePressures.Rmd", knit_root_dir = getwd(), output_dir = "html")'
```

## Versions

A new version: edit the files, then (in `servicepressures/`) `git commit -am "<what changed>"`, `git tag <name>`,
`git push origin main --tags`.
