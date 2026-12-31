# Executor run — 2026-12-31 SIM

```
=== Executor | SIM | preset=guarded_growth | 2026-12-31 20:30Z ===
no ALPACA_API_KEY/SECRET: trading the built-in simulator (signals/sim_account.json) at Yahoo prices. Add Alpaca keys (SETUP.md) to trade a real paper/live account.
account: equity=$905.18 cash=$1.01 hwm=$1,029.15 managed_capital=$905.18 | 30 min to close
(data) broker bars: 37/37 symbols with >=200 bars
(data) live prices for 37/37 symbols
  strategy: tranche 1/5 momentum rebalance: +['USO', 'XLE', 'UUP', 'XLRE', 'VNQ', 'XLY'] --
  strategy: tranche 2/5 momentum trend-break exit: ['XLU']
  strategy: defensive 64% -> ['BIL']
  momentum holdings: ['USO', 'UUP', 'VNQ', 'XLE', 'XLP', 'XLRE', 'XLV', 'XLY']
  regime: breadth=0.276
  regime: risk_off=False
  regime: core=None
  regime: credit_stress=False
  regime: exposure=0.363
  regime: defensive=['BIL']
news: risk level 1 | vetoes [] | The main risk is an oil and rate shock if strikes on Iran resume, though the portfolio is already mostly in T-bills and dollar exposure. No headline shows fresh, material, fund-specific damage that justifies vetoing any holding.
targets: BIL 64%, UUP 12%, XLP 5%, XLV 5%, XLRE 5%, VNQ 5%, XLE 2%, XLY 2%, USO 1%
7 order(s):
  SELL BIL $57.53 -> filled filled_qty=0.629048 avg=91.3643
  CLOSE XLU $11.82 -> filled filled_qty=0.277645 avg=42.5588
  BUY UUP $24.72 -> filled filled_qty=0.820579 avg=30.1251
  BUY XLE $13.51 -> filled filled_qty=0.215586 avg=62.6663
  BUY XLRE $11.01 -> filled filled_qty=0.251848 avg=43.7168
  BUY VNQ $9.50 -> filled filled_qty=0.100145 avg=94.8624
  BUY XLY $8.00 -> filled filled_qty=0.068395 avg=116.9685
execution cost today: +5.0 bps vs decision prices over 7 fills (backtest assumes 5)
done: equity=$905.11 cash=$3.56 positions=['BIL', 'UUP', 'VNQ', 'XLE', 'XLP', 'XLRE', 'XLV', 'XLY'] max drift vs target=$0.83
```
