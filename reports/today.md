# Executor run — 2026-12-24 SIM

```
=== Executor | SIM | preset=guarded_growth | 2026-12-24 19:29Z ===
no ALPACA_API_KEY/SECRET: trading the built-in simulator (signals/sim_account.json) at Yahoo prices. Add Alpaca keys (SETUP.md) to trade a real paper/live account.
account: equity=$908.55 cash=$8.49 hwm=$1,029.15 managed_capital=$908.55 | 90 min to close
(data) broker bars: 37/37 symbols with >=200 bars
(data) live prices for 37/37 symbols
  strategy: tranche 3/5 momentum trend-break exit: ['USO']
  strategy: tranche 4/5 momentum trend-break exit: ['USO']
  strategy: defensive 70% -> ['BIL']
  momentum holdings: ['UUP', 'VNQ', 'XBI', 'XLE', 'XLP', 'XLRE', 'XLV', 'XLY']
  regime: breadth=0.345
  regime: risk_off=False
  regime: core=None
  regime: credit_stress=False
  regime: exposure=0.3
  regime: defensive=['BIL']
news: risk level 0 | vetoes [] | No fresh, material shock for this portfolio: stocks rose in a holiday-shortened session on the US-China trade truce extension, and oil eased as Middle East supply concerns faded. The South Pars attack headline (114) conflicts with the rest of today's oil coverage and looks like old or recirculated news, while Fed criticism and sticky inflation are already widely known.
targets: BIL 70%, UUP 8%, XLP 6%, XLV 6%, XBI 3%, VNQ 3%, XLRE 3%, XLY 1%, XLE 1%
9 order(s):
  SELL BIL $124.34 -> filled filled_qty=1.360905 avg=91.2743
  BUY UUP $32.80 -> filled filled_qty=1.104569 avg=29.6948
  BUY XLP $25.78 -> filled filled_qty=0.289486 avg=89.0545
  BUY XLV $25.27 -> filled filled_qty=0.139174 avg=181.5707
  BUY XBI $12.75 -> filled filled_qty=0.081097 avg=157.2186
  BUY XLRE $10.64 -> filled filled_qty=0.235437 avg=45.1926
  BUY VNQ $10.64 -> filled filled_qty=0.108473 avg=98.0890
  BUY XLY $7.96 -> filled filled_qty=0.066852 avg=119.0695
  BUY XLE $6.59 -> filled filled_qty=0.106100 avg=62.1110
execution cost today: +5.0 bps vs decision prices over 9 fills (backtest assumes 5)
done: equity=$908.42 cash=$0.27 positions=['BIL', 'UUP', 'VNQ', 'XBI', 'XLE', 'XLP', 'XLRE', 'XLV', 'XLY'] max drift vs target=$0.36
```
