# Sprint 1: BTC 1-minute data download

**Phase:** 1, Data + backtest engine
**Market:** Binance spot, BTCUSDT
**Language:** Python 3.12
**Duration:** 1 day

---

## Goal

Download BTCUSDT 1-minute bars for the whole history of the pair (Aug 2017 to now) from Binance's public data archive. Check every file's checksum and store the bars as clean, typed Parquet. This file is the base for everything that comes later.

Out of scope today: resampling to other timeframes and gap analysis (Sprint 2), the backtest engine (Sprint 3).

---

## Data source

| Item | Value |
|---|---|
| Archive | `https://data.binance.vision` (public, no API key) |
| Monthly files | `data/spot/monthly/klines/BTCUSDT/1m/BTCUSDT-1m-YYYY-MM.zip` |
| Daily files | `data/spot/daily/klines/BTCUSDT/1m/BTCUSDT-1m-YYYY-MM-DD.zip` (for the current, unfinished month) |
| Checksum | Same URL + `.CHECKSUM` (SHA-256, `<hash>  <filename>`) |
| First bar | 2017-08-17 04:00 UTC |

### File format (checked on real files)

Each file is a CSV with **no header row** and 12 columns:

| # | Column | Type |
|---|---|---|
| 0 | open_time | int timestamp |
| 1 | open | float |
| 2 | high | float |
| 3 | low | float |
| 4 | close | float |
| 5 | volume (BTC) | float |
| 6 | close_time | int timestamp |
| 7 | quote_volume (USDT) | float |
| 8 | trades | int |
| 9 | taker_buy_base_volume | float |
| 10 | taker_buy_quote_volume | float |
| 11 | ignore | drop it |

### Things found in the real files

1. **The timestamp unit changes in 2025.** Files up to 2024-12 use **milliseconds** (`1733011200000`). From 2025-01 they use **microseconds** (`1735689600000000`). If you parse both as milliseconds, every 2025+ date lands tens of thousands of years in the future. Normalise per file: if the value is above 1e15, divide by 1000.
2. **There are zero-volume bars.** The 2017-08 file has bars with volume 0 and 0 trades (open = high = low = close). These are real bars, not errors. Keep them and flag them; Sprint 2 decides how to treat them.
3. **The `ignore` column isn't always 0.** In 2017 it holds odd non-zero values. Drop it.
4. **Row counts are a quick sanity check.** A full 31-day month should have 44,640 rows (31 × 1440). 2024-12 and 2025-01 both have exactly 44,640. August 2017 has 21,360 because it starts on the 17th.

---

## Tasks

### 1. Project setup
- [ ] Create a `pyproject.toml` with the dependencies: `requests`, `polars`, `pyarrow`, `pytest`
- [ ] Create the folder layout:
  ```
  btc-quant-public/
    data/raw/        # downloaded zips (git-ignored)
    data/parquet/    # cleaned output (git-ignored)
    src/btcq/data/   # download + clean code
    tests/
    sprints/
  ```
- [ ] Add a `.gitignore` covering `data/`, `.venv/` and `.env`
- [ ] Initialise git and make the first commit

### 2. Downloader (`src/btcq/data/download.py`)
- [ ] Build the list of months from 2017-08 to last month, plus daily files for the current month
- [ ] Download each zip and its `.CHECKSUM`, and check the SHA-256. **If a checksum doesn't match, delete the file and fail. Never keep a file that failed its checksum.**
- [ ] Make it resumable: skip files already downloaded and checked
- [ ] Retry with backoff on network errors, and add a small delay between requests
- [ ] Log each file: name, rows, size, checksum OK

### 3. Clean + store (`src/btcq/data/clean.py`)
- [ ] Read each CSV with the fixed 12-column schema (no header)
- [ ] Normalise `open_time` and `close_time` to UTC datetime, detecting milliseconds vs microseconds per file
- [ ] Drop `ignore`, and set types (float64 for prices and volumes, int64 for trades)
- [ ] Add an `is_zero_volume` flag
- [ ] Write one Parquet file per year: `data/parquet/BTCUSDT_1m_YYYY.parquet`

### 4. Checks (`tests/`)
- [ ] Timestamps are strictly increasing and unique within each file
- [ ] `close_time` = `open_time` + 59.999 s on every row
- [ ] `low` ≤ `open`, `close` ≤ `high` on every row
- [ ] No negative prices or volumes
- [ ] The first 2025 bar parses to 2025-01-01 00:00 UTC (the timestamp-unit fix works)
- [ ] Row count per month = days × 1440, minus a list of known gaps (record gaps here; Sprint 2 analyses them)

### 5. Summary report (`reports/sprint01_data_summary.md`)
- [ ] Total rows, date range, file count
- [ ] Rows per year
- [ ] Number of zero-volume bars and missing minutes per year
- [ ] Disk size, raw vs Parquet

---

## Done when

- Every monthly file from 2017-08 to last month is downloaded, passes its checksum, and is stored as Parquet
- All tests in `tests/` pass
- The summary report exists, with real numbers
- Code is committed; `data/` is not

---

## LinkedIn post draft

> **Day 1 of building a BTC trading strategy in public.**
>
> Today: 1-minute BTCUSDT data from Binance's public archive, from August 2017 to today, a few million candles.
>
> What I found:
> - Binance changed timestamps from milliseconds to microseconds on 1 Jan 2025. Parse them the old way and your 2025 data lands tens of thousands of years in the future.
> - Some 2017 candles have zero volume and zero trades. They're real, so they shouldn't be deleted without thinking about it.
> - Every file is checked against Binance's SHA-256 checksum before I use it.
>
> Every result later in this series depends on this file being right.
>
> Tomorrow: gaps, missing minutes, and building 5m / 1h / 4h / 1d bars from the 1-minute data correctly.
>
> #quant #bitcoin #algotrading #python #buildinpublic

*(Fill in the real row count and the number of missing minutes from the summary report before posting.)*
