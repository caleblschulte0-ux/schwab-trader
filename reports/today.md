# Executor run — 2026-12-17 SIM

```
=== Executor | SIM | preset=guarded_growth | 2026-12-17 18:22Z ===
no ALPACA_API_KEY/SECRET: trading the built-in simulator (signals/sim_account.json) at Yahoo prices. Add Alpaca keys (SETUP.md) to trade a real paper/live account.
account: equity=$910.42 cash=$0.52 hwm=$1,029.15 managed_capital=$910.42 | 157 min to close
(data) broker bars: 37/37 symbols with >=200 bars
(data) live prices for 37/37 symbols
  strategy: tranche 1/5 momentum trend-break exit: ['USO', 'XLE', 'XLB', 'XLF']
  strategy: tranche 2/5 momentum trend-break exit: ['USO', 'XLE', 'XLB', 'XLF']
  strategy: tranche 3/5 momentum trend-break exit: ['USO', 'XLE', 'XLB', 'XLF']
  strategy: tranche 4/5 momentum trend-break exit: ['USO', 'XLE', 'XLB']
  strategy: tranche 5/5 momentum trend-break exit: ['USO', 'XLE', 'XLB', 'XLF']
  strategy: credit stress (HYG/IEF below 50d avg): risk exposure x0.50
  strategy: defensive 90% -> ['BIL']
  momentum holdings: ['UUP', 'XBI', 'XLP', 'XLV']
  regime: breadth=0.207
  regime: risk_off=False
  regime: core=None
  regime: credit_stress=True
  regime: exposure=0.1
  regime: defensive=['BIL']
news: risk level 1 | vetoes [] | Tanker attacks in the Gulf and Iran's threats against US energy facilities are lifting oil, which helps XLE and USO but raises volatility. Bank stocks are under heavy pressure (XLF), but the news is not clearly new or crisis-grade, and tech is driving a broad rally.
targets: BIL 90%, XLP 4%, XLV 3%, XBI 2%, UUP 1%
6 order(s):
  CLOSE XLB $27.70 -> filled filled_qty=0.572467 avg=48.3558
  CLOSE XLE $27.53 -> filled filled_qty=0.469940 avg=58.5457
  CLOSE XLF $21.28 -> filled filled_qty=0.392690 avg=54.1579
  CLOSE USO $13.82 -> filled filled_qty=0.101323 avg=136.2818
  SELL UUP $5.50 -> filled filled_qty=0.180920 avg=30.3698
  BUY BIL $96.09 -> filled filled_qty=1.049123 avg=91.5908
execution cost today: +5.0 bps vs decision prices over 6 fills (backtest assumes 5)
done: equity=$910.33 cash=$0.20 positions=['BIL', 'UUP', 'XBI', 'XLP', 'XLV'] max drift vs target=$5.87
```
