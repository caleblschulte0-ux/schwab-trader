# Weekly analyst review: 2 January 2027

**Mode:** simulator (no real money) · **Preset:** `guarded_growth` · **Latest decision:** 31 December 2026

## Bottom line
- The bot is **not halted**, and holdings match targets apart from one position too small to trade.
- It is **down 9.5%** since starting on 22 September ($1,000 to $905.11 at the 31 December close).
- It is positioned defensively, with about 64% in T-bills (`BIL`).
- There are gaps in the equity history and some documentation mismatches to look into (see below).

## What it holds and why

Equity $905.30, cash $3.56 (snapshot of 1 January).

| ETF | Value | Share | Unrealized |
|---|---:|---:|---:|
| BIL (T-bills) | $577.07 | 63.7% | -0.12% |
| UUP (US dollar) | $108.34 | 12.0% | +0.48% |
| XLP (consumer staples) | $47.93 | 5.3% | -2.32% |
| XLV (health care) | $44.65 | 4.9% | +2.58% |
| XLRE (real estate) | $43.91 | 4.9% | -1.99% |
| VNQ (real estate) | $43.86 | 4.8% | -2.08% |
| XLE (energy) | $20.18 | 2.2% | +0.41% |
| XLY (consumer discretionary) | $15.80 | 1.7% | -1.00% |

- **Core half: all in T-bills.** The targets show no core holding. Under the rules, the core is held only while the chosen index passes its trend filter (above its 150-day average). I did not check prices myself.
- **Rotation half: 36% of the account invested, the rest in T-bills.** It holds ETFs with positive 3/6/12-month momentum that are above their 150-day average, weighted toward the less volatile ones. The five tranches rebalance on different days, so names held by only some tranches get smaller weights.
- **Market backdrop:** breadth is 0.28, which points to few ETFs qualifying. The credit-stress and risk-off flags are both off.
- **Latest changes:** the 31 December rebalance added names including USO, XLE and XLY to one tranche. `XLU` was sold on a trend break, two days after it was bought (-2.4%).

**Holdings against targets**
- `USO` is targeted at 0.5% (about $4.64) but not held. This is below the $5 minimum trade size, so it is expected.
- Every other position is within about $1 of its target.

## Live (simulated) results against the backtest

| | Simulator, 22 Sep to 31 Dec | Backtest, 2008 to 24 Dec 2026 |
|---|---:|---:|
| Total return | -9.5% | $1,000 to $9,098 |
| Annualized return | -30.5% | +12.4% |
| Sharpe ratio | -2.79 | 0.78 |
| Max drawdown | -14.0% | -22.0% |
| Trade cost per side | 5.0 bps | 5 bps assumed |

- **The drawdown is within backtest history**, as the worst there was -22% and the worst 12-month stretch -18.6%. Three months is too short for the annualized figures to mean much.
- **The gap is still worth watching.** The backtest shows +12.7% for 2026 as a whole, but does not break out these three months, so this is not a like-for-like comparison. Running the backtest over 22 September to 31 December would show whether the strategy itself lost this much or the live run behaved differently.
- **Largest known losses:** two `SSO` (2x S&P 500) sales cost $12.37 and $10.47, about a quarter of the total decline. `DBC` cost another $3.64.
- **Trade statistics are weak:** 73 closed lots, 22% win rate, average win $0.45 against average loss $1.75. These are FIFO lots, so one exit can count several times. The table lists only 40 of the 73.

## Anomalies and things to check

1. **Gaps in the equity curve.** There are no points for 1–2, 10–11 or 14–15 December, all normal trading days. This suggests runs were missed or failed. The workflow run history should show which.
2. **1 January run reported "stale data".** It got live prices for 0 of 37 symbols and did not trade. The market was closed for New Year's Day, so not trading was right. The log shows "10 min to close", so the simulator's clock appears not to know about holidays.
3. **Backtest figures disagree.** `STRATEGY.md` gives `guarded_growth` +13.2% a year and $10,100. The current `reports/backtest.md` gives +12.4% and $9,098. The strategy document looks out of date.
4. **Kill switch documentation is inconsistent.** The guardrails section of `STRATEGY.md` says 30%, while its preset table says 40%. The code in `config.py` applies **40%** for this preset unless an environment variable overrides it. That means a halt below about $617, based on the $1,029.15 high-water mark. The account is currently 12.0% below that mark.
5. **Track record source label.** `reports/track_record.md` says "Alpaca account history", but the run is in simulator mode without Alpaca keys.
6. **Wash sales.** 35 loss sales are flagged. This has no tax effect in the simulator, but would matter in a taxable live account.

## News layer
The 1 January reading was risk level 1 ("elevated"), which is logged only, with no vetoes. It cited the Iran conflict, oil and Treasury yields, and reports of US strikes on Cuba. I have not verified those headlines. The track record shows no overrides yet, so there is nothing to score.
