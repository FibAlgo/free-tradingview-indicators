# FibAlgo Free TradingView Indicators (Open-Source Pine Script v6)

**English** · [Español](README.es.md) · [Português](README.pt-BR.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md)

Eight free, open-source TradingView indicators and one library in Pine Script v6, published by [FibAlgo](https://www.tradingview.com/u/FibAlgo/) on TradingView under the MPL-2.0 license.

**Four indicators show their own control group.** Previous Day and Week uses a coin flip, Measured Move a random zone, Wyckoff Cause and Effect a target the same distance in the opposite direction, and Event Stats the average of all candles. We also sell paid indicators; everything here is free.

Educational tools, not financial advice. If a script here and its TradingView version ever differ, the TradingView version is the current one.

## Scripts

### ICT Session Killzones & Sweep Outcome Record

On **173 of 232 trading days** on this 15-minute gold chart, London swept only one side of Asia’s range. At 05:00 New York time, when the London killzone ended, price was back inside on **38% of those 173 days**.

[![Asia, London and New York killzones on a 15-minute gold chart, with a table of sweep outcomes](assets/ict-killzones-xauusd-15m.png)](https://www.tradingview.com/script/vfbJz2cM-ICT-Session-Killzones-Sweep-Outcome-Record-FibAlgo/)

The table counts those closes on your chart. It also compares New York with London. Use a 1-hour chart or lower. Closed bars only; not a trading signal.

[Open on TradingView](https://www.tradingview.com/script/vfbJz2cM-ICT-Session-Killzones-Sweep-Outcome-Record-FibAlgo/) · [Code](indicators/ict-session-killzones-sweep-outcome-record.pine)

**Is the killzone special, or would other hours do the same?** A 1-hour chart loads more history, so we counted there: gold, EURUSD and GBPUSD, about 1,030 trading days each, up to December 24, 2026. Then we moved the Asia, London and New York windows together to three other times of the day. The table shows how often the second window ended with price back inside the first window’s range after sweeping just one side of it.

| Asia > London, 1-hour chart | Gold | EURUSD | GBPUSD |
|---|---:|---:|---:|
| **New York: killzone hours** | **38%** (805) | **36%** (745) | **28%** (712) |
| Los Angeles: 3 hours later | 39% (819) | 28% (878) | 32% (863) |
| Dubai: 8 or 9 hours earlier | 48% (507) | 42% (459) | 46% (467) |
| Tokyo: 13 or 14 hours earlier | 38% (616) | 37% (649) | 35% (675) |

**In none of the three markets did price come back inside most often in the killzone.** London > NY gave the same answer: 32%, 35% and 35% in the killzone, 24% to 45% at the other hours. “Asia > London” means London swept Asia’s range. The number in brackets is how many of these sweeps we counted. These are not win rates. The cities change the clock, not the market. The shift depends on daylight saving time in New York.

**Try it:** open a 1-hour chart and change “Time zone for all windows” from `America/New_York` to `America/Los_Angeles`, `Asia/Dubai` or `Asia/Tokyo`. Then look at the table on your chart: row “Asia > London”, column “One side, closed back in”. The free plan loads about 210 trading days on a 1-hour chart and about 55 on a 15-minute chart, so your numbers will differ from ours. Markets also move less at some hours. This is a quick check, not proof. Is it more than luck? [Test it on your own chart](https://github.com/FibAlgo/smart-money-concepts-backtest#london-sweeps-asia-does-price-come-back).

### Previous Day and Week High-Low Outcome Record

Price goes past yesterday’s high or low. When the day ends, is it back inside or still beyond? The panel counts both on your chart. It does the same for last week’s high and low at the end of the week.

On 15-minute gold (OANDA), from June 1, 2025 to December 24, 2026, price went above the previous day’s high 203 times. **On 100 of those 203 days it closed back below.** Flip a coin 203 times and you usually get 88 to 115 heads.

<a href='https://www.tradingview.com/script/FYIHt6Ta-Previous-Day-and-Week-High-Low-Outcome-Record-FibAlgo/'><img src='assets/previous-day-high-gold-coin-flip.png' alt='Gold (OANDA), 15-minute chart, daily closes, 399 trading days from 1 June 2025 to 24 December 2026. Gold went above the previous day’s high 203 times and closed back at or below it on 100 of those days. A fair coin usually gives 88 to 115 heads in 203 flips. While gold rose from 3,303 to 5,021: 46 of 116, coin 48 to 68. While gold fell from 5,015 to 3,626: 54 of 87, coin 35 to 52. Which period you are in is only clear afterwards, so this is not a signal.' width='720'></a>

The two halves lean opposite ways. While gold rose from 3,303 to 5,021, 46 of 116 closed back below; a coin gives 48 to 68. While it fell from 5,015 to 3,626, it was 54 of 87; a coin gives 35 to 52. You only know which period you were in afterwards, so this is not a signal.

With yesterday’s low and last week’s high and low added, price closed back inside **234 of 469 times**, almost exactly half. Back inside means back below a high, back above a low, or exactly on the line. The panel doesn’t reach back this far in one go, so we read it twice: once with data up to March 13, 2026 and once up to December 24, 2026. That is 399 trading days in all.

<p><a href='https://www.tradingview.com/script/FYIHt6Ta-Previous-Day-and-Week-High-Low-Outcome-Record-FibAlgo/'>Open on TradingView</a> · <a href='indicators/previous-day-week-high-low-outcome-record.pine'>Code</a></p>

<table>
<tr>
<td width='50%' valign='top'>
<a href='https://www.tradingview.com/script/Ehi8E9aQ-Measured-Move-Fibonacci-Extension-Zones-FibAlgo/'><img src='https://fibalgo.com/images/showcase/v2/measured-move-fibonacci-extension-zones-card-960.webp' alt='Measured Move and Fibonacci Extension Zones on a chart: swing points A, B and C and an AB=CD zone above price' width='100%'></a>
<p><b>Measured Move &amp; Fibonacci Extension Zones</b><br>Draws a zone where an AB=CD move and a Fibonacci extension give the same price and the market has turned there before. Where they don’t meet, it draws one AB=CD line. For each zone it also follows a random one: same width, same side of price. The text on the chart shows how often price turned at both. If the two numbers are close, the zones did no better than chance on that chart. These are measurements, not forecasts.</p>
<p>On 15-minute gold through December 24, 2026, price reached 25 of the last 50 zones and turned at 11 of them (44%). It turned at 7 of the 22 random zones it reached (32%). That’s a small sample. Set “Figures” to “Full table” and “Zones counted” to 500 to include all 187 zones on this chart: <b>46% vs 45%</b>. The free plan loads fewer candles, so expect roughly 45 zones, and both numbers will jump around more. We count a turn if price moves one ATR back from the close of the candle that touched the zone before it goes one ATR further. A close beyond the far edge is not a turn.</p>
<p><a href='https://www.tradingview.com/script/Ehi8E9aQ-Measured-Move-Fibonacci-Extension-Zones-FibAlgo/'>Open on TradingView</a> · <a href='indicators/measured-move-fibonacci-extension-zones.pine'>Code</a></p>
</td>
<td width='50%' valign='top'>
<a href='https://www.tradingview.com/script/XnzWnj5H-Wyckoff-Cause-and-Effect-Count-FibAlgo/'><img src='https://fibalgo.com/images/showcase/v2/wyckoff-cause-and-effect-count-card-960.webp' alt='Wyckoff Cause and Effect Count on a chart: a trading range labelled Cause and a target band labelled Effect' width='100%'></a>
<p><b>Wyckoff Cause and Effect Count</b><br>Measures a finished trading range with Wyckoff’s point-and-figure count and draws the target band it gives. It also follows a second target, the same distance the other way. The panel shows how often price reached each.</p>
<p>On 15-minute gold through December 24, 2026, price reached the projected target after 61 of 119 ranges and the opposite target after 68. It could reach both. In the 77 cases where it reached just one, the split was <b>35 projected vs 42 opposite</b>. The panel says “gap could be chance”.</p>
<p><a href='https://www.tradingview.com/script/XnzWnj5H-Wyckoff-Cause-and-Effect-Count-FibAlgo/'>Open on TradingView</a> · <a href='indicators/wyckoff-cause-and-effect-count.pine'>Code</a></p>
</td>
</tr>
<tr>
<td width='50%' valign='top'>
<a href='https://www.tradingview.com/script/fsuwwORA-FibAlgo-Wyckoff-Nine-Tests/'><img src='https://fibalgo.com/images/showcase/v2/wyckoff-nine-tests-card-960.webp' alt='Wyckoff Nine Tests on a chart: a table with nine buying and nine selling tests, and a selling climax marked on the candles' width='100%'></a>
<p><b>Wyckoff Nine Tests</b><br>Scores Wyckoff's nine buying and nine selling tests on the chart, with a dashboard and alerts.</p>
<p><a href='https://www.tradingview.com/script/fsuwwORA-FibAlgo-Wyckoff-Nine-Tests/'>Open on TradingView</a> · <a href='indicators/wyckoff-nine-tests.pine'>Code</a></p>
</td>
<td width='50%' valign='top'>
<a href='https://www.tradingview.com/script/NgUIOUIH-FibAlgo-Closed-Candle-Fib-Zone-Lite/'><img src='https://fibalgo.com/images/showcase/v2/closed-candle-fib-zone-lite-card-960.webp' alt='Closed-Candle Fib Zone Lite on a chart: Fibonacci levels on the latest swing, with Inside and Beyond candles' width='100%'></a>
<p><b>Closed-Candle Fib Zone Lite</b><br>Draws Fibonacci levels on the latest confirmed swing and marks each closed candle as Inside, or as Beyond when it closes past the start of the swing.</p>
<p><a href='https://www.tradingview.com/script/NgUIOUIH-FibAlgo-Closed-Candle-Fib-Zone-Lite/'>Open on TradingView</a> · <a href='indicators/closed-candle-fib-zone-lite.pine'>Code</a></p>
</td>
</tr>
<tr>
<td width='50%' valign='top'>
<a href='https://www.tradingview.com/script/5EVLqeu6-FibAlgo-Risk-Reward-Guardrail/'><img src='https://fibalgo.com/images/showcase/v2/risk-reward-guardrail-card-960.webp' alt='Risk and Reward Guardrail on a chart: a reference price, a stop loss at -1R and take-profit levels at 1R, 2R and 3R' width='100%'></a>
<p><b>Risk &amp; Reward Guardrail</b><br><strong>On USDJPY the default rate gives the wrong lot size. Set the manual quote-to-USD rate to the USD value of one yen.</strong> Position size and risk/reward calculator. Shows your size in lots, contracts or units, and draws a stop loss at -1R and take-profit levels at 1R, 2R and 3R from the previous candle's close. The stop distance comes from the ATR, or you enter your own. A table adds your daily loss budget. It does not read your real trades or give buy or sell signals. If your account or symbol is not in US dollars, enter the exchange rates in the settings.</p>
<p><a href='https://www.tradingview.com/script/5EVLqeu6-FibAlgo-Risk-Reward-Guardrail/'>Open on TradingView</a> · <a href='indicators/risk-reward-guardrail.pine'>Code</a></p>
</td>
</tr>
</table>

Charts by TradingView

### More scripts

- **Event Stats: Up-Rate After Events vs Base Rate** ([Open on TradingView](https://www.tradingview.com/script/XTglp3NU-Event-Stats-Up-Rate-After-Events-vs-Base-Rate-History-Only/) · [Code](indicators/event-stats-up-rate.pine)): Pick one of three events, for example RSI crossing back above 30. The table shows what price did `h` bars later, next to the average of all candles, and says when the difference could be luck. The open bar is included, so the newest figures can change until it closes. Not a signal or forecast.

  On 15-minute gold through December 24, 2026, ten candles after RSI crossed back above 30, price was higher in 42% of 237 cases, compared with 48% for all candles. The **average move** was down 0.40 ATR, compared with a drop of 0.08 ATR for all candles. The panel flags the difference in average moves, not the percentage, as outside the 95% range. The other two events didn’t stand out. With three tries, one flag can still be luck.

- **ClosedBarFib**, library ([Open on TradingView](https://www.tradingview.com/script/q6l3c7Mr-ClosedBarFib/) · [Code](libraries/closedbarfib.pine)): Pure helper functions for closed-bar Fibonacci work: level price, retracement ratio, Inside/Beyond zone, alternating-pivot swing update.

## Use a script

1. Open the TradingView link above and add it to your chart, or
2. Open the `.pine` file here, copy it into the TradingView Pine Editor, and click **Add to chart**.

## More free indicators and tools

**29 more free indicators, closed source.** A [free FibAlgo account](https://fibalgo.com/signup?plan=basic&utm_source=github&utm_medium=referral&utm_campaign=readme&utm_content=free-tradingview-indicators) opens them from [our library](https://fibalgo.com/library?utm_source=github&utm_medium=referral&utm_campaign=readme). Six of them:

<table>
<tr>
<td width='33%' valign='top'>
<a href='https://fibalgo.com/library/ict-killzones-sessions?utm_source=github&utm_medium=referral&utm_campaign=readme&utm_content=ict-killzones-sessions'><img src='https://fibalgo.com/images/showcase/v2/ict-killzones-sessions-card-960.webp' alt='ICT Killzones and Sessions on a chart: boxes around the Asian, London and New York morning killzones' width='100%'></a>
<p><a href='https://fibalgo.com/library/ict-killzones-sessions?utm_source=github&utm_medium=referral&utm_campaign=readme&utm_content=ict-killzones-sessions'><b>ICT Killzones &amp; Sessions</b></a><br>Boxes the ICT killzones in New York time: Asian 20:00–00:00, London 02:00–05:00, NY AM 08:30–11:00 and NY PM 13:30–16:00.</p>
</td>
<td width='33%' valign='top'>
<a href='https://fibalgo.com/library/ict-midnight-open?utm_source=github&utm_medium=referral&utm_campaign=readme&utm_content=ict-midnight-open'><img src='https://fibalgo.com/images/showcase/v2/ict-midnight-open-card-960.webp' alt='ICT Midnight Open and True Day on a chart: the Midnight Open line at 00:00 and the Globex Open line at 18:00' width='100%'></a>
<p><a href='https://fibalgo.com/library/ict-midnight-open?utm_source=github&utm_medium=referral&utm_campaign=readme&utm_content=ict-midnight-open'><b>ICT Midnight Open &amp; True Day</b></a><br>Marks the Midnight Open at 00:00 New York time, usually called the True Day Open in ICT, and the 18:00 Globex Open.</p>
</td>
<td width='33%' valign='top'>
<a href='https://fibalgo.com/library/ict-liquidity-levels?utm_source=github&utm_medium=referral&utm_campaign=readme&utm_content=ict-liquidity-levels'><img src='https://fibalgo.com/images/showcase/v2/ict-liquidity-levels-card-960.webp' alt='ICT Liquidity Levels on a chart: a buyside line, a sellside line and two equal lows' width='100%'></a>
<p><a href='https://fibalgo.com/library/ict-liquidity-levels?utm_source=github&utm_medium=referral&utm_campaign=readme&utm_content=ict-liquidity-levels'><b>ICT Liquidity Levels</b></a><br>Maps buy side and sell side liquidity, equal highs and lows, and liquidity sweeps, also from higher timeframes.</p>
</td>
</tr>
<tr>
<td width='33%' valign='top'>
<a href='https://fibalgo.com/library/ict-order-blocks?utm_source=github&utm_medium=referral&utm_campaign=readme&utm_content=ict-order-blocks'><img src='https://fibalgo.com/images/showcase/v2/ict-order-blocks-card-960.webp' alt='ICT Order Blocks on a chart: a bearish order block, and a broken one that became a breaker block' width='100%'></a>
<p><a href='https://fibalgo.com/library/ict-order-blocks?utm_source=github&utm_medium=referral&utm_campaign=readme&utm_content=ict-order-blocks'><b>ICT Order Blocks</b></a><br>Detects order blocks, turns failed ones into breaker blocks, tracks mitigation and rates the strength of each block.</p>
</td>
<td width='33%' valign='top'>
<a href='https://fibalgo.com/library/ict-market-structure?utm_source=github&utm_medium=referral&utm_campaign=readme&utm_content=ict-market-structure'><img src='https://fibalgo.com/images/showcase/v2/ict-market-structure-card-960.webp' alt='ICT Market Structure on a chart: CHoCH, MSS and BOS lines, with swing points marked LL, HL and HH' width='100%'></a>
<p><a href='https://fibalgo.com/library/ict-market-structure?utm_source=github&utm_medium=referral&utm_campaign=readme&utm_content=ict-market-structure'><b>ICT Market Structure</b></a><br>Marks break of structure (BOS), change of character (CHoCH) and market structure shift (MSS), with HH, HL, LH and LL swings.</p>
</td>
<td width='33%' valign='top'>
<a href='https://fibalgo.com/library/wyckoff-vsa?utm_source=github&utm_medium=referral&utm_campaign=readme&utm_content=wyckoff-vsa'><img src='https://fibalgo.com/images/showcase/v2/wyckoff-vsa-card-960.webp' alt='Wyckoff Volume Spread Analysis on a chart: bars marked as Supply, Demand and No Demand, with their volume' width='100%'></a>
<p><a href='https://fibalgo.com/library/wyckoff-vsa?utm_source=github&utm_medium=referral&utm_campaign=readme&utm_content=wyckoff-vsa'><b>Wyckoff Volume Spread Analysis</b></a><br>Weighs volume (effort) against spread (result) and labels demand, supply, no demand and no supply bars.</p>
</td>
</tr>
</table>

Charts by TradingView. The other 23 cover fair value gaps, opening gaps, Wyckoff accumulation and more.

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

**More open-source code from us:**

- [position-size-calculator](https://github.com/FibAlgo/position-size-calculator): how many lots fit your risk in gold, forex, bitcoin and indices. One HTML file that works offline, with a Python version.
- [prop-firm-simulator](https://github.com/FibAlgo/prop-firm-simulator): your odds of passing 44 prop firm challenges, side by side, in one Python file.
- [smart-money-concepts-backtest](https://github.com/FibAlgo/smart-money-concepts-backtest): compare order blocks, liquidity sweeps, breakers and OTE with a coin flip on your TradingView or MetaTrader 5 CSV. For SMT divergence, use two charts.
- [technical-analysis-vs-coin-flip](https://github.com/FibAlgo/technical-analysis-vs-coin-flip): how often RSI, MACD, candlestick and chart patterns were right on exchange rates since 1974, next to a coin flip. You can test your own rule with it.
- [tradingview-telegram-alerts](https://github.com/FibAlgo/tradingview-telegram-alerts): your TradingView alerts as Telegram messages, without a server. Ready JSON to paste, or one Cloudflare Worker.
- [pine-script-update-check](https://github.com/FibAlgo/pine-script-update-check): what an update of your Pine Script resets in your users' settings, measured on TradingView, with a Python checker.

How to check FibAlgo before you pay for anything, and the refund terms: https://fibalgo.com/trust

## License

[Mozilla Public License 2.0](LICENSE). Copyright FibAlgo.

## Contributing

Issues with a script (bug, wrong label, unclear description) are welcome. Please include the symbol, timeframe and a screenshot.

If a script is useful to you, a star helps other traders find it.
