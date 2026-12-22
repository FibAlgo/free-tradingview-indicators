# FibAlgo Free TradingView Indicators (Open-Source Pine Script v6)

Eight open-source indicators and one library in Pine Script v6, published by [FibAlgo](https://www.tradingview.com/u/FibAlgo/) on TradingView under the MPL-2.0 license. If a script here and its TradingView version ever differ, the TradingView version is the current one.

Educational tools. Not financial advice. Several of them compute on closed bars only; read each script's header and TradingView description for exact behaviour.

## Scripts

| Script | What it does | TradingView |
|---|---|---|
| [Risk & Reward Guardrail](indicators/risk-reward-guardrail.pine) | Hypothetical daily loss budget and position-size calculator with a closed-bar ATR risk ladder. No buy/sell signals. | [Open](https://www.tradingview.com/script/5EVLqeu6-FibAlgo-Risk-Reward-Guardrail/) |
| [Wyckoff Nine Tests](indicators/wyckoff-nine-tests.pine) | Scores Wyckoff's nine buying and nine selling tests on the chart, with a dashboard and alerts. | [Open](https://www.tradingview.com/script/fsuwwORA-FibAlgo-Wyckoff-Nine-Tests/) |
| [Closed-Candle Fib Zone Lite](indicators/closed-candle-fib-zone-lite.pine) | Draws Fibonacci levels on the latest confirmed swing and classifies each closed candle as Inside or Beyond. Nothing is evaluated on the forming bar. | [Open](https://www.tradingview.com/script/NgUIOUIH-FibAlgo-Closed-Candle-Fib-Zone-Lite/) |
| [Previous Day and Week High-Low Outcome Record](indicators/previous-day-week-high-low-outcome-record.pine) | Records what happened at the previous day and week high/low (Swept or Broke), judged by the period close. | [Open](https://www.tradingview.com/script/FYIHt6Ta-Previous-Day-and-Week-High-Low-Outcome-Record-FibAlgo/) |
| [Measured Move & Fibonacci Extension Zones](indicators/measured-move-fibonacci-extension-zones.pine) | Projects where leg C-D may land from three confirmed pivots A-B-C (AB=CD and Fibonacci extension rulers). | [Open](https://www.tradingview.com/script/Ehi8E9aQ-Measured-Move-Fibonacci-Extension-Zones-FibAlgo/) |
| [Wyckoff Cause and Effect Count](indicators/wyckoff-cause-and-effect-count.pine) | Finds finished trading ranges and turns a range's Wyckoff point-and-figure count into one target band, from a near target to a far target. | [Open](https://www.tradingview.com/script/XnzWnj5H-Wyckoff-Cause-and-Effect-Count-FibAlgo/) |
| [ICT Session Killzones & Sweep Outcome Record](indicators/ict-session-killzones-sweep-outcome-record.pine) | Draws Asia, London and New York killzones with their high and low. Counts how often London swept Asia's high or low and New York swept London's and, when only one side was swept, how often the session closed back inside the range. Needs a 1-hour or lower chart. Closed bars only; no buy/sell signals. | [Open](https://www.tradingview.com/script/vfbJz2cM-ICT-Session-Killzones-Sweep-Outcome-Record-FibAlgo/) |
| [Event Stats: Up-Rate After Events vs Base Rate](indicators/event-stats-up-rate.pine) | Descriptive history table counting how often a chosen chart event occurred and what price did `h` bars later (in ATR units, with Wilson 95% interval and Welch-style band) vs an all-bars baseline. The open bar is included, so the newest figures can change until it closes. Not a signal or forecast. | [Open](https://www.tradingview.com/script/XTglp3NU-Event-Stats-Up-Rate-After-Events-vs-Base-Rate-History-Only/) |
| [ClosedBarFib (library)](libraries/closedbarfib.pine) | Pure helper functions for closed-bar Fibonacci work: level price, retracement ratio, Inside/Beyond zone, alternating-pivot swing update. | [Open](https://www.tradingview.com/script/q6l3c7Mr-ClosedBarFib/) |

## Use a script

1. Open the TradingView link above and add it to your chart, or
2. Open the `.pine` file here, copy it into the TradingView Pine Editor, and click **Add to chart**.

## Free browser tools

Calculators on fibalgo.com that pair with these indicators. They are free and need no account.

| Tool | What it works out |
|---|---|
| [Position Size Calculator](https://fibalgo.com/tools/position-size-calculator) | Lots and units for your balance, risk and stop loss. USD accounts only. |
| [Gold Lot Size & Pip Calculator (XAUUSD)](https://fibalgo.com/tools/gold-lot-size-calculator) | Gold lots from your stop distance, or the pip value of a lot size you already have. USD accounts only. |
| [Risk/Reward Calculator](https://fibalgo.com/tools/risk-reward-calculator) | Expected R per trade, break-even win rate and losing streaks. |
| [Fibonacci Retracement Calculator](https://fibalgo.com/tools/fibonacci-retracement-calculator) | Retracement levels and extension targets from a swing high and low. |
| [Prop Firm Drawdown Calculator](https://fibalgo.com/tools/prop-firm-drawdown-calculator) | Daily loss and maximum drawdown limits in dollars, and how many full-risk losses fit inside them. |
| [Trading Sessions & Killzones](https://fibalgo.com/tools/trading-sessions-killzones) | Trading sessions and ICT killzones in your local time, and which ones are open now. |

The gold calculator is in English. The other five are also in German, Spanish, French, Italian, Polish, Romanian, Turkish, Arabic, Vietnamese and Indonesian.

To put the position size or risk/reward calculator on your own website, open it and use its **Embed** button. The embedded versions are in English, German, Polish, Spanish, French, Italian and Arabic.

- Free FibAlgo account, to open our 35 free indicators from the library: https://fibalgo.com/signup?plan=basic&utm_source=github&utm_medium=referral&utm_campaign=readme&utm_content=free-tradingview-indicators
- How to check FibAlgo before you pay, and the refund terms: https://fibalgo.com/trust

## License

[Mozilla Public License 2.0](LICENSE). Copyright FibAlgo.

## Contributing

Issues with a script (bug, wrong label, unclear description) are welcome. Please include the symbol, timeframe and a screenshot.
