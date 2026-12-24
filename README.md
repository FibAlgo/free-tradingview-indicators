# FibAlgo Free TradingView Indicators (Open-Source Pine Script v6)

**English** · [Español](README.es.md) · [Português](README.pt-BR.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md)

Free, open-source TradingView indicators and a library in Pine Script v6, published by [FibAlgo](https://www.tradingview.com/u/FibAlgo/) on TradingView under the MPL-2.0 license.

**Four SMC indicators with open code:** ICT Order Blocks, Fair Value Gaps, Liquidity Levels and Market Structure. We tested the idea behind each one on real exchange rates, next to made-up markets where a coin decides every move. Order blocks, fair value gaps and liquidity sweeps did no better than the coin. Breaks of structure did, on weekly dollar rates since 1974, but most of that lead comes from before 1999.

**Four other indicators show their own control group.** Previous Day and Week uses a coin flip, Measured Move a random zone, Wyckoff Cause and Effect a target the same distance in the opposite direction, and Event Stats the average of all candles.

**Everything in this repository is free, no FibAlgo account needed.** We also have **more free indicators**, killzones, Silver Bullet and Wyckoff accumulation among them. Their code is closed, and they open from [the indicator library on our website](https://fibalgo.com/library?utm_source=github&utm_medium=referral&utm_campaign=readme&utm_content=readme-top) with a [free account](https://fibalgo.com/signup?plan=basic&utm_source=github&utm_medium=referral&utm_campaign=readme&utm_content=readme-top): an email address and a 6-digit code, no password. We sell paid indicators too.

Educational tools, not financial advice.

## Scripts

### ICT Session Killzones & Sweep Outcome Record

On a 1-hour gold chart with 1,027 trading days, London swept only one side of Asia’s range **805 times**. At 05:00 New York time, when the London killzone ended, price was back inside in **38%** of those cases. The same windows, moved to three other times of the day, gave 39%, 38% and 48%.

<a href='https://www.tradingview.com/script/vfbJz2cM-ICT-Session-Killzones-Sweep-Outcome-Record-FibAlgo/'><img src='assets/killzone-or-just-the-clock.webp' alt='Silent film, 25 seconds: is it the killzone, or just the clock? On a 1-hour gold chart, London sweeps the high of Asia’s range and price is back inside at 05:00 New York time. That happened in 38% of 805 one-sided sweeps. The same boxes at three other times of the day: 39%, 38% and 48%. On gold, EURUSD and GBPUSD, the killzone never had the highest share. The last seconds show the one setting to change on your own chart. This is not a win rate.' width='800'></a>

25 seconds, no sound. Share it if you like: [the film as MP4](https://github.com/FibAlgo/free-tradingview-indicators/raw/media/killzone-or-just-the-clock.mp4) or [all three markets in one picture](assets/killzone-three-markets-gold-eurusd-gbpusd.png).

The indicator counts this on your chart and shows the result in a table. It also compares New York with London. Use a 1-hour chart or lower. Closed bars only; not a trading signal.

[Open on TradingView](https://www.tradingview.com/script/vfbJz2cM-ICT-Session-Killzones-Sweep-Outcome-Record-FibAlgo/) · [Code](indicators/ict-session-killzones-sweep-outcome-record.pine)

**Is the killzone special, or would other hours do the same?** We counted on OANDA’s 1-hour charts of gold (`OANDA:XAUUSD`), EURUSD and GBPUSD, about 1,030 trading days each, up to December 24, 2026. Then we set the indicator to three other time zones and counted again. That moves the Asia, London and New York windows together to another time of the day: 02:00–05:00 in Tokyo is 12:00–15:00 in New York. The windows keep their names. After London swept only one side of Asia’s range, this is how often price was back inside when the London window ended:

| Time zone setting | London window, New York winter time | Gold | EURUSD | GBPUSD |
|---|---|---:|---:|---:|
| `America/New_York` | **02:00–05:00, the killzone** | **38%** of 805 | **36%** of 745 | **28%** of 712 |
| `America/Los_Angeles` | 05:00–08:00 | 39% of 819 | 28% of 878 | 32% of 863 |
| `Asia/Tokyo` | 12:00–15:00 | 38% of 616 | 37% of 649 | 35% of 675 |
| `Asia/Dubai` | 17:00–20:00 | 48% of 507 | 42% of 459 | 46% of 467 |

**The killzone wasn’t on top in any of the three markets.** The indicator’s “London > NY” row, where New York swept only one side of London’s range, gave the same answer: 32% on gold, 35% on EURUSD and 35% on GBPUSD in the killzone, 24% to 45% at the other times. These are not win rates, in either direction: the count says where price closed, not how far it went. The last row of the table above isn’t a better killzone either. 17:00–20:00 is the quiet time right after the daily close, and gold doesn’t trade from 17:00 to 18:00, so in winter that window holds only two 1-hour candles.

**Try it:** add the indicator to a 1-hour chart, open its settings and type a time zone from the table above into “Time zone for all windows”, exactly as it is written there. That changes the clock, not the market. For each time zone, look at the indicator’s own table: row “Asia > London” (London swept Asia’s range), column “One side, closed back in”. Tokyo and Dubai have no daylight saving time, so in the New York summer their windows fall an hour later: 13:00–16:00 and 18:00–21:00. The free plan loads about 210 trading days on a 1-hour chart and about 55 on a 15-minute chart, so your numbers will differ from ours. This is a quick check, not proof.

**Is your percentage more than luck?** [Test it on your own candles in your browser](https://fibalgo.github.io/smart-money-concepts-backtest/), nothing to install. The page counts how often price closes back inside Asia’s range when London sweeps only one side of it: first on your candles, then on made-up markets where only luck decides. You need a CSV with candles of 1 hour or less: MetaTrader 5 exports one for free, TradingView on the Plus plan or higher, and the page shows how. With a MetaTrader file, also choose its time zone on the page; until you do, the killzone results don’t appear. No file yet? The made-up chart there shows what a result looks like. Your file stays on your device.

### ICT Order Blocks

An order block is the last candle against the move before a strong one. This indicator draws a box at the height of that candle’s body, without the wicks, and gives it up to five stars. If a later candle closes beyond the far side of the box, it turns into a breaker block. The stars and the percentage under them rate the strong candle: its size, how little wick it has, whether it left a fair value gap and whether its volume was high. **80% is a score, not an 80% chance that the block holds.**

<a href='https://www.tradingview.com/script/TTeQ7rTf-FibAlgo-ICT-Order-Blocks/'><img src='https://fibalgo.com/images/showcase/v2/ict-order-blocks-card-960.webp' alt='ICT Order Blocks on a chart: a bearish order block, and a broken one that became a breaker block' width='720'></a>

[Open on TradingView](https://www.tradingview.com/script/TTeQ7rTf-FibAlgo-ICT-Order-Blocks/) · [Code](indicators/ict-order-blocks.pine)

**When do you see the box? Only once the strong candle has closed.** Strong means that its body is larger than the average candle range (ATR, 14 candles). It also has to close beyond the order block. The box starts at the order block itself, one to ten candles further back. So on past candles it looks as if the box had been there all along, but at the time nobody could see it. The stars are final when the next candle closes. Until then a + follows them: they may still go up, but not down. A wick into the box counts as a touch, a close beyond the far side (below a bullish block) as a break. The code never looks ahead: each step uses only candles that have already closed, and no other timeframes. **Don’t judge the blocks by the past chart:** it shows ten boxes at most. Older ones disappear, and so does a breaker block once a candle closes through it. The order blocks you still see are the ones that haven’t been broken yet; the counts below include the broken ones.

<a href='https://www.tradingview.com/script/TTeQ7rTf-FibAlgo-ICT-Order-Blocks/'><img src='assets/order-block-when-you-see-the-box.png' alt='When do you first see an order block on the chart? Gold, 1 hour, 13 November 2026. The box starts at the order block, but it is only drawn four candles later, when the strong candle has closed. The part in between is filled in afterwards. The stars are final one candle later: three stars and a plus became four stars. By default, the box can start 1 to 10 candles back. Stars are a score out of 5, not odds.' width='720'></a>

A real example on a 1-hour gold chart (OANDA). The blue candle opened at 01:00 UTC on November 13, 2026. White candles rose, gray ones fell. This block didn’t last: a later candle closed below it, and the box turned into a breaker block. That part isn’t in the picture.

**Do order blocks hold more often than other zones? These two counts show no clear difference.** Trading Edge Journal counted 11,282 order blocks on 5-minute S&P 500 futures (ES): 69.1% held at the first touch, against 68.8% of random zones of the same height. Held means that price moved one block height away before a candle closed beyond the far side. We used another rule, on weekly exchange rates since 1974: price came back to order blocks 2,461 times, and in 30.4% of the cases it made a new high before it fell through the block (bearish blocks: the other way round). Made-up markets where only luck decides give 27.9% to 31.3%. Neither count uses this indicator’s exact rules, and none of these numbers is a win rate. Compare each one only with its own control group. [More counts, most of them by other people](https://github.com/FibAlgo/smart-money-concepts-backtest/blob/main/WHO-TESTED-ICT.md) · [Test order blocks on your own chart](https://fibalgo.github.io/smart-money-concepts-backtest/)

**Do the stars tell you which blocks hold?** Not that we could measure. We applied this indicator’s rules to weekly candles of seven dollar exchange rates (Federal Reserve, the oldest since 1974). After price came back to a bullish block, how often did it make a new high before it fell below the block? Bearish blocks are counted in mirror image.

| Stars | Cases | New high came first | Luck alone usually gives |
|---|---:|---:|---:|
| 4 or 5 | 1,517 | 13.2% | 11.2% to 14.9% |
| 1 to 3 | 118 | 15.3% | 7.5% to 19.4% |
| Difference | | −2.1 points | −6.8 to +5.8 points |

“Usually” means in 95 of 100 made-up markets where a coin decides every move. **These aren’t win rates:** the old high is far away and the other side of the block is close. Fewer stars aren’t better either: on European Central Bank rates since 1999 the difference pointed the other way, also within luck.

**What this count can’t tell you:** a difference of a few points could still hide in it. The rates carry no volume, so that part of the stars isn’t tested. Blocks that price touched before their stars were final are left out, among them 428 of the 557 with 1 to 3 stars. Gold, stocks and intraday charts aren’t covered. Don’t compare these numbers with the 30.4% above, because the rules differ. You can repeat this count with [order_block_stars.py](https://github.com/FibAlgo/smart-money-concepts-backtest/blob/main/order_block_stars.py).

**Why does TradingView show the source as protected?** TradingView doesn’t let us change that once a script is published. The code here is the same as in version 3 there, letter for letter.

**The next three are open too:** [Fair Value Gaps](#ict-fair-value-gaps) · [Liquidity Levels](#ict-liquidity-levels) · [Market Structure](#ict-market-structure)

### ICT Fair Value Gaps

When price moves fast, the wicks of the first and the third candle don’t meet. The indicator draws a box over that gap: BISI for a bullish one, SIBI for a bearish one, with a dashed line through the middle (CE). The box fades once price reaches the middle. When a candle closes beyond its far side, it turns into an inversion gap (IFVG).

<a href='https://www.tradingview.com/script/SoBOPZzT-FibAlgo-ICT-Fair-Value-Gaps/'><img src='https://fibalgo.com/images/showcase/v2/ict-fair-value-gaps-card-960.webp' alt='ICT Fair Value Gaps on a chart: a bearish gap above price and a bullish gap below it' width='720'></a>

[Open on TradingView](https://www.tradingview.com/script/SoBOPZzT-FibAlgo-ICT-Fair-Value-Gaps/) · [Code](indicators/ict-fair-value-gaps.pine)

**When is a box final?** It appears when the third candle closes. Because it starts at the first candle, on past charts it looks two candles older than it was. After that its top and bottom stay where they are, and nothing in the code uses a later candle. **But don’t judge the gaps by the past chart.** Only the newest 20 boxes of each type stay, and an IFVG goes once a candle closes back through it. Its new color covers the whole box, so it looks as if it had been an IFVG from the start.

<a href='https://www.tradingview.com/script/SoBOPZzT-FibAlgo-ICT-Fair-Value-Gaps/'><img src='assets/fair-value-gap-when-you-see-the-box.png' alt='When do you first see a fair value gap on the chart? Gold, 1 hour, 13 November 2026. The box starts at the first of three candles, but it is only drawn when the third one has closed, two candles later. The part in between is added afterwards. Three candles later price touched the dashed line in the middle of the box, and the box faded.' width='720'></a>

A real example on a 1-hour gold chart (OANDA). The blue candle opened at 02:00 UTC on November 13, 2026. White candles rose, gray ones fell. This gap didn’t hold: eight candles after the box appeared, a candle closed below it, and it turned into an IFVG. That part isn’t in the picture.

**Do gaps get filled more often than by luck?** Not in our count. On seven US dollar exchange rates, the oldest since 1974, 79.2% of 7,998 weekly gaps were filled completely within a year. On made-up markets where only luck decides, it’s 80.5% to 84.5%. Only the years before 1999 fell short: on a second set of rates that starts in 1999, 83.0% were filled, and luck gives 79.8% to 84.8%. Filled means that price touched the far side of the gap; the indicator waits for a candle to close beyond it. 79.2% isn’t the chance that a trade works: it only says how often price came back. The count doesn’t cover gold, stocks or intraday charts. [How we counted](https://github.com/FibAlgo/smart-money-concepts-backtest#what-exactly-is-counted) · [Who else has tested it](https://github.com/FibAlgo/smart-money-concepts-backtest/blob/main/WHO-TESTED-ICT.md#fair-value-gaps)

TradingView shows the source as protected; the code here is the same as version 3 there.

### ICT Liquidity Levels

Stop orders often sit just above old highs and just below old lows. The indicator draws a line at each of them: BSL at a swing high, SSL at a swing low, EQH and EQL where two of them are almost at the same price. If a wick passes the line and the candle closes back, that is a sweep: the line turns gray and gets an ×. If a candle closes beyond the line, the line disappears. On charts below 1 hour you also see the levels of the 1-hour chart.

<a href='https://www.tradingview.com/script/Ian8gdjt-FibAlgo-ICT-Liquidity-Levels/'><img src='https://fibalgo.com/images/showcase/v2/ict-liquidity-levels-card-960.webp' alt='ICT Liquidity Levels on a chart: a buyside line, a sellside line and two equal lows' width='720'></a>

[Open on TradingView](https://www.tradingview.com/script/Ian8gdjt-FibAlgo-ICT-Liquidity-Levels/) · [Code](indicators/ict-liquidity-levels.pine)

**When is a line final?** A swing high needs five lower highs on each side, so its line appears five candles after the high, although it starts at the high. For the levels of the 1-hour chart these are 1-hour candles: on a 5-minute chart, such a line appears more than five hours after the high. A sweep is marked when its candle has closed. **Don’t judge the levels by the past chart:** the lines that price closed beyond are gone, and only 20 stay on each side, plus 10 from the 1-hour chart. In the code you will find `lookahead_on`, which can let a script see the future. Here it is used together with `[1]`, so it only reads higher-timeframe candles that have already closed.

<a href='https://www.tradingview.com/script/Ian8gdjt-FibAlgo-ICT-Liquidity-Levels/'><img src='assets/liquidity-level-when-you-see-the-line.png' alt='When do you first see a liquidity line on the chart? Gold, 1 hour, 12 November 2026. The line starts right on the low, but it is only drawn five candles later: by default a low needs five higher candles on each side. The dashed part is added afterwards. Scroll back and the line seems to call the bottom. It didn’t.' width='720'></a>

A real example on a 1-hour gold chart (OANDA). The blue candle opened at 20:00 UTC on November 12, 2026. White candles rose, gray ones fell. The low didn’t hold: 31 candles after the line appeared, a candle closed below it, and the line disappeared. That part isn’t in the picture.

**Does price turn after a sweep?** Not more often than by luck, as far as we could measure. We counted sweeps by the same rule on weekly candles of nine US dollar exchange rates, the oldest since 1974. Four weeks later, price had turned in 47.1% of 502 cases. On made-up markets where only luck decides, it’s 45.1% to 54.8%. This is not a win rate: it only compares two closes. The count doesn’t cover gold, stocks or intraday charts. [How we counted](https://github.com/FibAlgo/smart-money-concepts-backtest#what-exactly-is-counted) · [Who else has tested it](https://github.com/FibAlgo/smart-money-concepts-backtest/blob/main/WHO-TESTED-ICT.md#liquidity-sweeps)

TradingView shows the source as protected; the code here is the same as version 2 there.

### ICT Market Structure

The indicator marks the candle that closes beyond the last swing high or low. In the direction of the trend that is a BOS (break of structure). The first close against the trend is a CHoCH (change of character) in the small structure and an MSS (market structure shift) in the large one. Dashed lines belong to small swings with 5 candles on each side, solid lines to large swings with 15. HH, HL, LH and LL name the large swings. Two thin dotted lines show the large swing high and low that haven’t been broken yet, and the background has the color of the large trend.

<a href='https://www.tradingview.com/script/alJwRVBI-FibAlgo-ICT-Market-Structure/'><img src='https://fibalgo.com/images/showcase/v2/ict-market-structure-card-960.webp' alt='ICT Market Structure on a chart: CHoCH, MSS and BOS lines, with swing points marked LL, HL and HH' width='720'></a>

[Open on TradingView](https://www.tradingview.com/script/alJwRVBI-FibAlgo-ICT-Market-Structure/) · [Code](indicators/ict-market-structure.pine)

**When is it final?** A swing is only known 5 or 15 candles later, so HH, HL, LH and LL appear 15 candles after the high or low they stand on. A break is final when its candle closes. That candle is at the right end of the line. The word BOS, CHoCH or MSS stands in the middle of the line, on an older candle, so don’t count from the word. The chart keeps the newest 290 breaks and 200 swing names.

<a href='https://www.tradingview.com/script/alJwRVBI-FibAlgo-ICT-Market-Structure/'><img src='assets/market-structure-when-you-see-the-line.png' alt='When do you first see a change of character (CHoCH) on the chart? Gold, 1 hour, 6 to 9 November 2026. The line starts at the old high, but it is only drawn when a candle closes above that high, 14 candles later in this example. The whole line and its name are added afterwards, so the name stands over a candle that never had it. By default a high needs five lower candles on each side.' width='720'></a>

A real example on a 1-hour gold chart (OANDA). The blue candle opened at 00:00 UTC on November 9, 2026. White candles rose, gray ones fell. Price went higher that day, but 33 candles after the break a candle closed back below the old high. That part isn’t in the picture, and the CHoCH stays on the chart either way.

**Does price go on after a break?** On old exchange rates it did, a little more often than by luck. We took the start of the move and a target just as far away on the other side, on weekly candles of seven US dollar rates, the oldest since 1974. Price reached the target before the start in 57.5% of 854 cases, with BOS, CHoCH and MSS counted together. On made-up markets where only luck decides, it’s 45.2% to 54.7%. Counted alone, CHoCH and MSS stay within the luck range. **The lead comes mostly from before 1999.** Since then it’s 55.0% (luck: 43.9% to 56.6%), and 53.5% on a second set of rates (luck: 44.0% to 56.5%), so luck alone can explain it. Before 1999, weeks without any break also went on in the direction of the last ten weeks more often than by luck, so part of the lead is that rates trended in those years. [Neely, Weller and Ulrich](https://fraser.stlouisfed.org/docs/publications/frbsl_wp/2006-046.pdf) found something similar with other breakout rules on four exchange rates: 5.7% a year after costs in 1982–1990, 1.9% from 1991 to mid-2005. They compared with zero, not with a coin. Our count is not a win rate: there are no costs in it, and 173 more breaks reached neither side within a year. The count doesn’t cover gold, stocks or intraday charts. [How we counted](https://github.com/FibAlgo/smart-money-concepts-backtest#what-exactly-is-counted) · [Who else has tested it](https://github.com/FibAlgo/smart-money-concepts-backtest/blob/main/WHO-TESTED-ICT.md#break-of-structure-bos-and-change-of-character-choch)

TradingView shows the source as protected; the code here is the same as version 2 there.

<img src='assets/four-indicators-next-to-luck.png' alt='Four ICT drawings: when you first see them, and what we counted next to luck. Order blocks show up 1 to 10 candles later; price came back 2,461 times, and in 30.4% it made a new high before breaking the block, luck gives 27.9 to 31.3%. Fair value gaps show up 2 candles later; 79.2% of 7,998 were fully filled within a year, luck 80.5 to 84.5%; since 1999 83.0%, luck 79.8 to 84.8%. Liquidity levels show up 5 candles later; after 47.1% of 502 sweeps price had turned four weeks later, luck 45.1 to 54.8%. Market structure shows up only when price breaks the level; after 57.5% of 854 breaks price went as far again before it was back at the start of the move, luck 45.2 to 54.7%. That lead comes mostly from before 1999; since then it’s 55.0%, luck 43.9 to 56.6%. Weekly dollar exchange rates, the oldest since 1974. Counts, not trades.' width='800'>

All four side by side. These are counts, not win rates. They come from weekly dollar exchange rates, not from the gold charts above.

**Related, closed source, free with a [FibAlgo account](https://fibalgo.com/signup?plan=basic&utm_source=github&utm_medium=referral&utm_campaign=readme&utm_content=market-structure):** [Silver Bullet](https://fibalgo.com/library/ict-silver-bullet?utm_source=github&utm_medium=referral&utm_campaign=readme&utm_content=market-structure) · [Key Levels](https://fibalgo.com/library/ict-key-levels?utm_source=github&utm_medium=referral&utm_campaign=readme&utm_content=market-structure) · [Killzones & Sessions](https://fibalgo.com/library/ict-killzones-sessions?utm_source=github&utm_medium=referral&utm_campaign=readme&utm_content=market-structure)

### Previous Day and Week High-Low Outcome Record

Price goes past yesterday’s high or low. When the day ends, is it back inside or still beyond? The panel counts both on your chart. It does the same for last week’s high and low at the end of the week.

On 15-minute gold (OANDA), from June 1, 2025 to December 23, 2026, price went above the previous day’s high 203 times. **On 100 of those 203 days it closed back below.** Flip a coin 203 times and you usually get 88 to 115 heads.

<a href='https://www.tradingview.com/script/FYIHt6Ta-Previous-Day-and-Week-High-Low-Outcome-Record-FibAlgo/'><img src='assets/previous-day-high-gold-coin-flip.png' alt='Gold (OANDA), 15-minute chart, daily closes, 399 trading days from 1 June 2025 to 23 December 2026. Gold went above the previous day’s high 203 times and closed back at or below it on 100 of those days. A fair coin usually gives 88 to 115 heads in 203 flips. While gold rose from 3,303 to 5,021: 46 of 116, coin 48 to 68. While gold fell from 5,015 to 3,626: 54 of 87, coin 35 to 52. Which period you are in is only clear afterwards, so this is not a signal.' width='720'></a>

**A close back below doesn’t mean a short made money.** The panel only looks at where the day closed, not at how far price ran up first. While gold fell, 54 of 87 days closed back below yesterday’s high; while it rose, only 46 of 116 did. You only know which period you were in afterwards, so this is not a signal.

The other three lines looked like a coin flip too. Price went past yesterday’s low and last week’s high or low 266 times and closed back inside **134 times**, about half, and about half in each period as well.

The panel holds about 200 days at most, so the counts above join two stretches: June 1, 2025 to March 13, 2026, and March 15 to December 23, 2026. That’s why the split falls in March; we didn’t pick the date. Your own panel shows only the latest stretch: up to about 200 days, or about 55 on the free plan’s 15-minute chart. With so few days, luck alone can take it far from half.

<p><a href='https://www.tradingview.com/script/FYIHt6Ta-Previous-Day-and-Week-High-Low-Outcome-Record-FibAlgo/'>Open on TradingView</a> · <a href='indicators/previous-day-week-high-low-outcome-record.pine'>Code</a></p>

### Event Stats: Up-Rate After Events vs Base Rate

RSI crosses back above 30. What does price do next? Choose that event, or one of two others (a close above the 20-candle high, a big green candle), and the table on your chart shows what price did `h` bars later (you set `h`), next to the average of all candles. It also says when the difference could be luck.

**On 1-hour charts, price was up a little more often after it, but on average it didn’t gain more.** We read the table ten times: gold, EURUSD, GBPUSD, NAS100 and Bitcoin, two periods each, about eight years per market (six for Bitcoin). Ten candles after RSI crossed back above 30, price was higher in about 54% of 2,632 cases, compared with 51% for all candles. The average move was +0.01 ATR, compared with +0.04 ATR for all candles (1 ATR is the size of an average candle).

<a href='https://www.tradingview.com/script/XTglp3NU-Event-Stats-Up-Rate-After-Events-vs-Base-Rate-History-Only/'><img src='assets/rsi-30-five-markets-ten-hours-later.png' alt='RSI (14) crossing back above 30 on 1-hour charts of gold, EURUSD, GBPUSD, NAS100 and Bitcoin, 2,632 times in total. Ten hours later price was higher in about 54% of cases, against about 51% for any hour. The average move was +0.01 ATR, against +0.04 ATR for any hour. Price rose a little more often, but the average fall was bigger than the average rise, so ups and downs nearly cancelled out. About eight years of data, six for Bitcoin, up to 24 December 2026. A count of the past, not a signal to buy.' width='720'></a>

**A single chart can tell a different story.** In nine of the ten readings, the table said DIFFERENCE NOT SIGNIFICANT: luck could explain the gap in average moves. The tenth, EURUSD since 2023, was marked as outside the 95% range (luck alone gets there about once in 20 tries): +0.34 ATR against −0.03 ATR for all candles. In the four years before, the same market gave −0.17 ATR against −0.05 ATR. So even the best-looking reading depends on which years you pick. On 15-minute gold up to December 24, 2026, where ten candles are only two and a half hours, the same event looked bad: price was higher in 42% of 237 cases, compared with 48% for all candles, and the average move was −0.40 ATR against −0.08 ATR. The table marked that gap as outside the 95% range too. We tried all three events there, and only this one was marked. The more charts and events you try, the easier it is for luck to hand you one like that.

**Try it:** open a 1-hour chart and set “Event” to `RSI crosses up through 30`. The free plan loads about 210 trading days there, so your numbers will differ from ours and jump around more. The open bar is included, so the newest figures can change until it closes. This counts the past; it is not a signal to buy or sell.

**Does RSI do better than luck on your chart?** [Count it on your own candles in your browser](https://fibalgo.github.io/technical-analysis-vs-coin-flip/), nothing to install. The page counts how often price was higher 20 candles after RSI came back above 30, and how often it was lower 20 candles after RSI fell back below 70. Next to that you see the same count on 1,000 made-up markets where only luck decides. These are not win rates. MACD, moving averages, Bollinger Bands and 19 candlestick patterns are counted too. For other RSI levels, choose the RSI rule under “Have a rule of your own?”, change `LOW, HIGH = 30, 70` and press “Count my rule”. You need a CSV with at least 300 candles, and many more are better: 3,000 candles give only about 80 RSI signals, and then anything from about 37% to 64% can be luck. MetaTrader 5 exports one for free, TradingView on the Plus plan or higher. Your file stays on your device.

[Open on TradingView](https://www.tradingview.com/script/XTglp3NU-Event-Stats-Up-Rate-After-Events-vs-Base-Rate-History-Only/) · [Code](indicators/event-stats-up-rate.pine)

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

### Pine library

- **ClosedBarFib**, library ([Open on TradingView](https://www.tradingview.com/script/q6l3c7Mr-ClosedBarFib/) · [Code](libraries/closedbarfib.pine)): Pure helper functions for closed-bar Fibonacci work: level price, retracement ratio, Inside/Beyond zone, alternating-pivot swing update.

## Use a script

1. Open the TradingView link above and add it to your chart, or
2. Open the `.pine` file here, copy it into the TradingView Pine Editor, and click **Add to chart**.

If a script here and its TradingView version ever differ, the TradingView version is the current one.

## More free indicators and tools

**More free indicators, closed source.** A [free FibAlgo account](https://fibalgo.com/signup?plan=basic&utm_source=github&utm_medium=referral&utm_campaign=readme&utm_content=free-tradingview-indicators) opens them from [our library](https://fibalgo.com/library?utm_source=github&utm_medium=referral&utm_campaign=readme). Six of them:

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
<a href='https://fibalgo.com/library/ict-key-levels?utm_source=github&utm_medium=referral&utm_campaign=readme&utm_content=ict-key-levels'><img src='https://fibalgo.com/images/showcase/v2/ict-key-levels-card-960.webp' alt='ICT Key Levels on a chart: the previous day’s high and low, the weekly open and the Midnight Open' width='100%'></a>
<p><a href='https://fibalgo.com/library/ict-key-levels?utm_source=github&utm_medium=referral&utm_campaign=readme&utm_content=ict-key-levels'><b>ICT Key Levels</b></a><br>Draws the previous day, week and month highs and lows, the daily, weekly and monthly opens, the Midnight Open and the highs and lows of the sessions.</p>
</td>
</tr>
<tr>
<td width='33%' valign='top'>
<a href='https://fibalgo.com/library/ict-silver-bullet?utm_source=github&utm_medium=referral&utm_campaign=readme&utm_content=ict-silver-bullet'><img src='https://fibalgo.com/images/showcase/v2/ict-silver-bullet-card-960.webp' alt='ICT Silver Bullet on a chart: the hour from 10:00 to 11:00 with a fair value gap inside it' width='100%'></a>
<p><a href='https://fibalgo.com/library/ict-silver-bullet?utm_source=github&utm_medium=referral&utm_campaign=readme&utm_content=ict-silver-bullet'><b>ICT Silver Bullet</b></a><br>Shades the three Silver Bullet hours in New York time, starting at 03:00, 10:00 and 14:00, and marks the fair value gaps that form inside them.</p>
</td>
<td width='33%' valign='top'>
<a href='https://fibalgo.com/library/wyckoff-accumulation-distribution?utm_source=github&utm_medium=referral&utm_campaign=readme&utm_content=wyckoff-accumulation-distribution'><img src='https://fibalgo.com/images/showcase/v2/wyckoff-accumulation-distribution-card-960.webp' alt='Wyckoff Accumulation and Distribution on a chart: an accumulation range after a selling climax' width='100%'></a>
<p><a href='https://fibalgo.com/library/wyckoff-accumulation-distribution?utm_source=github&utm_medium=referral&utm_campaign=readme&utm_content=wyckoff-accumulation-distribution'><b>Wyckoff Accumulation &amp; Distribution</b></a><br>Looks for accumulation and distribution ranges, labels events such as SC, AR, ST, spring and SOS, and follows phases A to E.</p>
</td>
<td width='33%' valign='top'>
<a href='https://fibalgo.com/library/wyckoff-vsa?utm_source=github&utm_medium=referral&utm_campaign=readme&utm_content=wyckoff-vsa'><img src='https://fibalgo.com/images/showcase/v2/wyckoff-vsa-card-960.webp' alt='Wyckoff Volume Spread Analysis on a chart: bars marked as Supply, Demand and No Demand, with their volume' width='100%'></a>
<p><a href='https://fibalgo.com/library/wyckoff-vsa?utm_source=github&utm_medium=referral&utm_campaign=readme&utm_content=wyckoff-vsa'><b>Wyckoff Volume Spread Analysis</b></a><br>Weighs volume (effort) against spread (result) and labels demand, supply, no demand and no supply bars.</p>
</td>
</tr>
</table>

Charts by TradingView. The others cover opening gaps, Power of 3, Wyckoff springs and more.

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
- [smart-money-concepts-backtest](https://github.com/FibAlgo/smart-money-concepts-backtest): compare order blocks, fair value gaps, liquidity sweeps, breakers and OTE with a coin flip on your TradingView or MetaTrader 5 CSV. For SMT divergence, use two charts.
- [technical-analysis-vs-coin-flip](https://github.com/FibAlgo/technical-analysis-vs-coin-flip): how often RSI, MACD, candlestick and chart patterns were right on exchange rates since 1974, next to a coin flip. You can also test RSI, MACD, candlestick patterns or your own rule [on your own chart, in your browser](https://fibalgo.github.io/technical-analysis-vs-coin-flip/).
- [tradingview-telegram-alerts](https://github.com/FibAlgo/tradingview-telegram-alerts): your TradingView alerts as Telegram messages, without a server. Ready JSON to paste, or one Cloudflare Worker.
- [pine-script-update-check](https://github.com/FibAlgo/pine-script-update-check): what an update of your Pine Script resets in your users' settings, measured on TradingView, with a Python checker.

How to check FibAlgo before you pay for anything, and the refund terms: https://fibalgo.com/trust

## License

[Mozilla Public License 2.0](LICENSE). Copyright FibAlgo.

## Contributing

Issues with a script (bug, wrong label, unclear description) are welcome. Please include the symbol, timeframe and a screenshot.

If a script is useful to you, a star helps other traders find it.
