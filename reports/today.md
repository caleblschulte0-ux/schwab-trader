# Executor run — 2026-12-29 SIM

```
=== Executor | SIM | preset=guarded_growth | 2026-12-29 20:45Z ===
no ALPACA_API_KEY/SECRET: trading the built-in simulator (signals/sim_account.json) at Yahoo prices. Add Alpaca keys (SETUP.md) to trade a real paper/live account.
account: equity=$908.59 cash=$0.27 hwm=$1,029.15 managed_capital=$908.59 | 15 min to close
(data) broker bars: 37/37 symbols with >=200 bars
(data) live prices for 37/37 symbols
  strategy: tranche 2/5 momentum rebalance: +['XLE', 'XLRE', 'VNQ', 'UUP', 'XLU'] --
  strategy: defensive 64% -> ['BIL']
  momentum holdings: ['UUP', 'VNQ', 'XBI', 'XLE', 'XLP', 'XLRE', 'XLU', 'XLV', 'XLY']
  regime: breadth=0.345
  regime: risk_off=False
  regime: core=None
  regime: credit_stress=False
  regime: exposure=0.363
  regime: defensive=['BIL']
news: risk level 1 | vetoes [] | Stocks are slipping modestly on AI worries and rising yields ahead of the Fed minutes, while the Cuba strikes and Gulf tanker attacks have so far been absorbed calmly. No headline shows new, material, fund-specific or sector-wide news that warrants vetoing any holding in this cash-heavy portfolio.
targets: BIL 64%, UUP 10%, XLP 6%, XLV 6%, VNQ 4%, XLRE 4%, XBI 3%, XLE 2%, XLU 1%, XLY 1%
6 order(s):
  SELL BIL $56.98 -> filled filled_qty=0.623477 avg=91.2993
  BUY UUP $22.64 -> filled filled_qty=0.756306 avg=29.9350
  BUY XLU $12.11 -> filled filled_qty=0.277645 avg=43.6168
  BUY VNQ $11.90 -> filled filled_qty=0.122141 avg=97.4287
  BUY XLRE $10.43 -> filled filled_qty=0.232344 avg=44.8903
  BUY XLE skipped: out of cash ($0.01 left)
execution cost today: +5.0 bps vs decision prices over 5 fills (backtest assumes 5)
done: equity=$908.53 cash=$0.12 positions=['BIL', 'UUP', 'VNQ', 'XBI', 'XLE', 'XLP', 'XLRE', 'XLU', 'XLV', 'XLY'] max drift vs target=$7.15
```
