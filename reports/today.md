# Executor run — 2026-12-23 SIM

```
=== Executor | SIM | preset=guarded_growth | 2026-12-23 19:33Z ===
no ALPACA_API_KEY/SECRET: trading the built-in simulator (signals/sim_account.json) at Yahoo prices. Add Alpaca keys (SETUP.md) to trade a real paper/live account.
account: equity=$907.43 cash=$1.85 hwm=$1,029.15 managed_capital=$907.43 | 86 min to close
(data) broker bars: 37/37 symbols with >=200 bars
(data) live prices for 37/37 symbols
  strategy: tranche 3/5 momentum rebalance: +['USO', 'XLE', 'XLRE', 'VNQ', 'UUP'] --
  strategy: credit stress (HYG/IEF below 50d avg): risk exposure x0.50
  strategy: defensive 84% -> ['BIL']
  momentum holdings: ['USO', 'UUP', 'VNQ', 'XBI', 'XLE', 'XLP', 'XLRE', 'XLV', 'XLY']
  regime: breadth=0.379
  regime: risk_off=False
  regime: core=None
  regime: credit_stress=True
  regime: exposure=0.163
  regime: defensive=['BIL']
news: risk level 1 | vetoes [] | Hot PCE inflation (3.8%), a 10-year yield above 5% and expected rate hikes matter for VNQ, XLRE and XBI, but stocks are steady and this looks largely priced, while oil is falling as Iran strike fears ease. No portfolio ETF has concrete, new, fund-specific news that justifies a veto.
targets: BIL 84%, UUP 4%, XLP 3%, XLV 3%, XBI 2%, VNQ 1%, XLRE 1%, USO 1%, XLY 0%, XLE 0%
4 order(s):
  SELL BIL $28.95 -> filled filled_qty=0.316998 avg=91.2344
  BUY UUP $8.18 -> filled filled_qty=0.274774 avg=29.7699
  BUY XLRE $7.06 -> filled filled_qty=0.158323 avg=44.5923
  BUY VNQ $7.04 -> filled filled_qty=0.072732 avg=96.7934
execution cost today: +5.0 bps vs decision prices over 4 fills (backtest assumes 5)
done: equity=$907.41 cash=$8.49 positions=['BIL', 'UUP', 'VNQ', 'XBI', 'XLP', 'XLRE', 'XLV'] max drift vs target=$2.19
```
