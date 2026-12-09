# Roadmap

One sprint is one day: one doc and one LinkedIn post.

## Phase 1: Data + backtest engine (Sprints 1–4)

| Sprint | Focus | Done when |
|---|---|---|
| 1 | **Data download.** BTCUSDT 1-minute spot bars from `data.binance.vision`, checksums checked, stored as Parquet | Full history on disk, every file's checksum checked |
| 2 | **Data checks + timeframes.** Gaps, duplicates and timestamp errors; build 5m/15m/1h/4h/1d from the 1m data | Resampled bars match Binance's own bars exactly |
| 3 | **Backtest engine core.** Event loop, signal on bar close and fill at the next bar's open, fees (0.1% spot taker), slippage | Engine runs one simple strategy from start to finish |
| 4 | **Engine checks + metrics.** Buy-and-hold matches the benchmark, random entries lose roughly the fees; Sharpe, max drawdown, exposure, turnover. **Lock the holdout data** | All checks pass and the holdout data is untouched |

## Phase 2: Strategy research + validation (Sprint 5, loop 6.x, 7, 8)

| Sprint | Focus | Done when |
|---|---|---|
| 5 | **Hypothesis + strategy v1.** Write down the hypothesis and pass criteria first; signals, sizing, stops, exits; full in-sample backtest | Hypothesis and criteria committed to git with a date |
| 6.1 … 6.N | **Refinement loop.** Run, find the biggest source of losses, change one thing, run again, log the result | Profitable in-sample after fees, or the round limit (8–10) is reached |
| 7 | **Robustness.** Walk-forward test, parameter heatmap, Monte Carlo reshuffle of trades, fees doubled, results year by year | Results hold up when parameters shift ±20%; if not, back to 6.x |
| 8 | **Holdout test, once.** Freeze everything, run on the locked data, adjust for variants tried (deflated Sharpe ratio) | Pass → Phase 3. Fail → write it up, new hypothesis at Sprint 5 |

**Loop rules:** one change per round, in-sample data only, every change needs a market reason, every round logged, round limit set in advance.

## Phase 3: Paper trading (Sprints 9–13)

| Sprint | Focus |
|---|---|
| 9 | Live data feed: WebSocket, reconnects, gaps filled from REST, bars built the same way as the backtest |
| 10 | Paper execution: the same strategy code runs in backtest and live |
| 11 | Backtest vs paper comparison, trade by trade |
| 12 | Monitoring + alerts: decision log, PnL, Telegram alerts |
| 12.5 | Server deployment: VPS, systemd, restarts, backups |
| 13 | 2–4 weeks of paper trading with no changes |

## Phase 4: Small live trading (Sprints 14–18)

| Sprint | Focus |
|---|---|
| 14 | Order management + API key security (trade-only keys, withdrawals disabled, IP whitelist) |
| 15 | Pre-trade risk checks: position and loss limits, kill switch, stale-data guard |
| 16 | Failure testing: kill the process mid-trade, drop the feed, recover from the exchange's actual position |
| 17 | Go live with tiny size ($100–500) |
| 18 | Live vs backtest report + trade ledger for tax |

## Phase 5: Improve and scale (Sprints 19–25)

| Sprint | Focus |
|---|---|
| 19 | Execution: maker entries, timing, fill quality |
| 20 | Position sizing: volatility target, capped fraction of Kelly |
| 21 | Second strategy that behaves differently, through Phase 2 again |
| 22 | Portfolio: allocation, correlation, risk parity |
| 23 | Other coins (ETH, SOL), each on its own holdout data |
| 24 | Strategy decay monitoring and switch-off rules |
| 25 | Wrap-up: full case study and lessons learned |
