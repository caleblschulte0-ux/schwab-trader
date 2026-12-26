# Weekly analyst review (data through 2026-12-24)

## Bottom line
The sim account is at **$908.42 (-9.2%)** since 2026-09-22, and **70% in T-bills (BIL)**. Holdings match targets and there is no halt. The main concerns are **six trading days with no equity snapshot** and live results that are well behind the strategy's 2026 backtest figure.

## What it holds and why
| Holding | Value | Why |
|---|---:|---|
| BIL (T-bills) | $636.04 (70%) | 50% from the empty core, 20% from unfilled rotation slots |
| UUP (dollar) | $69.28 | Rotation |
| XLP (staples) | $57.69 | Rotation |
| XLV (health care) | $53.79 | Rotation |
| XBI (biotech) | $29.73 | Rotation |
| VNQ, XLRE (real estate) | $47.07 | Rotation |
| XLY, XLE | $14.55 | Rotation, small weights |
| Cash | $0.27 | |

- **Core (50%):** there is no core pick (`core: null`). Under `guarded_growth` the candidates are SPY and QQQ (held through the 2x funds SSO/QLD). By the rules, an empty core means the stronger of the two did not qualify, normally because it is below its 150-day average. I did not check prices to confirm this.
- **Rotation (50%):** ETFs need a positive 3/6/12-month score and a price above the 150-day average. The five tranches hold only 3 to 7 names each, not 8, so the sleeve is 30% invested. Breadth is low (34.5%).
- **Risk overlays:** credit stress is **off** (last week's review had it on), `risk_off` is false, and today's news check (12-25) found market risk 0 with no vetoes.
- **12-24 activity:** USO shows as a trend-break exit in two tranches and is not held.

## Live results vs backtest
| | Live (about 3 months) | Backtest (2008 to 12-18-2026) |
|---|---|---|
| Return | -9.16% | 2026: +12.6%; long-run +12.4% a year |
| Max drawdown | -14.0% | -22.0% |
| Losing months | 4 of 4 (September is a partial month) | 41% |

- Monthly returns: Sep -0.50%, Oct -4.12%, Nov -4.08%, Dec -0.73%.
- The live drawdown and loss are within what the backtest has seen (worst 12 months: -18.6%). The 2026 figures cover different periods, so they are not a like-for-like comparison. A backtest of 9/22 to 12/24 alone would be needed to tell whether live is tracking the model.
- **Leveraged funds drove most of the loss.** QLD and SSO trades account for about $61 of the $92 realised loss.
- Closed trades: 60, win rate 23%, profit factor 0.07. Many are tiny partial lots, so the count overstates the number of separate decisions.
- Fill cost averaged 5.0 bps, the same as the backtest assumes. This is the simulator, so it says nothing about real broker fills.
- The annualised Sharpe (-2.77) and CAGR (-31%) come from too short a window to mean much.

## Anomalies and checks
1. **Missing snapshots:** there are none for **12-01, 12-02, 12-10, 12-11, 12-14 and 12-15**. Last week's review flagged only the 12-10 to 12-15 gap. Check the trader workflow logs. If the bot did not run, no trend-break exits or rebalancing happened on those days.
2. **Latest run:** 12-25 was a correct no-op (market closed). The last trading decision was 12-24, and the next session is 12-28.
3. **Halt:** none. `state.json` has no `halted` key. Equity is 11.7% below the $1,029.15 high-water mark. The configured limit is 40% (about $617), assuming no `MAX_DRAWDOWN_HALT` repository variable overrides it.
4. **Targets vs holdings:** all positions match. The largest gap is XLE ($6.59 held against about $6.95 target), below the $5 minimum trade. USO and XLY, mismatched last week, are resolved (USO is no longer a target and XLY is held).
5. **Possible wash sales:** the track record counts 26. The latest includes XLE, sold at a loss 12-17 and rebought 12-24. This matters only in a taxable account.
6. **Stale figures in STRATEGY.md:** it shows `guarded_growth` at 13.2% a year and $10,100. The current backtest shows 12.4% and $9,090. Its "30%" kill switch in the guardrails section is the base setting, not the live preset's 40%.

## Suggested actions
- Find out why the six days are missing.
- Run the backtest over the live window to compare like with like.
- Hold off on real money until both are answered.
