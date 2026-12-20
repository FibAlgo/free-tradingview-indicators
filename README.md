# FibAlgo Free TradingView Indicators (Open-Source Pine Script v6)

Open-source Pine Script v6 indicators and a library published by [FibAlgo](https://www.tradingview.com/u/FibAlgo/) on TradingView. Source is MPL-2.0. Each script is the same code as the open-source script on TradingView.

Educational tools. Not financial advice. Several of them compute on closed bars only; read each script's header and TradingView description for exact behaviour.

## Scripts

| Script | What it does | TradingView |
|---|---|---|
| [Risk & Reward Guardrail](indicators/risk-reward-guardrail.pine) | Hypothetical daily loss budget and position-size calculator with a closed-bar ATR risk ladder. No buy/sell signals. | [Open](https://www.tradingview.com/script/5EVLqeu6-FibAlgo-Risk-Reward-Guardrail/) |
| [Wyckoff Nine Tests](indicators/wyckoff-nine-tests.pine) | Scores Wyckoff's nine buying and nine selling tests on the chart, with a dashboard and alerts. | [Open](https://www.tradingview.com/script/fsuwwORA-FibAlgo-Wyckoff-Nine-Tests/) |
| [Closed-Candle Fib Zone Lite](indicators/closed-candle-fib-zone-lite.pine) | Draws Fibonacci levels on the latest confirmed swing and classifies each closed candle as Inside or Beyond. Nothing is evaluated on the forming bar. | [Open](https://www.tradingview.com/script/NgUIOUIH-FibAlgo-Closed-Candle-Fib-Zone-Lite/) |
| [Previous Day and Week High-Low Outcome Record](indicators/previous-day-week-high-low-outcome-record.pine) | Records what happened at the previous day and week high/low (Swept or Broke), judged by the period close. | [Open](https://www.tradingview.com/script/FYIHt6Ta-Previous-Day-and-Week-High-Low-Outcome-Record-FibAlgo/) |
| [Measured Move & Fibonacci Extension Zones](indicators/measured-move-fibonacci-extension-zones.pine) | Projects where leg C-D may land from three confirmed pivots A-B-C (AB=CD and Fibonacci extension rulers). | [Open](https://www.tradingview.com/script/Ehi8E9aQ-Measured-Move-Fibonacci-Extension-Zones-FibAlgo/) |
| [Wyckoff Cause and Effect Count](indicators/wyckoff-cause-and-effect-count.pine) | Finds finished trading ranges and sizes the Wyckoff point-and-figure cause into near and far target bands. | [Open](https://www.tradingview.com/script/XnzWnj5H-Wyckoff-Cause-and-Effect-Count-FibAlgo/) |
| [ICT Session Killzones & Sweep Outcome Record](indicators/ict-session-killzones-sweep-outcome-record.pine) | Draws Asia, London and New York killzones with their high and low, then counts whether a swept window high/low closed back inside the range or beyond it. Closed bars only; no buy/sell signals. | [Open](https://www.tradingview.com/script/vfbJz2cM-ICT-Session-Killzones-Sweep-Outcome-Record-FibAlgo/) |
| [Event Stats: Up-Rate After Events vs Base Rate](indicators/event-stats-up-rate.pine) | Descriptive history table counting how often a chosen chart event occurred and what price did `h` bars later (in ATR units, with Wilson 95% interval and Welch-style band) vs an all-bars baseline. Closed bars only; not a signal or forecast. | [Open](https://www.tradingview.com/script/XTglp3NU-Event-Stats-Up-Rate-After-Events-vs-Base-Rate-History-Only/) |
| [ClosedBarFib (library)](libraries/closedbarfib.pine) | Pure helper functions for closed-bar Fibonacci work: level price, retracement ratio, Inside/Beyond zone, alternating-pivot swing update. | [Open](https://www.tradingview.com/script/q6l3c7Mr-ClosedBarFib/) |

## Use a script

1. Open the TradingView link above and add it to your chart, or
2. Open the `.pine` file here, copy it into the TradingView Pine Editor, and click **Add to chart**.

## Free browser tools

Calculators on fibalgo.com that pair with these indicators:

| Tool | Link |
|---|---|
| Position Size Calculator | https://fibalgo.com/tools/position-size-calculator |
| Risk/Reward Calculator | https://fibalgo.com/tools/risk-reward-calculator |
| Fibonacci Retracement Calculator | https://fibalgo.com/tools/fibonacci-retracement-calculator |
| Prop Firm Drawdown Calculator | https://fibalgo.com/tools/prop-firm-drawdown-calculator |
| Trading Sessions & Killzones | https://fibalgo.com/tools/trading-sessions-killzones |

All 5 calculators are available in **11 languages** (`66` localized calculator & hub pages, free, no login, cross-origin `<iframe>` embeddable): [EN](https://fibalgo.com/tools) · [DE](https://fibalgo.com/de/tools) · [ES](https://fibalgo.com/es/tools) · [FR](https://fibalgo.com/fr/tools) · [IT](https://fibalgo.com/it/tools) · [PL](https://fibalgo.com/pl/tools) · [RO](https://fibalgo.com/ro/tools) · [TR](https://fibalgo.com/tr/tools) · [AR](https://fibalgo.com/ar/tools) · [VI](https://fibalgo.com/vi/tools) · [ID](https://fibalgo.com/id/tools).

- Free FibAlgo account (Basic plan): https://fibalgo.com/signup?plan=basic&utm_source=github&utm_medium=referral&utm_campaign=kayit100_2026w52&utm_content=free-tradingview-indicators-readme
- Independent verification & refund policy: https://fibalgo.com/trust

## License

[Mozilla Public License 2.0](LICENSE). Copyright FibAlgo.

## Contributing

Issues with a script (bug, wrong label, unclear description) are welcome. Please include the symbol, timeframe and a screenshot.
