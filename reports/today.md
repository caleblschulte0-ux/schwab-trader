# Executor run — 2026-12-03 SIM

```
=== Executor | SIM | preset=guarded_growth | 2026-12-03 15:52Z ===
no ALPACA_API_KEY/SECRET: trading the built-in simulator (signals/sim_account.json) at Yahoo prices. Add Alpaca keys (SETUP.md) to trade a real paper/live account.
account: equity=$917.15 cash=$0.03 hwm=$1,029.15 managed_capital=$917.15 | 307 min to close
(data) broker bars: 37/37 symbols with >=200 bars
(data) live prices for 37/37 symbols
  strategy: tranche 1/5 momentum trend-break exit: ['DBC']
  strategy: tranche 2/5 momentum trend-break exit: ['DBC']
  strategy: tranche 3/5 momentum trend-break exit: ['DBC']
  strategy: tranche 4/5 momentum trend-break exit: ['DBC']
  strategy: tranche 5/5 momentum rebalance: +['XLP', 'UUP', 'XLB', 'XLF'] -['DBC']
  strategy: credit stress (HYG/IEF below 50d avg): risk exposure x0.50
  strategy: defensive 78% -> ['BIL']
  momentum holdings: ['USO', 'UUP', 'XBI', 'XLB', 'XLE', 'XLF', 'XLP', 'XLV']
  regime: breadth=0.379
  regime: risk_off=False
  regime: core=None
  regime: credit_stress=True
  regime: exposure=0.219
  regime: defensive=['BIL']
news: risk level 1 | vetoes [] | The main items are a Fed rate hike this week, the United Fidelity Bank failure from apartment-loan losses, and Middle East tensions around Hormuz. Oil is easing on rising US inventories, and none of this looks large or new enough to justify vetoes.
targets: BIL 78%, XLP 4%, XLB 4%, XLV 3%, XLF 3%, XLE 3%, UUP 2%, XBI 2%, USO 2%
6 order(s):
  CLOSE SSO $222.17 -> filled filled_qty=3.508662 avg=63.2883
  CLOSE DBC $33.36 -> filled filled_qty=1.112757 avg=29.9670
  BUY BIL $224.67 -> filled filled_qty=2.456599 avg=91.4557
  BUY UUP $18.30 -> filled filled_qty=0.609492 avg=30.0250
  BUY XLP $11.94 -> filled filled_qty=0.130834 avg=91.2606
  BUY XLF skipped: out of cash ($0.01 left)
execution cost today: +5.0 bps vs decision prices over 5 fills (backtest assumes 5)
done: equity=$916.89 cash=$0.52 positions=['BIL', 'USO', 'UUP', 'XBI', 'XLB', 'XLE', 'XLF', 'XLP', 'XLV'] max drift vs target=$5.24
```
