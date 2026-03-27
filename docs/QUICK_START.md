# eButterfly v2 Pipeline Quick Start

Use this when you need to run production cleaning + QA quickly.

## 1. One-time setup

Install core R packages:

```r
install.packages(c(
  "targets", "yaml", "readr", "dplyr", "stringr", "tidyr", "purrr", "lubridate",
  "sf", "rnaturalearth", "rnaturalearthdata", "duckdb", "DBI", "dbplyr",
  "quarto", "ggplot2", "scales", "knitr", "plotly", "DT", "htmltools", "testthat"
))
```

Recommended one-command setup helper:

```r
source("R/setup.R")
setup_pipeline_dependencies(
  include_reports = TRUE,
  include_acceleration = TRUE,
  include_pdf_toolchain = TRUE,  # installs TinyTeX for PDF if needed
  include_hires_geo = TRUE
)
```

Optional (better admin boundaries):

```r
install.packages("remotes")
remotes::install_github("ropensci/rnaturalearthhires")
```

Optional for report rendering: install Quarto CLI and ensure it is on `PATH`.

macOS example:

```bash
brew install --cask quarto
```

Verify in R:

```r
system("quarto --version")
```

## 2. Standard production run

From repo root:

```r
source("R/pipeline.R")
run_pipeline(
  config_path = "config/default.yml",
  year = 2025,
  export_path = "all_records_2026_01_06_05_00_02.csv",
  outputs = c("team", "users")
)
```

If Quarto CLI is missing, data pipeline still completes and report rendering is skipped.
If PDF toolchain is unavailable or fails a smoke test, PDF is auto-skipped and HTML still renders.

## 3. Data-only run (fastest + safest)

```r
run_pipeline(
  config_path = "config/default.yml",
  year = 2025,
  export_path = "all_records_2026_01_06_05_00_02.csv",
  outputs = character(0)
)
```

## 4. Fast report smoke test (subset of users)

Use this after template/code changes to validate styling/interactivity without rendering all user reports:

```r
run_pipeline(
  config_path = "config/default.yml",
  year = 2025,
  export_path = "all_records_2026_01_06_05_00_02.csv",
  outputs = c("team", "users"),
  user_report_limit = 5
)
```

Check `output/users/index_2025.csv` for per-user status/error details.

## 5. If you changed repair logic, force rebuild

```r
targets::tar_invalidate(names = c(
  "repaired_data", "geo_data", "cleaned_data", "cleaned_data_path",
  "metrics", "qa_report", "team_report_files", "user_report_index"
))
run_pipeline(config_path = "config/default.yml", year = 2025)
```

## 6. Where outputs go

- Cleaned dataset: `output/artifacts/clean_records_<timestamp>.csv`
- QA summary: `output/artifacts/qa_summary_<timestamp>.csv`
- QA tag frequencies: `output/artifacts/qa_change_tags_<timestamp>.csv`
- Team reports/dashboard (if Quarto CLI present): `output/team/`
- User reports (if Quarto CLI present): `output/users/`

## 7. What to check after every run

1. `rows_invalid_coordinates_after_repair` in `qa_summary`.
2. `coord_unresolved_invalid` and `count_unparsed_to_na` in `qa_change_tags`.
3. Spot-check known anomaly IDs in newest `clean_records_*.csv`.
4. Confirm `record_change_log` is the last column and populated.

## 8. Verify specific Occurance IDs quickly

```r
f <- system("ls -t output/artifacts/clean_records_*.csv | head -n 1", intern = TRUE)
ids <- as.character(c(25302:25312, 30783))
cols <- c(
  "OccuranceID", "Latitude_raw", "Longitude_raw", "Latitude", "Longitude",
  "Country_raw", "Province_State_raw", "Country", "Province/State", "record_change_log"
)
d <- data.table::fread(f, select = cols, encoding = "Latin-1", na.strings = "")
d[d$OccuranceID %in% ids][match(ids, OccuranceID)]
```

## 9. Common issues

- `Quarto command-line tools path not found`: install Quarto CLI, or run data-only.
- `Error running quarto CLI from R`: check `output/users/index_<year>.csv` for per-user/per-format `status` and `error` details.
- PDF requested but skipped: ensure TeX toolchain works (`tinytex::is_tinytex()`), or run HTML-only (`outputs$formats: ["html"]`).
- Reports look unstyled or plots missing:
  - verify `output/team/team_report_files/`, `output/team/team_dashboard_files/`, and `output/users/user_report_files/` exist
  - verify `output/team/report_theme.css` and `output/users/report_theme.css` exist
- DuckDB SQL warning/error: pipeline falls back to in-memory metrics automatically.
- `targets` skips unexpectedly: run `tar_invalidate(...)` and rerun.
- `targets` says another process is running: run `targets::tar_unblock_process(store = "_targets")` and rerun.

## 10. Team defaults

- Trend scope default starts at 2011.
- Coordinates are authoritative only after repair/validation.
- Geography fields are overridden from coordinates when derived values exist.
- `x`-style count tokens are standardized to `1`.
