# Executor run — 2026-12-18 SIM

```
=== Executor | SIM | preset=guarded_growth | 2026-12-18 18:04Z ===
no ALPACA_API_KEY/SECRET: trading the built-in simulator (signals/sim_account.json) at Yahoo prices. Add Alpaca keys (SETUP.md) to trade a real paper/live account.
account: equity=$911.06 cash=$0.20 hwm=$1,029.15 managed_capital=$911.06 | 176 min to close
(data) broker bars: 37/37 symbols with >=200 bars
(data) live prices for 37/37 symbols
  strategy: tranche 4/5 momentum rebalance: +['USO', 'UUP', 'XLRE', 'VNQ', 'XLY'] --
  strategy: credit stress (HYG/IEF below 50d avg): risk exposure x0.50
  strategy: defensive 87% -> ['BIL']
  momentum holdings: ['USO', 'UUP', 'VNQ', 'XBI', 'XLP', 'XLRE', 'XLV', 'XLY']
  regime: breadth=0.276
  regime: risk_off=False
  regime: core=None
  regime: credit_stress=True
  regime: exposure=0.131
  regime: defensive=['BIL']
news: risk level 0 | vetoes [] | News is dominated by a volatile but recovering equity market, Micron-driven AI jitters, hawkish Fed commentary, and oil near $90 on ongoing Middle East tanker attacks, none of which is a fresh crisis-grade shock. No headline points to a concrete new event directly hitting XLP, XLV, XBI, or UUP, so no action is warranted.
targets: BIL 87%, XLP 3%, UUP 3%, XLV 3%, XBI 2%, VNQ 1%, XLRE 1%, XLY 0%, USO 0%
5 order(s):
  SELL BIL $22.32 -> filled filled_qty=0.243606 avg=91.5316
  SELL XLV $6.75 -> filled filled_qty=0.037822 avg=178.2908
  BUY UUP $16.02 -> filled filled_qty=0.526364 avg=30.4352
  BUY VNQ $5.71 -> filled filled_qty=0.059112 avg=96.5969
  BUY XLRE $5.66 -> filled filled_qty=0.126828 avg=44.6273
execution cost today: +5.0 bps vs decision prices over 5 fills (backtest assumes 5)
done: equity=$911.03 cash=$1.85 positions=['BIL', 'UUP', 'VNQ', 'XBI', 'XLP', 'XLRE', 'XLV'] max drift vs target=$2.16
```
