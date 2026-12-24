# FibAlgo Free TradingView Indicators (Open-Source Pine Script v6)

**English** · [Español](README.es.md) · [Português](README.pt-BR.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md)

Eight free, open-source TradingView indicators and one library in Pine Script v6, published by [FibAlgo](https://www.tradingview.com/u/FibAlgo/) on TradingView under the MPL-2.0 license. If a script here and its TradingView version ever differ, the TradingView version is the current one.

Educational tools. Not financial advice. Several of them compute on closed bars only; read each script's header and TradingView description for exact behaviour.

## Scripts

<table>
<tr>
<td width='50%' valign='top'>
<a href='https://www.tradingview.com/script/5EVLqeu6-FibAlgo-Risk-Reward-Guardrail/'><img src='https://fibalgo.com/images/showcase/v2/risk-reward-guardrail-card-960.webp' alt='Risk and Reward Guardrail on a chart: a reference price, a stop loss at -1R and take-profit levels at 1R, 2R and 3R' width='100%'></a>
<p><b>Risk &amp; Reward Guardrail</b><br>Position size and risk/reward calculator. Shows your size in lots, contracts or units, and draws a stop loss at -1R and take-profit levels at 1R, 2R and 3R from the previous candle's close. The stop distance comes from the ATR, or you enter your own. A table adds your daily loss budget. It does not read your real trades or give buy or sell signals. If your account or symbol is not in US dollars, enter the exchange rates in the settings.</p>
<p><a href='https://www.tradingview.com/script/5EVLqeu6-FibAlgo-Risk-Reward-Guardrail/'>Open on TradingView</a> · <a href='indicators/risk-reward-guardrail.pine'>Code</a></p>
</td>
<td width='50%' valign='top'>
<a href='https://www.tradingview.com/script/fsuwwORA-FibAlgo-Wyckoff-Nine-Tests/'><img src='https://fibalgo.com/images/showcase/v2/wyckoff-nine-tests-card-960.webp' alt='Wyckoff Nine Tests on a chart: a table with nine buying and nine selling tests, and a selling climax marked on the candles' width='100%'></a>
<p><b>Wyckoff Nine Tests</b><br>Scores Wyckoff's nine buying and nine selling tests on the chart, with a dashboard and alerts.</p>
<p><a href='https://www.tradingview.com/script/fsuwwORA-FibAlgo-Wyckoff-Nine-Tests/'>Open on TradingView</a> · <a href='indicators/wyckoff-nine-tests.pine'>Code</a></p>
</td>
</tr>
<tr>
<td width='50%' valign='top'>
<a href='https://www.tradingview.com/script/NgUIOUIH-FibAlgo-Closed-Candle-Fib-Zone-Lite/'><img src='https://fibalgo.com/images/showcase/v2/closed-candle-fib-zone-lite-card-960.webp' alt='Closed-Candle Fib Zone Lite on a chart: Fibonacci levels on the latest swing, with Inside and Beyond candles' width='100%'></a>
<p><b>Closed-Candle Fib Zone Lite</b><br>Draws Fibonacci levels on the latest confirmed swing and marks each closed candle as Inside, or as Beyond when it closes past the start of the swing.</p>
<p><a href='https://www.tradingview.com/script/NgUIOUIH-FibAlgo-Closed-Candle-Fib-Zone-Lite/'>Open on TradingView</a> · <a href='indicators/closed-candle-fib-zone-lite.pine'>Code</a></p>
</td>
<td width='50%' valign='top'>
<a href='https://www.tradingview.com/script/FYIHt6Ta-Previous-Day-and-Week-High-Low-Outcome-Record-FibAlgo/'><img src='https://fibalgo.com/images/showcase/v2/previous-day-and-week-high-low-outcome-record-card-960.webp' alt='Previous Day and Week High-Low Outcome Record on a chart: one day high marked as swept, one day low marked as broke' width='100%'></a>
<p><b>Previous Day and Week High-Low Outcome Record</b><br>Records whether price swept or broke the previous day's and week's high and low, judged by the close of that day or week.</p>
<p><a href='https://www.tradingview.com/script/FYIHt6Ta-Previous-Day-and-Week-High-Low-Outcome-Record-FibAlgo/'>Open on TradingView</a> · <a href='indicators/previous-day-week-high-low-outcome-record.pine'>Code</a></p>
</td>
</tr>
<tr>
<td width='50%' valign='top'>
<a href='https://www.tradingview.com/script/Ehi8E9aQ-Measured-Move-Fibonacci-Extension-Zones-FibAlgo/'><img src='https://fibalgo.com/images/showcase/v2/measured-move-fibonacci-extension-zones-card-960.webp' alt='Measured Move and Fibonacci Extension Zones on a chart: swing points A, B and C and an AB=CD zone above price' width='100%'></a>
<p><b>Measured Move &amp; Fibonacci Extension Zones</b><br>From three confirmed swing points, shades a zone only where the AB=CD move and a Fibonacci extension meet at an older swing. Otherwise it draws one AB=CD line. These are measurements, not forecasts.</p>
<p><a href='https://www.tradingview.com/script/Ehi8E9aQ-Measured-Move-Fibonacci-Extension-Zones-FibAlgo/'>Open on TradingView</a> · <a href='indicators/measured-move-fibonacci-extension-zones.pine'>Code</a></p>
</td>
<td width='50%' valign='top'>
<a href='https://www.tradingview.com/script/XnzWnj5H-Wyckoff-Cause-and-Effect-Count-FibAlgo/'><img src='https://fibalgo.com/images/showcase/v2/wyckoff-cause-and-effect-count-card-960.webp' alt='Wyckoff Cause and Effect Count on a chart: a trading range labelled Cause and a target band labelled Effect' width='100%'></a>
<p><b>Wyckoff Cause and Effect Count</b><br>Finds finished trading ranges and turns a range's point-and-figure count into one target band, from a near target to a far target.</p>
<p><a href='https://www.tradingview.com/script/XnzWnj5H-Wyckoff-Cause-and-Effect-Count-FibAlgo/'>Open on TradingView</a> · <a href='indicators/wyckoff-cause-and-effect-count.pine'>Code</a></p>
</td>
</tr>
</table>

Charts by TradingView

### More scripts

- **ICT Session Killzones & Sweep Outcome Record** ([Open on TradingView](https://www.tradingview.com/script/vfbJz2cM-ICT-Session-Killzones-Sweep-Outcome-Record-FibAlgo/) · [Code](indicators/ict-session-killzones-sweep-outcome-record.pine)): Draws Asia, London and New York killzones with their high and low. Counts how often London swept Asia's high or low and New York swept London's and, when only one side was swept, how often the session closed back inside the range. Needs a 1-hour or lower chart. Closed bars only; no buy/sell signals.
- **Event Stats: Up-Rate After Events vs Base Rate** ([Open on TradingView](https://www.tradingview.com/script/XTglp3NU-Event-Stats-Up-Rate-After-Events-vs-Base-Rate-History-Only/) · [Code](indicators/event-stats-up-rate.pine)): Descriptive history table counting how often a chosen chart event occurred and what price did `h` bars later (in ATR units, with Wilson 95% interval and Welch-style band) vs an all-bars baseline. The open bar is included, so the newest figures can change until it closes. Not a signal or forecast.
- **ClosedBarFib**, library ([Open on TradingView](https://www.tradingview.com/script/q6l3c7Mr-ClosedBarFib/) · [Code](libraries/closedbarfib.pine)): Pure helper functions for closed-bar Fibonacci work: level price, retracement ratio, Inside/Beyond zone, alternating-pivot swing update.

## Use a script

1. Open the TradingView link above and add it to your chart, or
2. Open the `.pine` file here, copy it into the TradingView Pine Editor, and click **Add to chart**.

## More free indicators and tools

**29 more free indicators, closed source:** market structure, order blocks, fair value gaps, liquidity sweeps, Wyckoff phases and others. A [free FibAlgo account](https://fibalgo.com/signup?plan=basic&utm_source=github&utm_medium=referral&utm_campaign=readme&utm_content=free-tradingview-indicators) opens them from [our library](https://fibalgo.com/library?utm_source=github&utm_medium=referral&utm_campaign=readme).

**Calculators in your browser, no account needed:**

| Tool | What it works out |
|---|---|
| [Position Size Calculator](https://fibalgo.com/tools/position-size-calculator) | Lots and units for your balance, risk and stop loss. USD accounts only. |
| [Gold Lot Size & Pip Calculator (XAUUSD)](https://fibalgo.com/tools/gold-lot-size-calculator) | Gold lots from your balance, risk and stop distance, or the pip value of a lot size you already have. 29 account currencies. |
| [Pip Value Calculator](https://fibalgo.com/tools/pip-value-calculator) | What one pip is worth at your lot size, for 28 forex pairs and 29 account currencies. |
| [Risk/Reward Calculator](https://fibalgo.com/tools/risk-reward-calculator) | Expected R per trade, break-even win rate and losing streaks. |
| [Fibonacci Retracement Calculator](https://fibalgo.com/tools/fibonacci-retracement-calculator) | Retracement levels and extension targets from a swing high and low. |
| [Prop Firm Drawdown Calculator](https://fibalgo.com/tools/prop-firm-drawdown-calculator) | Daily loss and maximum drawdown limits in dollars, and how many full-risk losses fit inside them. |
| [Trading Sessions & Killzones](https://fibalgo.com/tools/trading-sessions-killzones) | Trading sessions and ICT killzones in your local time, and which ones are open now. |
| [COT Report](https://fibalgo.com/tools/cot-report) | Net positions and the 52-week COT index for 40 futures markets, from the CFTC's twice-weekly report. Data and Python code: [cot-index](https://github.com/FibAlgo/cot-index). |

The position size, risk/reward, Fibonacci, drawdown and session tools are also in German, Spanish, French, Italian, Polish, Romanian, Turkish, Arabic, Vietnamese and Indonesian. The position size calculator is also in Chinese. To put the position size or risk/reward calculator on your own website, open it and use its **Embed** button.

**Python:** [technical-analysis-vs-coin-flip](https://github.com/FibAlgo/technical-analysis-vs-coin-flip) counts how often RSI, MACD, candlestick and chart patterns were right on exchange rates since 1974, next to a coin flip. You can test your own rule with it.

How to check FibAlgo before you pay for anything, and the refund terms: https://fibalgo.com/trust

## License

[Mozilla Public License 2.0](LICENSE). Copyright FibAlgo.

## Contributing

Issues with a script (bug, wrong label, unclear description) are welcome. Please include the symbol, timeframe and a screenshot.

If a script is useful to you, a star helps other traders find it.
