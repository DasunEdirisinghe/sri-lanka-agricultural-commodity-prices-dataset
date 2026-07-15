# Commands

Copy-paste these from `scripts/` (all example commands below assume your
terminal's current directory is `06_price_dataset/scripts/`). See
[`README.md`](./README.md) for what each stage actually does.

## 0. One-time setup

```bash
cd scripts
pip install -r requirements.txt
```

## 1. Download PDFs

```bash
# First run / backfill specific years
python3 download_pdfs.py --years 2024 2025 2026 --output-dir ../PDFs

# Preview only - checks URLs, writes nothing (safe to run anytime)
python3 download_pdfs.py --years 2026 --output-dir ../PDFs --dry-run

# Re-download a specific date range instead of whole years
python3 download_pdfs.py --start-date 2026-07-01 --end-date 2026-07-31 --output-dir ../PDFs

# Re-check dates previously logged as "not found" (e.g. after the site adds a missing report)
python3 download_pdfs.py --years 2026 --output-dir ../PDFs --force
```

## 2. Extract prices from PDFs into per-item JSON

```bash
# Normal run (sequential, safe default)
python3 batch_process_pdfs.py ../PDFs --output-dir ../price_data

# Faster parallel version, for large backfills (adjust --workers to your CPU)
python3 batch_process_pdfs_parallel.py ../PDFs --output-dir ../price_data --workers 4

# Reprocess everything from scratch (e.g. after a parser fix in extract_pdf_prices.py)
python3 batch_process_pdfs.py ../PDFs --output-dir ../price_data --force
```

## 3. Convert per-item JSON into Prophet-ready CSVs

```bash
python3 prepare_prophet_data.py ../price_data --output-dir ../prophet_data

# Force-regenerate every CSV (e.g. after changing what columns get written)
python3 prepare_prophet_data.py ../price_data --output-dir ../prophet_data --force
```

## 4. Generate the forecast report (HTML)

```bash
# Default: 30-day forecast, 90% uncertainty interval
python3 generate_forecasts.py ../prophet_data --output ../forecast_report.html

# Longer forecast horizon
python3 generate_forecasts.py ../prophet_data --output ../forecast_report.html --days 60

# Narrower/wider uncertainty band
python3 generate_forecasts.py ../prophet_data --output ../forecast_report.html --interval-width 0.70
```

Then open `../forecast_report.html` in a browser (double-click it in Finder,
or drag it into a browser window).

## Run the whole pipeline in one go

```bash
cd scripts
python3 download_pdfs.py --years 2024 2025 2026 --output-dir ../PDFs
python3 batch_process_pdfs.py ../PDFs --output-dir ../price_data
python3 prepare_prophet_data.py ../price_data --output-dir ../prophet_data
python3 generate_forecasts.py ../prophet_data --output ../forecast_report.html
```

Every step is idempotent - re-running the whole block above at any time only
downloads/processes/converts what's new since the last run; nothing gets
redone unnecessarily.
