# FibAlgo 免费 TradingView 指标（开源 Pine Script v6）

[English](README.md) · [Español](README.es.md) · [Português](README.pt-BR.md) · **简体中文** · [繁體中文](README.zh-TW.md)

本仓库包含 8 个开源指标和 1 个 Pine 库，全部用 Pine Script v6 编写，由 [FibAlgo](https://cn.tradingview.com/u/FibAlgo/) 发布在 TradingView 上，采用 MPL-2.0 许可证。

**其中 4 个指标自带对照组，看结果是不是比碰运气强。** 昨日和上周高低点：和抛硬币比。Measured Move：和随机画的区域比。威科夫因果法则：和反方向、同样距离的目标比。Event Stats：和全部 K 线的平均涨跌幅比。

**本仓库里的指标全部免费，不用注册 FibAlgo 账号。** 另外还有 **29 个免费指标**，包括订单块、FVG 和市场结构，代码不公开，注册[免费账号](https://fibalgo.com/zh/signup?plan=basic&utm_source=github&utm_medium=referral&utm_campaign=readme_zh&utm_content=readme-top)后从[指标库](https://fibalgo.com/zh/library?utm_source=github&utm_medium=referral&utm_campaign=readme_zh&utm_content=readme-top)打开：填邮箱、收 6 位验证码，不用设密码。我们也卖付费指标。

仅供学习和分析，不构成投资建议。

## 开源指标

### ICT Session Killzones & Sweep Outcome Record（ICT Killzone 与扫荡统计）

**黄金 1 小时图的 1,027 个交易日里，伦敦盘有 805 次只扫了亚盘区间的其中一边。** 到纽约时间 05:00、伦敦 Killzone 结束时，其中 **38%** 已经收回亚盘区间内。把同样的时段挪到一天里的另外三个时间，是 39%、38% 和 48%。

<a href='https://cn.tradingview.com/script/vfbJz2cM-ICT-Session-Killzones-Sweep-Outcome-Record-FibAlgo/'><img src='assets/killzone-or-just-the-clock.zh-CN.webp' alt='无声短片，25 秒：是 Killzone 的作用，还是换个时间也一样？黄金 1 小时图上，伦敦盘扫掉亚盘高点，到纽约时间 05:00，价格收回亚盘区间内。只扫掉一边的情况共 805 次，其中 38% 收回区间内。同样的方框换到其他时间：39%、38%、48%。黄金、EURUSD、GBPUSD 三个品种里，Killzone 都不是最高。最后几秒演示在自己的图上要改哪一项设置。这不是胜率。' width='800'></a>

25 秒，无声。欢迎转发：[视频（MP4）](https://github.com/FibAlgo/free-tradingview-indicators/raw/media/killzone-or-just-the-clock.zh-CN.mp4) · [三个品种的对比图](assets/killzone-three-markets-gold-eurusd-gbpusd.zh-CN.png)

指标会在你的图上统计这种情况，结果显示在表格里，也会比较纽约盘和伦敦盘。适用于 1 小时及以下周期，只用已收盘的 K 线，不提供买卖信号。

[在 TradingView 上打开](https://cn.tradingview.com/script/vfbJz2cM-ICT-Session-Killzones-Sweep-Outcome-Record-FibAlgo/) · [代码](indicators/ict-session-killzones-sweep-outcome-record.pine)

**是 Killzone 特别，还是换个时间段也一样？** 我们在 OANDA 的黄金（`OANDA:XAUUSD`）、EURUSD 和 GBPUSD 1 小时图上统计，每个品种约 1,030 个交易日（截至 2026 年 12 月 24 日）。然后把指标的时区换成另外三个，再各统计一次。这样亚盘、伦敦盘、纽约盘三个时段会整体挪到一天里的其他时间：东京时间 02:00–05:00，就是纽约时间 12:00–15:00。时段名称不变，只换时间。伦敦时段只扫了亚盘区间的其中一边之后，到伦敦时段结束时，价格收在亚盘区间内的比例：

| 时区设置 | 伦敦时段（纽约冬令时） | 黄金 | EURUSD | GBPUSD |
|---|---|---:|---:|---:|
| `America/New_York` | **02:00–05:00，Killzone** | 805 次中 **38%** | 745 次中 **36%** | 712 次中 **28%** |
| `America/Los_Angeles` | 05:00–08:00 | 819 次中 39% | 878 次中 28% | 863 次中 32% |
| `Asia/Tokyo` | 12:00–15:00 | 616 次中 38% | 649 次中 37% | 675 次中 35% |
| `Asia/Dubai` | 17:00–20:00 | 507 次中 48% | 459 次中 42% | 467 次中 46% |

**三个品种里，比例最高的都不是 Killzone 时段。** 指标表格里 “London > NY” 那一行（纽约盘只扫伦敦盘区间的其中一边）也是这样：Killzone 时段，黄金、EURUSD、GBPUSD 依次是 32%、35%、35%，其他时间在 24% 到 45% 之间。这些比例不是胜率，反过来做也一样：统计的只是价格收在哪里，不是走了多远。上表最后一行也不是更好的 Killzone：17:00–20:00 是每日收盘后的清淡时段，黄金 17:00 到 18:00 休市，所以冬令时期间，这个时段里只有两根 1 小时 K 线。

**自己试试：** 把指标加到 1 小时图上，打开设置，在 “Time zone for all windows” 里依次输入上表的时区，写法要完全一样。换时区只改时间，不换市场。每次都看指标自己的表格里 “Asia > London”（伦敦盘扫亚盘区间）这一行的 “One side, closed back in” 一列。东京和迪拜没有夏令时，所以纽约夏令时期间，这两个时段会晚一小时：13:00–16:00 和 18:00–21:00。免费套餐在 1 小时图上大约能加载 210 个交易日，15 分钟图上大约只有 55 个，所以你的数字会和我们的不同。这只是快速对照，不是证明。

**你图上的这个比例，会不会只是碰巧？** [用你自己的 K 线测一测](https://fibalgo.github.io/smart-money-concepts-backtest/?lang=zh)，浏览器里就能跑，不用安装。网页会统计：伦敦盘只扫了亚盘区间的其中一边之后，收回区间内的比例，在你的 K 线上是多少，在只靠运气的随机行情里又是多少。需要 1 小时图或更小周期的 CSV：MT5 可以免费导出，TradingView 要 Plus 及以上套餐，网页里有步骤。用 MT5 文件的话，还要在网页里选这个文件用的是哪个时区，Killzone 的结果才会出来。手上没有文件？先点随机生成的图表，看看结果长什么样。文件只留在你的设备上。

### Previous Day and Week High-Low Outcome Record（昨日、上周高低点记录）

价格越过昨日高点后，当天收盘是跌回高点下方，还是仍在高点上方？昨日低点则反过来看。面板会在你的图上统计这两种情况；上周的高点和低点也一样，以当周收盘为准。

黄金（OANDA）15 分钟图，2025 年 6 月 1 日至 2026 年 12 月 23 日：金价 203 次突破前一天的高点，**其中 100 次当天又收在该高点下方。** 抛 203 次硬币，正面通常出现 88 到 115 次。

<a href='https://cn.tradingview.com/script/FYIHt6Ta-Previous-Day-and-Week-High-Low-Outcome-Record-FibAlgo/'><img src='assets/previous-day-high-gold-coin-flip.zh-CN.png' alt='黄金（OANDA）15 分钟图，按日线收盘统计，2025 年 6 月 1 日至 2026 年 12 月 23 日共 399 个交易日。金价 203 次突破昨日高点，其中 100 次收在该高点或其下方。抛 203 次公平硬币，正面通常出现 88 至 115 次。金价从 3,303 涨至 5,021 期间，116 次中有 46 次（硬币：48 至 68 次）；从 5,015 跌至 3,626 期间，87 次中有 54 次（硬币：35 至 52 次）。事后才能看清当时处在哪段行情，所以这不是交易信号。' width='720'></a>

**收盘跌回昨日高点下方，不等于做空就能赚钱。** 面板只看当天收在哪里，不统计价格先冲高了多少。金价下跌那段，87 次突破里有 54 次收盘跌回昨日高点下方；上涨那段，116 次里只有 46 次。事后才能看清当时处在哪段行情，所以这不是交易信号。

另外三条线也像抛硬币：价格越过昨日低点、上周高点或上周低点共 266 次，其中 **134 次**收盘又回到原来那一侧，约一半；分开看两段行情，也都是一半左右。

面板最多保留约 200 天，所以上面的数字是分前后两段统计的：2025 年 6 月 1 日至 2026 年 3 月 13 日，以及 2026 年 3 月 15 日至 12 月 23 日。两段在 3 月分开就是这个原因，日期不是我们挑的。你自己的面板只显示最近一段：最多约 200 天，免费套餐在 15 分钟图上大约只有 55 天。天数这么少，光凭运气，比例也可能离一半很远。

<p><a href='https://cn.tradingview.com/script/FYIHt6Ta-Previous-Day-and-Week-High-Low-Outcome-Record-FibAlgo/'>在 TradingView 上打开</a> · <a href='indicators/previous-day-week-high-low-outcome-record.pine'>代码</a> · <a href='https://fibalgo.com/zh/library/previous-day-and-week-high-low-outcome-record?utm_source=github&utm_medium=referral&utm_campaign=readme_zh'>中文说明</a></p>

### Event Stats: Up-Rate After Events vs Base Rate（事件统计）

RSI 重新升破 30，接下来价格会怎么走？在指标里选这个事件（另外还有两个可选：收盘突破前 20 根 K 线的高点、大阳线），你图上的表格就会统计之后第 `h` 根 K 线（`h` 可设置）时价格怎么走，并与全部 K 线的平均值放在一起。如果差别可能只是运气，表格也会直接写出来。

**1 小时图上，RSI 重新升破 30 之后，上涨的比例略高，平均却没多涨。** 我们在黄金、EURUSD、GBPUSD、NAS100 和比特币上各统计了两段历史数据，一共十组，每个品种合计约八年（比特币约六年）。RSI 重新升破 30 之后的第 10 根 K 线，2,632 次里，价格比升破时更高的约占 54%，全部 K 线是 51%；平均涨跌幅是 +0.01 ATR，全部 K 线是 +0.04 ATR（1 ATR 约等于一根普通 K 线的波幅）。

<a href='https://cn.tradingview.com/script/XTglp3NU-Event-Stats-Up-Rate-After-Events-vs-Base-Rate-History-Only/'><img src='assets/rsi-30-five-markets-ten-hours-later.zh-CN.png' alt='RSI (14) 重新升破 30 之后 10 小时的统计：黄金、EURUSD、GBPUSD、NAS100 和比特币的 1 小时图，合计 2,632 次。10 小时后，价格比升破时更高的约占 54%，全部 K 线则约为 51%。平均涨跌幅为 +0.01 ATR，全部 K 线为 +0.04 ATR。上涨次数略多，但跌的时候平均跌得更多，涨跌基本抵消。数据约八年，比特币约六年，截至 2026 年 12 月 24 日。这是历史统计，不是买入信号。' width='720'></a>

**只看一张图，结论可能完全不同。** 十组里有九组，表格写的都是 DIFFERENCE NOT SIGNIFICANT，也就是说，平均涨跌幅的差别可能只是运气。剩下一组是 EURUSD 2023 年以来，表格标为超出 95% 范围（光凭运气，大约每 20 次会出现一次）：+0.34 ATR，全部 K 线是 −0.03 ATR。再往前四年，同一个品种却是 −0.17 ATR，全部 K 线是 −0.05 ATR。所以最好看的那一组，也取决于你看的是哪几年。换到黄金 15 分钟图（截至 2026 年 12 月 24 日，10 根 K 线只有两个半小时），同一个事件的数字却不好看：237 次里，价格更高的只占 42%，全部 K 线是 48%；平均跌 0.40 ATR，全部 K 线平均跌 0.08 ATR。这个差别，表格也标为超出 95% 范围。在这张图上，三个事件我们都试了，只有这一个被标出来。试的图和事件越多，就越容易碰巧遇到这样一个。

**自己试试：** 打开 1 小时图，把 “Event” 设为 `RSI crosses up through 30`。免费套餐在 1 小时图上大约能加载 210 个交易日，所以你的数字会和我们的不同，波动也更大。未收盘的 K 线也计算在内，最新的数字在收盘前可能变化。这是历史统计，不是买卖信号。

**在你的图上，RSI 比纯靠运气更准吗？** [用你自己的 K 线测一测](https://fibalgo.github.io/technical-analysis-vs-coin-flip/?lang=zh)，浏览器里就能跑，不用安装。RSI 重新升破 30，20 根 K 线后价格更高的有多少次？RSI 重新跌破 70，20 根 K 线后价格更低的有多少次？网页会统计出来，并和 1,000 组只靠运气的随机行情放在一起比。这不是胜率。MACD、均线、布林带和 19 种 K 线形态也会一起统计。想换掉 30 和 70，到网页下方“有自己的规则？”里选 RSI 规则，改 `LOW, HIGH = 30, 70`，再点“统计我的规则”。需要一份 CSV，至少 300 根 K 线，越多越好：3,000 根里 RSI 大约只有 80 次信号，37% 到 64% 之间都可能只是运气。MT5 可以免费导出，TradingView 要 Plus 及以上套餐。文件只留在你的设备上。

[在 TradingView 上打开](https://cn.tradingview.com/script/XTglp3NU-Event-Stats-Up-Rate-After-Events-vs-Base-Rate-History-Only/) · [代码](indicators/event-stats-up-rate.pine)

<table>
<tr>
<td width='50%' valign='top'>
<a href='https://cn.tradingview.com/script/Ehi8E9aQ-Measured-Move-Fibonacci-Extension-Zones-FibAlgo/'><img src='https://fibalgo.com/images/showcase/v2/measured-move-fibonacci-extension-zones-card-960.webp' alt='Measured Move and Fibonacci Extension Zones：摆动点 A、B、C 与上方的 AB=CD 区域' width='100%'></a>
<p><b>Measured Move &amp; Fibonacci Extension Zones（AB=CD 与斐波那契扩展）</b><br>当 AB=CD 等幅目标与斐波那契扩展位落在同一价位，而且市场以前在那里转过向时，画出一个区域；不重合时只画一条 AB=CD 线。每个区域都配一个随机区域：同样宽，在价格的同一侧。图上的数字显示价格在两者各有多大比例转向。两个数字接近，说明在这张图上，这些区域并不比随机的更准。仅作测算，不预测走势。</p>
<p>黄金 15 分钟图，历史数据截至 2026 年 12 月 24 日：最近 50 个区域里，价格触及 25 个，其中 11 个出现转向（44%）；随机区域触及 22 个，其中 7 个转向（32%）。次数太少，还说明不了什么：把 “Figures” 设为 “Full table”，再把 “Zones counted” 调到 500，表格会统计这张图上全部 187 个区域，结果是 <b>46% 对 45%</b>。免费套餐加载的 K 线较少，图上大约只有 45 个区域，两个比例的波动会更大。从触及区域的 K 线收盘价算，价格先回头走 1 个 ATR，而不是先继续走 1 个 ATR，才算转向。触及当根就收在区域另一侧之外不算转向。</p>
<p><a href='https://cn.tradingview.com/script/Ehi8E9aQ-Measured-Move-Fibonacci-Extension-Zones-FibAlgo/'>在 TradingView 上打开</a> · <a href='indicators/measured-move-fibonacci-extension-zones.pine'>代码</a> · <a href='https://fibalgo.com/zh/library/measured-move-fibonacci-extension-zones?utm_source=github&utm_medium=referral&utm_campaign=readme_zh'>中文说明</a></p>
</td>
<td width='50%' valign='top'>
<a href='https://cn.tradingview.com/script/XnzWnj5H-Wyckoff-Cause-and-Effect-Count-FibAlgo/'><img src='https://fibalgo.com/images/showcase/v2/wyckoff-cause-and-effect-count-card-960.webp' alt='Wyckoff Cause and Effect Count：标为 Cause 的交易区间和标为 Effect 的目标区域' width='100%'></a>
<p><b>Wyckoff Cause and Effect Count（威科夫因果法则：点数图计数）</b><br>用威科夫的点数图计数衡量一个已经走完的交易区间，画出由此得到的目标区域。同时跟踪反方向、同样距离的第二个目标。面板显示价格到达这两个目标的比例。</p>
<p>黄金 15 分钟图，历史数据截至 2026 年 12 月 24 日：119 个交易区间走完后，价格有 61 次到达点数图计数给出的目标，有 68 次到达反方向的等距目标。其中 77 次只到达了一边：35 次是计数目标，42 次是反方向。面板自己也写着 “gap could be chance”（差距可能只是运气）。</p>
<p><a href='https://cn.tradingview.com/script/XnzWnj5H-Wyckoff-Cause-and-Effect-Count-FibAlgo/'>在 TradingView 上打开</a> · <a href='indicators/wyckoff-cause-and-effect-count.pine'>代码</a> · <a href='https://fibalgo.com/zh/library/wyckoff-cause-and-effect-count?utm_source=github&utm_medium=referral&utm_campaign=readme_zh'>中文说明</a></p>
</td>
</tr>
<tr>
<td width='50%' valign='top'>
<a href='https://cn.tradingview.com/script/fsuwwORA-FibAlgo-Wyckoff-Nine-Tests/'><img src='https://fibalgo.com/images/showcase/v2/wyckoff-nine-tests-card-960.webp' alt='Wyckoff Nine Tests：九项买入与卖出测试的表格，K 线上标出抛售高潮' width='100%'></a>
<p><b>Wyckoff Nine Tests（威科夫九项测试）</b><br>按威科夫九项买入测试和九项卖出测试逐项评分，带仪表盘和警报。</p>
<p><a href='https://cn.tradingview.com/script/fsuwwORA-FibAlgo-Wyckoff-Nine-Tests/'>在 TradingView 上打开</a> · <a href='indicators/wyckoff-nine-tests.pine'>代码</a> · <a href='https://fibalgo.com/zh/library/wyckoff-nine-tests?utm_source=github&utm_medium=referral&utm_campaign=readme_zh'>中文说明</a></p>
</td>
<td width='50%' valign='top'>
<a href='https://cn.tradingview.com/script/NgUIOUIH-FibAlgo-Closed-Candle-Fib-Zone-Lite/'><img src='https://fibalgo.com/images/showcase/v2/closed-candle-fib-zone-lite-card-960.webp' alt='Closed-Candle Fib Zone Lite：最近波段的斐波那契回撤位，以及 Inside 和 Beyond 的 K 线' width='100%'></a>
<p><b>Closed-Candle Fib Zone Lite（斐波那契回撤位）</b><br>在最近一段已确认的波段上画出斐波那契回撤位。每根 K 线收盘后，收盘价未越过波段起点的标为 Inside，越过的标为 Beyond。</p>
<p><a href='https://cn.tradingview.com/script/NgUIOUIH-FibAlgo-Closed-Candle-Fib-Zone-Lite/'>在 TradingView 上打开</a> · <a href='indicators/closed-candle-fib-zone-lite.pine'>代码</a> · <a href='https://fibalgo.com/zh/library/closed-candle-fib-zone-lite?utm_source=github&utm_medium=referral&utm_campaign=readme_zh'>中文说明</a></p>
</td>
</tr>
<tr>
<td width='50%' valign='top'>
<a href='https://cn.tradingview.com/script/5EVLqeu6-FibAlgo-Risk-Reward-Guardrail/'><img src='https://fibalgo.com/images/showcase/v2/risk-reward-guardrail-card-960.webp' alt='Risk and Reward Guardrail：参考价、-1R 止损和 1R、2R、3R 止盈价位' width='100%'></a>
<p><b>Risk &amp; Reward Guardrail（仓位与风险计算）</b><br><strong>在 USDJPY 上，默认汇率会算错手数。请在设置里手动将报价货币兑美元的汇率改为 1 日元值多少美元。</strong> 按账户规模、单笔风险和止损距离计算仓位，按你填写的比例显示当日亏损限额和剩余额度，并用已收盘 K 线的 ATR 画出 -1R 止损价位和 1R、2R、3R 止盈价位。不读取真实交易，不提供买卖信号。账户或品种不以美元计价时，请在设置里手动填写汇率。</p>
<p><a href='https://cn.tradingview.com/script/5EVLqeu6-FibAlgo-Risk-Reward-Guardrail/'>在 TradingView 上打开</a> · <a href='indicators/risk-reward-guardrail.pine'>代码</a> · <a href='https://fibalgo.com/zh/library/risk-reward-guardrail?utm_source=github&utm_medium=referral&utm_campaign=readme_zh'>中文说明</a></p>
</td>
</tr>
</table>

Charts by TradingView

### Pine 库

- **ClosedBarFib（Pine 库）**（[在 TradingView 上打开](https://cn.tradingview.com/script/q6l3c7Mr-ClosedBarFib/) · [代码](libraries/closedbarfib.pine)）：一组基于已收盘 K 线的斐波那契纯函数，用于计算回撤位价格和回撤比率、判断 Inside / Beyond、更新高低交替的摆动点。

## 怎么用

任选一种方式：

1. 点开 TradingView 链接，把指标加到图表上。
2. 打开本仓库的 `.pine` 文件，复制到 TradingView 的 Pine 编辑器，点击“添加到图表”。

如果本仓库的代码与 TradingView 上的版本不同，以 TradingView 上的为准。

## 更多免费内容

**另有 29 个免费指标，代码不公开。** [注册免费账号](https://fibalgo.com/zh/signup?plan=basic&utm_source=github&utm_medium=referral&utm_campaign=readme_zh)后可从[网站的指标库](https://fibalgo.com/zh/library?utm_source=github&utm_medium=referral&utm_campaign=readme_zh)打开，每个指标都有中文说明。其中六个：

<table>
<tr>
<td width='33%' valign='top'>
<a href='https://fibalgo.com/zh/library/ict-killzones-sessions?utm_source=github&utm_medium=referral&utm_campaign=readme_zh&utm_content=ict-killzones-sessions'><img src='https://fibalgo.com/images/showcase/v2/ict-killzones-sessions-card-960.webp' alt='ICT Killzones and Sessions：亚盘、伦敦盘和纽约盘上午的 Killzone 方框' width='100%'></a>
<p><a href='https://fibalgo.com/zh/library/ict-killzones-sessions?utm_source=github&utm_medium=referral&utm_campaign=readme_zh&utm_content=ict-killzones-sessions'><b>ICT Killzones &amp; Sessions（Killzone 时段）</b></a><br>按纽约时间框出亚盘、伦敦盘、纽约盘上午和下午四个 Killzone，并延伸各时段的高低点。</p>
</td>
<td width='33%' valign='top'>
<a href='https://fibalgo.com/zh/library/ict-order-blocks?utm_source=github&utm_medium=referral&utm_campaign=readme_zh&utm_content=ict-order-blocks'><img src='https://fibalgo.com/images/showcase/v2/ict-order-blocks-card-960.webp' alt='ICT Order Blocks：一个看跌订单块，以及被跌破后转成的突破块' width='100%'></a>
<p><a href='https://fibalgo.com/zh/library/ict-order-blocks?utm_source=github&utm_medium=referral&utm_campaign=readme_zh&utm_content=ict-order-blocks'><b>ICT Order Blocks（订单块）</b></a><br>识别订单块，把失效的转为突破块（Breaker Block），追踪缓解状态，并为每个订单块的强度评级。</p>
</td>
<td width='33%' valign='top'>
<a href='https://fibalgo.com/zh/library/ict-market-structure?utm_source=github&utm_medium=referral&utm_campaign=readme_zh&utm_content=ict-market-structure'><img src='https://fibalgo.com/images/showcase/v2/ict-market-structure-card-960.webp' alt='ICT Market Structure：CHoCH、MSS 和 BOS 线，以及标为 LL、HL、HH 的摆动点' width='100%'></a>
<p><a href='https://fibalgo.com/zh/library/ict-market-structure?utm_source=github&utm_medium=referral&utm_campaign=readme_zh&utm_content=ict-market-structure'><b>ICT Market Structure（市场结构）</b></a><br>标出结构突破（BOS）、特性转变（CHoCH）和市场结构转换（MSS），并标注 HH、HL、LH、LL 摆动点。</p>
</td>
</tr>
<tr>
<td width='33%' valign='top'>
<a href='https://fibalgo.com/zh/library/ict-liquidity-levels?utm_source=github&utm_medium=referral&utm_campaign=readme_zh&utm_content=ict-liquidity-levels'><img src='https://fibalgo.com/images/showcase/v2/ict-liquidity-levels-card-960.webp' alt='ICT Liquidity Levels：买方流动性、卖方流动性和两个等低点' width='100%'></a>
<p><a href='https://fibalgo.com/zh/library/ict-liquidity-levels?utm_source=github&utm_medium=referral&utm_campaign=readme_zh&utm_content=ict-liquidity-levels'><b>ICT Liquidity Levels（流动性水平）</b></a><br>标出买方与卖方流动性、等高点与等低点以及流动性扫荡，也可显示更高周期的水平。</p>
</td>
<td width='33%' valign='top'>
<a href='https://fibalgo.com/zh/library/wyckoff-accumulation-distribution?utm_source=github&utm_medium=referral&utm_campaign=readme_zh&utm_content=wyckoff-accumulation-distribution'><img src='https://fibalgo.com/images/showcase/v2/wyckoff-accumulation-distribution-card-960.webp' alt='Wyckoff Accumulation and Distribution：抛售高潮之后的吸筹区间' width='100%'></a>
<p><a href='https://fibalgo.com/zh/library/wyckoff-accumulation-distribution?utm_source=github&utm_medium=referral&utm_campaign=readme_zh&utm_content=wyckoff-accumulation-distribution'><b>Wyckoff Accumulation &amp; Distribution（威科夫吸筹与派发）</b></a><br>识别吸筹与派发结构，标注 SC、AR、ST、Spring、SOS 等事件，并追踪 A 至 E 阶段。</p>
</td>
<td width='33%' valign='top'>
<a href='https://fibalgo.com/zh/library/wyckoff-vsa?utm_source=github&utm_medium=referral&utm_campaign=readme_zh&utm_content=wyckoff-vsa'><img src='https://fibalgo.com/images/showcase/v2/wyckoff-vsa-card-960.webp' alt='Wyckoff Volume Spread Analysis：标为 Supply、Demand 和 No Demand 的 K 线及其成交量' width='100%'></a>
<p><a href='https://fibalgo.com/zh/library/wyckoff-vsa?utm_source=github&utm_medium=referral&utm_campaign=readme_zh&utm_content=wyckoff-vsa'><b>Wyckoff Volume Spread Analysis（VSA 量价分析）</b></a><br>比较成交量（努力）与价差（结果），标出需求、供应、无需求和无供应 K 线。</p>
</td>
</tr>
</table>

Charts by TradingView。其余 23 个包括 FVG、开盘缺口、威科夫 Spring 与上冲等。

- **中文教程：** [ICT 交易是什么（附 Killzone 北京时间）](https://fibalgo.com/zh/education/ict-trading?utm_source=github&utm_medium=referral&utm_campaign=readme_zh) · [FVG 与订单块的区别](https://fibalgo.com/zh/education/fair-value-gap-and-order-block?utm_source=github&utm_medium=referral&utm_campaign=readme_zh) · [威科夫吸筹：A 至 E 阶段](https://fibalgo.com/zh/education/wyckoff-accumulation-schematic?utm_source=github&utm_medium=referral&utm_campaign=readme_zh) · [斐波那契回撤：画法与实测结果](https://fibalgo.com/zh/education/fibonacci-trading-strategy-complete-guide?utm_source=github&utm_medium=referral&utm_campaign=readme_zh)
- **网页工具，无需注册：** [每日 K 线小游戏](https://fibalgo.com/zh/tools/chart-game?utm_source=github&utm_medium=referral&utm_campaign=readme_zh) · [交易模拟器](https://fibalgo.com/zh/tools/trading-simulator?utm_source=github&utm_medium=referral&utm_campaign=readme_zh) · [手数计算器](https://fibalgo.com/zh/tools/position-size-calculator?utm_source=github&utm_medium=referral&utm_campaign=readme_zh) · [全部工具](https://fibalgo.com/zh/tools?utm_source=github&utm_medium=referral&utm_campaign=readme_zh)。英文界面：[黄金手数计算器](https://fibalgo.com/tools/gold-lot-size-calculator?utm_source=github&utm_medium=referral&utm_campaign=readme_zh) · [COT 持仓报告](https://fibalgo.com/tools/cot-report?utm_source=github&utm_medium=referral&utm_campaign=readme_zh)（[数据与 Python 代码](https://github.com/FibAlgo/cot-index/blob/main/README.zh-CN.md)）。繁体界面：[股票均价计算器](https://fibalgo.com/zh/tools/stock-average-calculator?utm_source=github&utm_medium=referral&utm_campaign=readme_zh) · [台股当冲计算器](https://fibalgo.com/zh/tools/taiwan-day-trade-calculator?utm_source=github&utm_medium=referral&utm_campaign=readme_zh)
- **Python：** [ICT / SMC 回测](https://github.com/FibAlgo/smart-money-concepts-backtest/blob/main/README.zh-CN.md)：用 TradingView 或 MetaTrader 5 导出的 CSV，把订单块、FVG、流动性扫荡、突破块和 OTE 与抛硬币对比。测 SMT 背离需要两个品种的文件。
- **Python：** [技术分析 vs 抛硬币](https://github.com/FibAlgo/technical-analysis-vs-coin-flip/blob/main/README.zh-CN.md)：用 1974 年以来的汇率统计 RSI、MACD、K 线形态和图表形态的准确率，并与抛硬币对比。也可以[打开网页，用你自己的图表](https://fibalgo.github.io/technical-analysis-vs-coin-flip/?lang=zh)测 RSI、MACD、K 线形态或你自己的规则。
- **更多开源代码：** [TradingView 警报推送到 Telegram](https://github.com/FibAlgo/tradingview-telegram-alerts/blob/main/README.zh-CN.md)：无需服务器，粘贴现成的 JSON，或部署一个 Cloudflare Worker · [仓位计算器（手数计算器）](https://github.com/FibAlgo/position-size-calculator/blob/main/README.zh-CN.md)：按单笔风险计算黄金、外汇、比特币和指数的手数，只有一个 HTML 文件，可离线使用，另有 Python 版 · [Prop Firm 考核模拟器](https://github.com/FibAlgo/prop-firm-simulator/blob/main/README.zh-CN.md)：用一个 Python 文件算出你通过 44 个考核的概率 · [Pine Script 更新检查](https://github.com/FibAlgo/pine-script-update-check/blob/main/README.zh-CN.md)：脚本更新后，用户的哪些设置会被重置，附 Python 检查工具

## 反馈

代码有错、图表标注有误或说明看不懂，欢迎提 Issue，中文、英文都可以。请写明品种和周期，最好附上截图。

如果对你有用，欢迎点个 Star，方便更多人找到。

## 许可证

[Mozilla Public License 2.0](LICENSE)，© FibAlgo。
