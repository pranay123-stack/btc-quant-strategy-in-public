# BTC Quant Strategy: built in public

Building a Bitcoin trading strategy from scratch, one sprint a day, with every step documented and shared on LinkedIn. That includes the failures.

- **Market:** Binance spot, BTCUSDT
- **Data:** 1-minute bars from Binance's public archive, Aug 2017 to now; all other timeframes are built from them
- **Language:** Python 3.12 (polars, pyarrow, pytest)
- **Status:** Sprint 1 planned (data download)

## Why this exists

Most strategy posts show a backtest equity curve and stop there. This series builds the whole pipeline in the open, from raw data to a backtest engine, a researched strategy, validation, paper trading and small live trading, and reports results honestly. A strategy that fails its holdout test gets posted too.

## Roadmap

| Phase | Sprints | Focus |
|---|---|---|
| **1. Data + backtest engine** | 1–4 | Download and check 1m data, build other timeframes, event-driven backtest engine, engine checks and metrics, lock away holdout data |
| **2. Strategy research + validation** | 5, 6.1…6.N, 7, 8 | Write the hypothesis first, refine it in a capped loop (one change per round), robustness tests, a single holdout test |
| **3. Paper trading** | 9–13 | Live feed, paper execution, backtest vs paper comparison, monitoring, 2–4 weeks of paper trading |
| **4. Small live trading** | 14–18 | Order management, risk checks, failure testing, tiny live size, live vs backtest report |
| **5. Improve and scale** | 19–25 | Execution, sizing, a second strategy, portfolio, other coins, strategy decay monitoring, wrap-up |

The full roadmap is in [ROADMAP.md](ROADMAP.md).

## Rules for the series

1. **Real data only.** No synthetic prices.
2. **No lookahead.** Signals use the bar close; fills happen at the next bar's open, after fees and slippage.
3. **The holdout data is used once per hypothesis.** It is locked in Sprint 4 and tested in Sprint 8.
4. **Every refinement is logged**, including rejected ones, so the final result can be adjusted for the number of variants tried.
5. **Results are posted whether they're good or bad.**

## Sprints

| # | Title | Doc | Status |
|---|---|---|---|
| 1 | BTC 1-minute data download | [md](sprints/sprint-01-data-download.md) · [docx](sprints/sprint-01-data-download.docx) | Planned |

## Repository layout

```
sprints/      one doc per sprint (markdown + Word)
src/btcq/     source code (from Sprint 1 on)
tests/        tests
reports/      generated result summaries
data/         downloaded and processed data (not committed)
```

## Disclaimer

This is research and education, not financial advice. Nothing here is a recommendation to trade. Crypto trading carries a real risk of loss.

## License

[MIT](LICENSE)
