# Executor run — 2026-12-30 SIM

```
=== Executor | SIM | preset=guarded_growth | 2026-12-30 20:12Z ===
no ALPACA_API_KEY/SECRET: trading the built-in simulator (signals/sim_account.json) at Yahoo prices. Add Alpaca keys (SETUP.md) to trade a real paper/live account.
account: equity=$906.10 cash=$0.12 hwm=$1,029.15 managed_capital=$906.10 | 47 min to close
(data) broker bars: 37/37 symbols with >=200 bars
(data) live prices for 37/37 symbols
  strategy: tranche 1/5 momentum trend-break exit: ['XBI']
  strategy: tranche 2/5 momentum trend-break exit: ['XBI']
  strategy: tranche 3/5 momentum trend-break exit: ['XBI']
  strategy: tranche 4/5 momentum trend-break exit: ['XBI']
  strategy: tranche 5/5 momentum trend-break exit: ['XBI']
  strategy: defensive 70% -> ['BIL']
  momentum holdings: ['UUP', 'VNQ', 'XLE', 'XLP', 'XLRE', 'XLU', 'XLV', 'XLY']
  regime: breadth=0.276
  regime: risk_off=False
  regime: core=None
  regime: credit_stress=False
  regime: exposure=0.3
  regime: defensive=['BIL']
news: risk level 1 | vetoes [] | The main news is hawkish Fed minutes and high Treasury yields, which matter for VNQ, XLRE, XBI and XLU but follow an already-announced December hike and do not justify a veto. Oil headlines conflict (inventory-driven drop versus renewed Hormuz trouble), and nothing shows a concrete new fund- or sector-specific event for any holding.
targets: BIL 70%, UUP 9%, XLP 5%, XLV 5%, XLRE 4%, VNQ 4%, XLE 1%, XLU 1%, XLY 1%
6 order(s):
  CLOSE XBI $28.70 -> filled filled_qty=0.189176 avg=151.6540
  SELL UUP $9.42 -> filled filled_qty=0.314367 avg=29.9350
  SELL XLP $9.07 -> filled filled_qty=0.102766 avg=88.1709
  SELL XLV $8.64 -> filled filled_qty=0.047856 avg=180.3598
  BUY BIL $54.90 -> filled filled_qty=0.600619 avg=91.4057
  BUY XLE skipped: out of cash ($0.90 left)
execution cost today: +5.0 bps vs decision prices over 5 fills (backtest assumes 5)
done: equity=$906.04 cash=$1.01 positions=['BIL', 'UUP', 'VNQ', 'XLE', 'XLP', 'XLRE', 'XLU', 'XLV', 'XLY'] max drift vs target=$6.08
```
