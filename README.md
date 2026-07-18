# HARTI Daily Price Dataset -> Prophet Forecasting Pipeline

This project builds a Facebook Prophet time-series forecasting pipeline for
Sri Lankan agricultural commodity prices, sourced from the Hector
Kobbekaduwa Agrarian Research and Training Institute (HARTI)'s daily
wholesale price reports (harti.gov.lk). It covers Pettah market rice &
subsidiary food crop prices and Peliyagoda market vegetable/fruit prices.

The pipeline is four sequential scripts, each idempotent (safe to re-run -
only new/changed data gets reprocessed), producing one output folder that
feeds the next stage:

```
download_pdfs.py        ->  PDFs/<year>/<month>/<date>.pdf
batch_process_pdfs.py   ->  price_data/<item>.json
prepare_prophet_data.py ->  prophet_data/<item>.csv
generate_forecasts.py   ->  forecast_report.html
```

All copy-paste-ready commands to run this pipeline are in
[`COMMANDS.md`](./COMMANDS.md). This file explains the *why* and *how* behind
each step.

---

## Forecast report preview

The final output of the pipeline, `forecast_report.html`, is a single
self-contained file - just double-click it (or drag it into a browser) to
open, no server or internet connection needed after it's generated.

What you'll see:

- A grid of 65 small charts, one per item, each showing the actual historical
  price (blue line, with the reported min-max range shaded behind it) next to
  the Prophet forecast (orange line, with its uncertainty range shaded behind
  it) for the next `--days` (default 30) days.
- A text box at the top to filter the grid down to items matching a typed name.
- Hovering anywhere on a chart pops up the exact date plus the actual or
  predicted price range at that point.
- A "View large" (⤢) button on every card opens that one chart full-size in a
  pop-up dialog - useful once you want to zoom in on a single item's trend
  instead of squinting at the small grid version.

Because it embeds a full Plotly chart per item, the file itself is sizeable
(roughly 10-15 MB) - that's expected and doesn't affect anything once it's
open in a browser. Re-generate it any time with the command in
[`COMMANDS.md`](./COMMANDS.md) after new data comes in.

**What one chart looks like** (real data, Samba 1 rice - actual price with
its reported range shaded behind it, next to the 30-day Prophet forecast
with its uncertainty range shaded behind it):

![Single item chart](./docs/preview_chart.png)

**What the full report page looks like** (a 6-item sample of the 65-item grid
- each card in the real report is interactive and has its own "View large"
button):

![Grid of charts](./docs/preview_grid.png)

**The suitability table behind the item selection** (`prophet_data_sufficiency.xlsx`
- a sample of Good/Marginal/Not Suitable rows, plus the overall counts):

![Suitability table](./docs/preview_table.png)

*(These three images are static renders built from the real pipeline data
for documentation purposes - not literal screenshots of the interactive
HTML, since this environment couldn't install a headless browser to capture
one. Open `forecast_report.html` itself for the live, hoverable, zoomable
version.)*

---

## 1. Data source

HARTI publishes a daily "Wholesale Prices" PDF report containing two tables:

- **Rice & Subsidiary Food Crops** (Pettah market) - has a native reported
  price range (min - max) *and* an average.
- **Vegetables/Fruits** (Peliyagoda market, plus regional up-country/low-country
  sub-categories, bananas, and other fruits) - only a reported range; no
  native average is printed, so the average is computed as the range midpoint.

The site is inconsistent about where PDFs are hosted:

- The month-folder a PDF sits under doesn't always match the actual date
  (e.g. every day from 2025-07 to 2025-12 was uploaded under the "December"
  folder, and 2026-01/02 under "February").
- The filename template changed starting 2026-04-01, from
  `daily_<DD-MM-YYYY>.pdf` to `Vegetable%20Pricenew%20ex1(<YYYY.MM.DD>).pdf`.

`download_pdfs.py` handles this by generating an ordered list of plausible
URLs per date (own month folder + known anomalous folders, crossed with both
filename templates) and trying each until one resolves to a real PDF.

## 2. Pipeline stages

### Stage 1 - `download_pdfs.py`

Downloads daily PDFs into `PDFs/<year>/<month>/<YYYY-MM-DD>.pdf`. Logs every
attempted date to `PDFs/download_log.csv` with an outcome (`downloaded`,
`not_found`, `failed`). On re-runs:

- A date whose file already exists is skipped (no request made).
- A date already logged `not_found` (the site simply had no report that day
  - weekends/holidays/gaps) is skipped unless `--force`.
- A date previously logged `failed` (network/timeout error) is retried
  automatically.

Supports `--dry-run` (HEAD requests only, nothing written) to preview what a
real run would do before committing to it.

Currently holds **826 PDFs** spanning 2024-01-01 through the most recent
date downloaded (site coverage has ~62 site-wide gap-dates across that span
where no report was published at all).

### Stage 2 - `batch_process_pdfs.py` / `batch_process_pdfs_parallel.py`

Walks `PDFs/` year -> month -> date order and calls into
`extract_pdf_prices.py` (the core parsing module) for each PDF. Each
distinct item gets its own growing JSON array file in `price_data/`, with
the newest date always at index 0.

Key parsing design decisions (all driven by real PDF inconsistencies found
during development):

- **Pages are classified by table header content, not fixed page index** -
  some PDFs omit the Pettah table entirely, reorder pages, or repeat a
  Sinhala duplicate later in the file. `classify_page()` inspects each
  page's actual header text before parsing it.
- **Category headers on the vegetable page are detected by name-matching**
  (`VEG_CATEGORY_RE`) rather than "all other columns are empty," since a
  stray leftover metadata row (e.g. a bare date) was previously
  mis-detected as a new category header and corrupted everything after it.
- **Item names never absorb stray numbers.** Ambiguous/malformed rows
  (missing range dash, a rogue decimal value appearing before the real
  range) fall through to a "name only, null price" record rather than
  guessing - wrong silent data was judged worse than an honest gap.
- **Inconsistent item-name text wrapping is normalized**
  (`normalize_peliyagoda_name()` + `PELIYAGODA_NAME_ALIASES`) so e.g.
  "Karathakolomban" (4 different truncated variants across different PDF
  renders) merges into one canonical item file instead of fragmenting.
- **Writes are atomic** (temp file + `Path.replace()`) so a killed/interrupted
  process can never leave a truncated/corrupted JSON file.

Idempotency log: `price_data/processing_log.csv`, keyed by each PDF's path
**relative to the PDFs root** (e.g. `2024/01/2024-01-10.pdf`) + file
modification time - deliberately *not* the fully-resolved absolute path,
since the same file resolves to a different absolute path depending on the
machine/mount it's processed from, which would otherwise make the log fail
to recognize already-processed files when switching machines.

`batch_process_pdfs_parallel.py` is a faster variant for large one-off
backfills - it parses PDFs concurrently with a process pool (the CPU-bound
part) but writes to the shared per-item JSON files sequentially in the main
process to avoid race conditions. Both scripts share the exact same log
format/semantics and are safe to interchange.

**Permanently excluded items** - some items had effectively no usable price
history (always `-` in the source, or the item was discontinued/replaced
partway through the tracked period) and were removed from extraction
entirely via `IGNORED_ITEMS` in `extract_pdf_prices.py` (their JSON files
were also deleted, so they never reappear):

| Category | Item | Reason |
|---|---|---|
| Dried Chillies | Local | 0 non-null records across all 925 days tracked |
| Imported Rice | Raw red | 0 non-null records across all 925 days tracked |
| Imported Rice | Nadu | Last real price 2025-05-14, appears discontinued |
| Up Country Vegetable | Cabbage (N'Eliya) | Last real price 2025-11-27, 269-day max gap |
| Big Onion | Local | Last real price 2025-12-18, appears discontinued |
| Low country Vegetable | Big-onion Local | Last real price 2025-12-18, appears discontinued |
| Pulses | Cowpea (White) | Only tracked 2025-07 to 2025-12, insufficient history |
| Other Fruits (Rs/Fruit) | Karathakolomban | Last real price 2025-12-22, appears discontinued |
| Other Fruits (Rs/Fruit) | Mango - Betti | Sparse (17.8% coverage), excluded per project decision |

**65 items remain** in `price_data/` / `prophet_data/` after these exclusions.

### Suitability analysis (`prophet_data_sufficiency.xlsx`)

Before building the Prophet stage, every extracted item was scored against
4 measures (non-null record count, coverage %, date span, and max
consecutive-gap length) and classified Good / Marginal / Not Suitable via a
live formula in the workbook (see its "Methodology" sheet for exact
thresholds). This produced the original 54 Good / 11 Marginal / 9 Not
Suitable split - the 9 "Not Suitable" items are exactly the ones listed in
the exclusion table above. The workbook itself was not regenerated after the
exclusions, so its item list still shows 74 rows; treat it as a point-in-time
snapshot that justified the exclusion decisions, not a live view of the
current 65-item dataset.

### Stage 3 - `prepare_prophet_data.py`

Converts each item's JSON history into Prophet's required input format: a
CSV with `ds` (date) and `y` (price) as the first two columns, sorted
chronologically ascending (source JSONs are newest-first; Prophet needs
oldest-first). Only dates with an actual reported average are included -
Prophet doesn't require a gap-free, fixed-frequency series, so null rows are
simply omitted rather than interpolated.

Alongside `ds`/`y`, each row also carries descriptive metadata: `item`,
`category`, `market`, `unit`, `min_price`, `max_price`, `average_computed`
(true for Peliyagoda's midpoint-derived averages, false for Pettah's
natively-reported ones). Prophet's `fit()` only ever reads columns literally
named `ds` and `y` and silently ignores the rest, so these extra columns are
safe to carry along - they make each CSV self-describing and keep the actual
historical min/max range available for charting, without needing a second
file or a separate min/max model.

Idempotency log: `prophet_data/conversion_log.csv`, keyed by source JSON
filename + modification time. Also auto-removes any leftover CSV whose
source JSON no longer exists (e.g. after adding an item to `IGNORED_ITEMS`).

**What one item's CSV looks like** (real data, last 12 rows of
`peliyagoda_up_country_vegetable_tomato.csv` - note `average_computed=True`
and the blank `unit`, since Peliyagoda's source table has no native average
or unit column, unlike Pettah):

![Prophet item CSV sample](./docs/preview_csv.png)

### Stage 4 - `generate_forecasts.py`

For each item CSV: fits a Prophet model on the historical `ds`/`y` series
(current defaults - plain Prophet defaults, `changepoint_prior_scale=0.05`,
additive seasonality; both were tried at tuned values, i.e.
`changepoint_prior_scale=0.5` + multiplicative seasonality, and reverted back
to defaults per project decision) and forecasts `--days` (default 30) days
past the last known date.

The price range is expressed the *recommended* way - Prophet's native
`yhat_lower`/`yhat_upper` uncertainty interval (`--interval-width`, default
0.90 = 90% band) on the average-price series - rather than training a
separate min/max model. This is the standard way to express prediction
uncertainty in Prophet and keeps the pipeline to a single model per item.

All 65 items are rendered as a grid of interactive charts in one
self-contained HTML page (`forecast_report.html`):

- **Historical**: shaded band = actual reported min-max range; solid line =
  actual average.
- **Forecast**: shaded band = Prophet's uncertainty interval; solid line =
  predicted average.
- Hovering anywhere shows the exact date and price range (`x unified` hover
  mode lines up both series in one tooltip).
- Each card has a "View large" (⤢) button that opens that specific chart in
  a big modal dialog (native `<dialog>` element) - it moves the actual live
  Plotly chart node into the dialog and back on close, so it stays fully
  interactive rather than being redrawn as a static copy.
- A text filter box at the top narrows the grid by item name.

## 3. Folder layout

```
06_price_dataset/
  PDFs/<year>/<month>/<date>.pdf      # stage 1 output + download_log.csv
  price_data/<item>.json              # stage 2 output + processing_log.csv
  prophet_data/<item>.csv             # stage 3 output + conversion_log.csv
  forecast_report.html                 # stage 4 output
  prophet_data_sufficiency.xlsx        # suitability analysis (point-in-time)
  scripts/
    download_pdfs.py
    extract_pdf_prices.py              # core parsing module (imported by stage 2)
    batch_process_pdfs.py
    batch_process_pdfs_parallel.py     # faster variant for large backfills
    prepare_prophet_data.py
    generate_forecasts.py
    requirements.txt
```

## 4. Data quality fixes made along the way

These were real bugs found and fixed during development (kept here for
context on why the parser looks the way it does):

- Trailing dash not fully stripped from item names ("Nadu - -" -> "Nadu -"
  instead of "Nadu").
- Fixed-page-index assumption failure - some PDFs lack the Pettah page
  entirely or reorder pages; fixed by classifying every page by content.
- Category mis-detection from stray metadata rows fragmenting vegetable
  items into per-date junk files; fixed via name-based category detection.
- Numeric leakage into Pettah item names (two variants - missing range dash,
  and a stray decimal appearing before the real range); fixed via
  decimal-aware truncation and an exclusion pattern in the item-name regex.
- Peliyagoda item-name fragmentation (`Karathakolomban`, `Passion Fruits`
  each had 3-4 differently-truncated variants) - fixed via explicit
  name-alias normalization.
- A corrupted/truncated JSON file caused by a killed process mid-write -
  fixed the root cause with atomic (temp file + rename) writes, and
  recovered the specific lost history from the source PDFs directly.
- Cross-machine path-portability bug: the processing log was keyed on
  `Path.resolve()` (fully-resolved absolute path), which differs between
  machines/mounts for the identical file - every PDF looked "new" the moment
  the script ran somewhere else, causing pointless reprocessing. Fixed by
  keying the log on the path relative to the PDFs root instead, and migrated
  the existing log in place.

## 5. Requirements

See `scripts/requirements.txt`:

```
pdfplumber>=0.11.0
requests>=2.28.0
pandas>=2.0.0
prophet>=1.1.5
plotly>=5.20.0
```

For exact commands to install dependencies and run each stage, see
[`COMMANDS.md`](./COMMANDS.md).
