# Weekly analyst review (as of 2026-12-18 data)

## Bottom line
The sim account is at **$910.76 (-8.9%)** since the 2026-09-22 start. The bot is currently about **87% in T-bills (BIL)** because the credit-stress signal is on. It is working as the rules describe, but live results are far below the backtest. One run-continuity gap needs a look (see Anomalies).

## What it holds and why
- **Regime:** HYG/IEF is below its 50-day average, so the credit-stress rule is active and risk exposure is halved. Breadth is low (27.6% of the universe is eligible) and exposure is 13.1%. `risk_off` is false.
- **Core (50% sleeve):** no core pick (`core: null`). That means none of SPY, QQQ or EFA is above its 150-day average, so that sleeve sits in BIL. This is the rule working as written.
- **Rotation picks (tranche 4/5 rebalance on 12-18):** USO, UUP, VNQ, XBI, XLP, XLRE, XLV and XLY. Each is a small inverse-volatility weight (0.2% to 3.3%). These are defensive and real-asset names (staples, health care, REITs, dollar, biotech), which fits a market where equity indices are below trend.
- **Actual holdings:** BIL $791 (86.9%), XLP $32, UUP $29, XLV $28, XBI $17, VNQ $5.67, XLRE $5.62, and $1.85 cash. Market values plus cash add up to the reported equity.
- **News layer:** no overrides have ever fired, so there is nothing to score. It has had no effect on results.

## Live results vs backtest
| | Live (3 months) | Backtest |
|---|---|---|
| Return | -8.9% (Sep -0.5%, Oct -4.1%, Nov -4.1%, Dec so far -0.5%) | 2026 **+12.6%** YTD; 12.4% CAGR |
| Max drawdown | -14.0% | -22% worst in 18 years |
| Losing months | 4 of 4 | about 41% |

- Four losing months in a row is unusual against a 41% historical losing-month rate. It is not impossible over a short sample.
- The 3-month Sharpe (-2.79) and CAGR (-32%) are annualised from a very short window. Don't read anything into them.
- The damage came in October and early November. The bot bought leveraged QLD and SSO and some tech and index ETFs in late September and October. It sold them in a sharp pullback, taking -15% on the main QLD lot and about -5% on the SSO lots.
- The closed-trade stats are poor (58 trades, 24% win rate, -$91 realised, profit factor 0.07). Many of the 58 "trades" are tiny BIL lots, so the count is inflated.
- The backtest's 2026 figure (+12.6%) and the live record (down over the same months) diverge a lot. Possible causes are timing (live started 9/22), whipsaw from the 10-day staggered tranches in a choppy market, and the credit-stress signal cutting exposure after the drop. Fill costs are not the cause: execution averaged 5.0 bps, which matches the backtest assumption.
- The drawdown is -14% against a 40% kill-switch threshold (the table's figure for `guarded_growth`), so a halt is not close.

## Anomalies and items to check
1. **Stalled or missing runs.** The equity curve has no points for 2026-12-10, 12-11, 12-14 and 12-15 (it jumps from 12-09 to 12-16), so about four trading days are missing. Check the workflow logs for failed runs. The bot's one-step-per-day logic means missed days are skipped rather than caught up. This could also be a gap in the snapshot. The 12-18 run did complete.
2. **Targets vs holdings mismatch.** Two target names are not held: **USO** (0.23%, about $2) and **XLY** (0.43%, about $3.90). They are probably below a minimum order size or buying power was short. Cash is only $1.85. The mismatch is cosmetic in dollars. Everything else is in line: the other targets are held at close to their weights, and BIL is 86.9% against a 86.9% target.
3. **Halted state:** nothing here shows a halt (the bot traded on 12-18), but `signals/state.json` was not in the files reviewed, so this is not confirmed.
4. **Possible wash sales:** 20 listed loss sales with repurchases within 30 days (the report header says 23). This only matters in a taxable account.
5. **Documentation inconsistency:** STRATEGY.md says the kill switch is 30% in the base rules and 40% for `guarded_growth` in the table. STRATEGY.md also gives a 13.2% CAGR for `guarded_growth`, while the current backtest shows 12.4%. The 20-run paper gate for going live appears to be satisfied only if those runs were "clean". The missing days may matter for that count.

## Suggested actions
- Confirm why 12-10 to 12-15 have no snapshots.
- Keep watching. At about 4 months and -8.9%, this is inside the strategy's historical loss range, but it is the wrong direction against the backtest.
- Don't go live with real money until the live record and the backtest are closer and the run gaps are explained.
