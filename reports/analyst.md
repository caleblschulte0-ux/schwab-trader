# Analyst review — week of 2026-12-05

_Covers the sim book through the last close, 2026-12-04. Top finding: the decision loop
that was stalled for two weeks in the prior review is running again — a new target set
and real trades landed on 2026-12-03. See "Anomalies checked" #1._

## What it holds, and why

Still **guarded_growth**, but the book actually turned over this week:

- **~78% in BIL (T-bills)** ($716.64 of $918.47 equity). Two things are driving this,
  per `STRATEGY.md`: (1) the **core sleeve has no pick** — `regime.core` is `null`
  because none of SPY/QQQ/EFA is currently above its 150-day average, so the whole
  core allocation defaults to T-bills rather than sitting in an index fund; and (2) the
  **credit-stress signal** (`HYG/IEF` below their 50-day average) is still active
  (`regime.credit_stress: true`), halving the risk budget on top of that. Market
  breadth is weak too (`regime.breadth: 0.379` — under 40% of the universe is
  trending up), consistent with a genuinely defensive regime rather than a glitch.
- **The leveraged core position (SSO) was closed on 2026-12-03** — it shows up in
  `track_record.md` as a closed round-trip (entered 2026-11-10, exited 2026-12-03,
  -4.50%). That's the core sleeve correctly unwinding now that no core candidate
  qualifies, exactly as the strategy prescribes.
- **~22% in an 8-name momentum rotation**: `USO, UUP, XBI, XLB, XLE, XLF, XLP, XLV` —
  oil, the dollar, biotech, materials, financials, staples, energy and healthcare.
  `DBC` (commodities) was dropped this week after breaking its 150-day average
  (flagged across all 5 staggered tranches as a "trend-break exit" in
  `signals/targets.json`), and `XLP`, `UUP`, `XLB`, `XLF` were added in the tranche-5
  rebalance. Holdings match the latest targets closely; the small gaps (XLV running
  ~0.5pt heavy after a +9.4% unrealized gain, XLE/XLB a bit off-target) are just two
  days of price drift since the 12-03 rebalance, not a reconciliation problem.
- Mean-reversion sleeve remains empty, matching the 18-year backtest (0 round-trips) —
  expected, not a flag.

## Live vs. backtest

`reports/backtest.md` (18.9 years, same preset/code path) shows +12.4% CAGR, Sharpe
0.78, a -22.0% max drawdown, and losing months 40% of the time. The live sim book is
now ~10.5 weeks old (since 2026-09-22): equity has gone $1,000 → $918.47, **-8.15%
total** (`track_record.md`), with a **-14.0%** max drawdown — inside the backtest's
range, if on the weak side for such a short stretch. Monthly returns were down three
months running (Sep -0.50%, Oct -4.12%, Nov -4.08%) before turning positive in December
(+0.37% so far). The reported -34.6% "CAGR" and -2.71 "Sharpe" are this ~10-week window
annualized — still too short a sample to mean anything on their own, and they should
not be read as a forecast.

Trade-level stats picked up two closed round-trips since the stall broke (SSO and DBC,
both closed 2026-12-03): 46 trades, 26% win rate, profit factor 0.07, expectancy
-1.81/trade, 81 fills, $4,491 traded, average cost +5.0 bps (matches the backtest's 5
bps slippage assumption), 22 wash-sale pairs (irrelevant in this sim/IRA-style context).
The win rate and expectancy are weak, but the sample is still only 46 trades over 10
weeks in a choppy, defensive-leaning stretch — not enough to judge the rotation sleeve
against its 18-year track record yet.

## Anomalies checked

1. **The multi-week stall is resolved.** `signals/state.json` now shows
   `last_decision_date` and `last_trade_date` both at **2026-12-03**, two trading
   sessions after the next-day snapshot, with `last_run_utc` 2026-12-04T21:27:57Z
   confirming the job still fires daily. `reports/today.md` for 2026-12-04 reads
   "Outside trade window (market closed) — refreshing snapshot only," but that's a
   single off-window day, not a repeat of the two-week pattern flagged previously — a
   real decision and real fills landed just one session earlier. Worth a glance next
   week to confirm it wasn't a one-off recovery.
2. **Holdings vs. targets: consistent with normal drift, not a mismatch.** Comparing
   `signals/holdings.json` to `signals/targets.json` (both dated around 2026-12-03),
   dollar weights track the targets within roughly half a point per name — fully
   explained by two days of price movement (XLV +9.4%, XBI +7.0% unrealized) since the
   last rebalance.
3. **Not halted.** No `halted` key in `signals/state.json`. Drawdown from the
   high-water mark ($1,029.15) to current equity ($918.47) is about -10.8%, well below
   the 40% kill-switch threshold for `guarded_growth`.
4. **News risk has normalized.** `signals/news_risk.json` (generated
   2026-12-04T09:00:18Z) reads `market_risk: 0` ("normal") — down from elevated/serious
   readings in prior weeks — citing AI-revenue jitters and a bank failure as
   idiosyncratic, not crisis-grade. No vetoes. `signals/alert.json` is still dated
   2026-11-20 (a SPY/QQQ selloff flag) and hasn't refreshed since; that's expected if no
   new single-day shock has met its trigger, but it's worth confirming that file updates
   on calm days too, not just on alerts.
5. **Wash sales**: 22 pairs noted in `reports/paper_ledger.md`; immaterial in this sim
   context (IRA-style, no real tax consequence).

## Bottom line

The book did what the strategy says it should in a weak, credit-stressed market: it
closed its leveraged core position, dropped a trend-broken commodity holding, and
parked the large majority of capital in T-bills. More importantly, last week's real
problem — a decision loop stuck for two weeks because the scheduled run kept landing
after the close — produced a fresh trade on 2026-12-03, so the scheduler issue appears
fixed, or at least isn't currently blocking trades. One more week of clean daily
decisions would confirm it's durable rather than a lucky catch.
