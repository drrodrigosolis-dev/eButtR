# eButterfly v2 Pipeline Guide

This guide explains how to run, tune, and operationalize the eButterfly v2 pipeline so you can produce reliable analytics and compelling end-of-year outputs with an auditable data-cleaning trail.

## 1. What this pipeline does

The pipeline ingests a full eButterfly export, applies deterministic repair/enrichment rules, computes metrics, and writes artifacts for reporting and QA.

Core stages:
1. Ingest and schema validation.
2. Coordinate repair (decimal shift, sign flip, swap, scored candidate selection).
3. Geography derivation from coordinates and override of `Country` + `Province/State`.
4. Count-field coercion for non-numeric tokens (`x`, words, ranges, mixed text).
5. Metrics computation (DuckDB when available, in-memory fallback otherwise).
6. QA artifact generation.
7. Team/user report rendering (if Quarto CLI is available).

All major row-level changes are logged in `record_change_log` as semicolon-separated tags.

## 2. Project structure

Relevant files:
- `_targets.R`: DAG orchestration.
- `R/pipeline.R`: `run_pipeline()` entrypoint.
- `R/io.R`: file resolution, read, schema prep, clean CSV write.
- `R/coordinate_repair.R`: coordinate candidate generation/scoring/selection.
- `R/geo_reference.R` and `R/geography.R`: offline spatial lookup + overrides.
- `R/counts.R`: count token parsing/coercion.
- `R/metrics.R`: yearly/seasonal/user metrics.
- `R/qa.R`: QA summaries and tag-frequency outputs.
- `config/default.yml`: default runtime behavior.
- `reports/*.qmd`: report templates.
- `tests/testthat/*`: unit and regression tests.

## 3. Prerequisites

### 3.1 R and system dependencies

Recommended:
- R 4.2+.
- System libraries needed by `sf` (GDAL/GEOS/PROJ).
- Optional: Quarto CLI for report rendering.

### 3.2 R packages

Install required packages:

```r
install.packages(c(
  "targets", "yaml", "readr", "dplyr", "stringr", "tidyr", "purrr", "lubridate",
  "sf", "rnaturalearth", "rnaturalearthdata", "duckdb", "DBI", "dbplyr",
  "quarto", "ggplot2", "scales", "knitr", "plotly", "DT", "htmltools", "testthat"
))
```

Recommended setup helper:

```r
source("R/setup.R")
setup_pipeline_dependencies(
  include_reports = TRUE,
  include_acceleration = TRUE,
  include_pdf_toolchain = TRUE,  # installs TinyTeX for PDF rendering if needed
  include_hires_geo = TRUE
)
```

Optional high-resolution admin polygons:

```r
install.packages("remotes")
remotes::install_github("ropensci/rnaturalearthhires")
```

### 3.3 Quarto CLI (reports)

The R package `quarto` is not enough by itself for rendering reports. You also need the Quarto command-line tool available on PATH.

Check:

```r
quarto::quarto_path()
```

If empty, report targets are skipped with warnings.

macOS install example:

```bash
brew install --cask quarto
```

## 4. Configuration

Default config file: `config/default.yml`.

Main groups:
- `input`: export discovery, encoding candidates.
- `analysis`: default year, trend start, scopes, active-user threshold, DuckDB toggle.
- `outputs`: output directories, enabled report types, formats.
  - `render_quiet`: if `false`, Quarto prints full errors (recommended for debugging).
  - `fail_on_render_error`: if `true`, any report failure stops pipeline.
  - `render_timeout_sec`: per-report Quarto render timeout in seconds (default `180`).
  - `skip_pdf_if_no_latex`: if `true`, PDF is skipped when LaTeX/TinyTeX is unavailable.
    - Also skips PDF if a quick PDF smoke render fails.
- `coordinate`: candidate and confidence thresholds.
- `counts`: count fields and acceptable range.

Example override file pattern:

```yaml
analysis:
  default_year: 2025
  trend_start_year: 2011
  use_duckdb: true
outputs:
  enabled: ["team", "users"]
  formats: ["html"]
coordinate:
  min_score_gap: 20
```

## 5. Running the pipeline

### 5.1 Standard run

```r
source("R/pipeline.R")
run_pipeline(
  config_path = "config/default.yml",
  year = 2025,
  export_path = "all_records_2026_01_06_05_00_02.csv",
  outputs = c("team", "users")
)
```

### 5.2 Fast report smoke test (subset of users)

```r
run_pipeline(
  config_path = "config/default.yml",
  year = 2025,
  export_path = "all_records_2026_01_06_05_00_02.csv",
  outputs = c("team", "users"),
  user_report_limit = 5
)
```

This is the recommended test path for report template changes.

### 5.3 Run with outputs disabled (data-only pass)

Useful for heavy production cleaning/QA without rendering reports.

```r
run_pipeline(
  config_path = "config/default.yml",
  year = 2025,
  export_path = "all_records_2026_01_06_05_00_02.csv",
  outputs = character(0)
)
```

### 5.4 Rebuild targets after logic changes

`targets` may skip unchanged targets. If you changed core cleaning logic and need a guaranteed rebuild:

```r
targets::tar_invalidate(names = c(
  "repaired_data", "geo_data", "cleaned_data", "cleaned_data_path",
  "metrics", "qa_report", "team_report_files", "user_report_index"
))
run_pipeline(config_path = "config/default.yml", year = 2025)
```

## 6. Data contract and schema behavior

Expected schema is declared in `default_config()$schema$expected_columns`.

Behavior:
- Missing expected columns are added as `NA` with warning.
- `Latitude`, `Longitude`, and `Number of Photos` are pre-coerced to numeric/integer.
- `.row_id` is added to preserve row tracking.
- `record_change_log` is created if missing.

Note: source export field is `OccuranceID` (spelling from the upstream export). Keep this exact name unless you update schema logic accordingly.

## 7. Coordinate repair: how it works

### 7.1 Candidate generation

For suspicious rows (invalid coordinates or implausible hemisphere for US/Canada admin labels), candidates are generated from combinations of:
- Decimal shifts (lat/lon independently up to `max_decimal_shift`).
- Sign flips (`lat`, `lon`, both).
- Lat/lon swap.
- Swap + sign combinations.

### 7.2 Scoring signals

Each candidate is scored by:
- Operation cost penalty (fewer transformations preferred).
- On-land bonus.
- Match with raw state/country labels.
- North America plausibility heuristics for US/Canada labels.
- Distance to site centroid (strict/loose thresholds).

### 7.3 Confidence gating

A candidate is applied only when confidence conditions pass:
- `best_score` above threshold.
- `best_score - second_score` above score-gap threshold.
- Stricter rules when replacing already-valid raw coordinates.

If no high-confidence winner exists for invalid coordinates:
- `Latitude`/`Longitude` set to `NA`.
- `coord_unresolved_invalid` tag added.

### 7.4 Practical tuning guidance

If too many unresolved invalid rows:
- Decrease `coordinate.min_score_gap` (carefully).
- Decrease `coordinate.min_score_for_invalid` slightly.
- Increase centroid quality by improving clean site history for `Site ID`.

If too many incorrect auto-fixes:
- Increase `coordinate.min_score_gap`.
- Increase `coordinate.min_score_to_replace_valid`.

## 8. Geography override policy

After coordinate repair:
- Country/admin are derived from coordinates via `sf` spatial joins against Natural Earth.
- `Country` and `Province/State` are overridden when derived values are available.
- Raw values are preserved in:
  - `Country_raw`
  - `Province_State_raw`
- Derived helper columns are retained:
  - `country_derived`
  - `admin1_derived`

Important: this makes validated coordinates authoritative over raw admin fields.

## 9. Count coercion policy

Applied fields:
- `Number of individuals`
- `Adult Unknown`
- `Adult Male`
- `Adult Female`
- `Eggs`
- `Caterpillar`
- `Chrysalis`

Parsing rules:
- Integer string -> integer.
- `x`, `xx`, `XXX`, etc. -> `1` (`count_x_to_1`).
- `yes/y/true/present` -> `1`.
- `no/n/none/false/absent` -> `0`.
- `n+` -> `n`.
- `a-b` or `a/b` -> rounded mean.
- Spelled words (for example `fifty four`) -> integer.
- Mixed text with number -> first numeric token.
- Unresolved tokens -> `NA` + `count_unparsed_to_na`.

All output values in target fields are integers or `NA`.

## 10. `record_change_log` semantics

- One row-level log string, semicolon-separated tags.
- Duplicate tags are removed during finalization.
- `none` means no major change.
- Always stored as the last column.

Common tags:
- Coordinate: `coord_decimal_shift`, `coord_sign_flip_lon`, `coord_sign_flip_lat`, `coord_swap`, `coord_unresolved_invalid`.
- Geography: `geo_override_country`, `geo_override_admin1`.
- Counts: `count_x_to_1`, `count_word_to_int`, `count_range_to_mean`, `count_unparsed_to_na`, etc.

## 11. Metrics and trend scope

Computed metric layers include:
- Yearly summary.
- Year-over-year delta metrics.
- Seasonal summary.
- Monthly target-vs-baseline comparisons.
- Protocol mix.
- Observer retention/new-vs-returning.
- Year-country-admin breakdown.
- Hotspot site summaries and top observers/species.
- User-year summary, monthly activity, top species, top locations, and protocol mix.
- Data quality trend (`quality_by_year`) and change-tag frequencies.
- Historical summary for pre-trend-start years.

Default trend scope starts at 2011 (`analysis.trend_start_year`), while pre-2011 records remain available in historical outputs.

## 12. Outputs and artifacts

Primary artifacts:
- Cleaned dataset: `output/artifacts/clean_records_<timestamp>.csv`
- QA summary: `output/artifacts/qa_summary_<timestamp>.csv`
- QA tags: `output/artifacts/qa_change_tags_<timestamp>.csv`

Report artifacts (when Quarto CLI is available):
- Team report + dashboard: `output/team/*`
- Users: `output/users/*`
- User render status/error index: `output/users/index_<year>.csv`
- HTML support assets:
  - `output/team/team_report_files/`
  - `output/team/team_dashboard_files/`
  - `output/users/user_report_files/`
  - `output/team/report_theme.css`, `output/users/report_theme.css`

When Quarto CLI is unavailable:
- Pipeline completes.
- Report targets produce warnings and skip rendering.

When Quarto runs but some renders fail:
- Pipeline still completes by default (`outputs.fail_on_render_error: false`).
- `output/users/index_<year>.csv` stores per-user/per-format status and error text.

## 13. QA interpretation checklist

After each production run, review:
1. `rows_invalid_coordinates_after_repair` should trend down or stay low.
2. `coord_unresolved_invalid` count should be stable and explainable.
3. `geo_override_*` rates should be plausible for your data domain.
4. `count_unparsed_to_na` should be low and monitored.
5. Spot-check known anomaly IDs in the newest `clean_records_*.csv`.

## 14. Getting the best results

1. Keep `Site ID` consistent over time to improve centroid-based coordinate scoring.
2. Maintain and periodically review a fixture list of known problematic IDs.
3. Run QA diffs between consecutive exports, not only point-in-time QA.
4. Start with stricter coordinate confidence thresholds, then relax only with evidence.
5. Prefer geography-from-coordinate for analytics consistency.
6. Keep report templates focused and narrative-driven; do not overload with raw tables.
7. Run unit tests before every production pass.
8. Archive output artifacts with timestamps for reproducibility.

## 15. Testing and validation

Run tests:

```r
testthat::test_dir("tests/testthat", reporter = "summary")
```

Recommended additions for production hardening:
- Regression fixtures for known anomaly IDs.
- Data-contract checks for integer-only count fields.
- Assertions that `record_change_log` is present and last column.
- Before/after geography mismatch rates in QA.

## 16. Troubleshooting

### `Quarto command-line tools path not found`

Cause: CLI missing, even if R package `quarto` is installed.

Fix:
- Install Quarto CLI and ensure it is on PATH.
- Or run data-only outputs (`outputs = character(0)`).

### `Error running quarto CLI from R`

Common causes:
- Missing report runtime packages (`ggplot2`, `scales`, `knitr`).
- PDF requested but no LaTeX engine/TinyTeX.
- Template execution error for specific users/records.

Fix:
1. Run `setup_pipeline_dependencies(...)` from `R/setup.R`.
2. Inspect `output/users/index_<year>.csv` for per-user/per-format error details.
3. Temporarily set `outputs.formats` to `["html"]` to isolate PDF toolchain issues.

### DuckDB unicode errors on metrics

The pipeline sanitizes character columns and falls back to in-memory dplyr automatically if DuckDB fails.

If performance drops unexpectedly:
- Audit source encoding quality.
- Keep `encoding_candidates` aligned to export reality.

### `sf`/Natural Earth issues

If geography overrides fail:
- Confirm `sf`, `rnaturalearth`, and `rnaturalearthdata` are installed.
- Optionally install `rnaturalearthhires`.
- Expect `st_intersects` planar warnings when `s2` is temporarily disabled for robust joins.

### `targets` skips after code changes

Invalidate affected targets explicitly (see section 5.3).

### `targets` reports another process is already running

Cause: stale process lock in `_targets/meta/process` (common after interrupted or parallel interactive runs).

Fix:

```r
targets::tar_unblock_process(store = "_targets")
```

Then rerun `run_pipeline(...)`.

## 17. Extending the pipeline safely

When adding logic:
1. Add a dedicated function in `R/` (single responsibility).
2. Add a change tag for any row-level transformation.
3. Update tests with both positive and edge cases.
4. Add QA counters if change impacts key quality dimensions.
5. Keep raw fields where overrides occur.

## 18. Production run checklist

Before run:
1. Confirm latest export filename and timestamp.
2. Confirm config year and outputs.
3. Run tests.

Run:
1. Execute `run_pipeline(...)`.
2. Confirm targets complete successfully.

After run:
1. Inspect `qa_summary_*.csv` and `qa_change_tags_*.csv`.
2. Verify known anomaly IDs in `clean_records_*.csv`.
3. Validate report generation status (or expected skip).
4. Archive artifacts and record run metadata.

## 19. Recommended operating pattern

- Weekly or biweekly: data-only production pass + QA trend review.
- Monthly: threshold review and fixture maintenance.
- End-of-year: freeze config + run final pass + render reports.

This pattern keeps data quality drift under control and improves confidence in user-facing narratives.
