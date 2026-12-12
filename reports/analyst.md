# Weekly analyst review (2026-12-12)

## Bottom line
The bot is up to date on paper but is down **-8.3%** since the sim began on 2026-09-22 ($1,000 → about $917). It is mostly in T-bills right now, and the signal file looks stale. Check the run schedule (see Anomalies).

## What it holds and why
- **About 78% is in BIL (T-bills), roughly $717.** The `guarded_growth` preset is running with its credit-stress flag on. HYG/IEF is below its 50-day average, so risk exposure is halved. Market breadth is only 38%, and the regime is not risk-off.
- **The other ~22% is eight momentum ETFs.** Each is positive on 3-6-12-month momentum and above its 150-day average. They are inverse-volatility weighted at 1.5–3.8% each:
  - XLP, XLB, XLV, XLF, XLE
  - UUP, XBI, USO
- **The core slice is empty (`core: null`).** None of SPY, QQQ or EFA passes its trend filter, so that half of the book is also in T-bills.
- The last rebalance on 2026-12-03 dropped DBC, which broke its trend. It added XLP, UUP, XLB and XLF.
- Several positions are under water: USO -16%, XLF -7%, XLE -7%, XLB -6%. XLV (+6%) and XBI (+2%) are the winners. These are small slices, so the dollar impact is small.

## Live vs backtest
| | Live (11 weeks) | Backtest |
|---|---|---|
| Return | -8.3% (annualised -33%, not meaningful over 11 weeks) | +12.4% CAGR, 2026 YTD +12.8% |
| Max drawdown | -14.0% | -22% worst in 18 years |
| Losing months | 3 of 4 (the current month is +0.2%) | 41% of months lose |

- The drawdown is inside the backtested range, but the start has been bad. The kill switch at 40% below the high-water mark is far away.
- **Almost all of the damage came from 2x funds in late Oct and early Nov.**
  - QLD lost about $39 across its lots, including a single -$35 lot (-15%) sold on 2026-10-30.
  - SSO lost about $23 in a round trip.
  - Together that is more than 70% of the -$83 closed-trade loss.
- Trend exits then rotated the book into T-bills, so it largely missed the rebound. That is the expected cost of a trend filter, not a code fault.
- The 46 closed trades have a 26% win rate and a profit factor of 0.07. Most are small lots and the sample is tiny, so this says little about the strategy.
- Execution cost is +5.0 bps per fill, which matches the backtest assumption.
- The news layer has not fired yet, so there is no scorecard.

## Anomalies and things to check
1. **Stale signals.** `targets.json` is dated 2026-12-03, but today is 12-12. The equity curve has points through 12-09 and none for 12-01, 12-02, 12-10 or 12-11. Holdings were refreshed on 12-12. A strategy step is due every trading day, so either the runs stalled or the signal file is not being rewritten. Check the scheduler logs. Since the book is mostly BIL, the cost is low for now.
2. **Equity mismatch.** The track record says $916.75 (as of 12-09). The ledger and holdings say $910.59 (12-12). That is a drop of about $6 from 12-09 to 12-12, which fits the weak USO, XLE and XLF positions. It is worth confirming it is a real move and not a data-source difference.
3. **Holdings match targets.** BIL is 78.7% of equity against a 78.1% target. Every target ETF is held, and nothing is held that is not a target. The ETF weights differ only by price drift (for example XLV $35 vs about $31.5 targeted). No position is unmanaged.
4. **Halted state.** Nothing here shows a halt. `targets.json` reports `rebalanced: true`, and the drawdown is nowhere near the kill switch. I did not read `signals/state.json`, so I could not confirm that `halted` is absent.
5. **Tax note.** The report counts 22 possible wash sales, but its table lists 20 rows. That is only relevant in a taxable account.
6. **Live gate.** The strategy rules require 20 clean paper runs before going live. The missing days above may matter for that count.

## Verdict
Nothing is broken in the holdings logic. The bot is defensively positioned, as the credit-stress and weak-breadth rules intend. The concerns are the apparently stalled daily runs since 12-03 and the early losses from the 2x funds. Fix the scheduling first, then keep watching the results.
