# FibAlgo 免費 TradingView 指標（開源 Pine Script v6）

[English](README.md) · [Español](README.es.md) · [Português](README.pt-BR.md) · [简体中文](README.zh-CN.md) · **繁體中文**

這裡收錄免費的開源指標和一個 Pine 函式庫，全部用 Pine Script v6 撰寫，由 [FibAlgo](https://tw.tradingview.com/u/FibAlgo/) 發布在 TradingView 上，採用 MPL-2.0 授權。

**四個 SMC 指標，原始碼公開：** ICT Order Blocks（訂單塊）、Fair Value Gaps（FVG）、Liquidity Levels（流動性價位）和 Market Structure（市場結構）。原本要手動標出的區域、價位和結構突破，指標會自動畫出來；有新的出現時，每個指標都可以發快訊。這些指標背後的想法，我們也在真實匯率上測過，並和擲硬幣放在一起比：[看看結果（簡體中文）](https://github.com/FibAlgo/smart-money-concepts-backtest/blob/main/README.zh-CN.md)。

**另外 4 個指標自帶對照組，看結果是不是比碰運氣好。** 昨日和上週高低點：和擲硬幣比。Measured Move：和隨機畫出的區域比。威科夫因果法則：和反方向、同樣距離的目標比。Event Stats：和全部 K 棒的平均漲跌幅比。

**不只 ICT 和威科夫：** Reverse RSI, MACD & EMA Flip Prices（Tipping Point）在 K 棒收盤前反推出各指標翻轉所需的收盤價，Liquidation Price by Leverage（Trapdoor）依槓桿倍數對比估算強制平倉風險，Volume Above Price, in %（Sea Level）估算近期成交量有多少比例成交在目前價格之上。

**這裡的指標全部免費，不用註冊 FibAlgo 帳號。** 另外還有**更多免費指標**，包括 Killzone、銀彈和威科夫吸籌，原始碼不公開，註冊[免費帳號](https://fibalgo.com/zh/signup?plan=basic&utm_source=github&utm_medium=referral&utm_campaign=readme_tw&utm_content=readme-top)後從[指標庫](https://fibalgo.com/zh/library?utm_source=github&utm_medium=referral&utm_campaign=readme_tw&utm_content=readme-top)開啟：填電子郵件、收 6 位數驗證碼，不用設密碼。我們也賣付費指標。

僅供學習與分析，不構成投資建議。

## 開源指標

### ICT Session Killzones & Sweep Outcome Record（ICT Killzone 與流動性掃蕩統計）

**黃金 1 小時圖的 1,027 個交易日裡，倫敦盤有 805 次只掃過亞洲盤區間的其中一邊。** 到紐約時間 05:00、倫敦 Killzone 結束時，其中 **38%** 已經收回亞洲盤區間內。把同樣的時段移到一天裡的另外三個時間，是 39%、38% 和 48%。

<a href='https://tw.tradingview.com/script/vfbJz2cM-ICT-Session-Killzones-Sweep-Outcome-Record-FibAlgo/'><img src='assets/killzone-or-just-the-clock.zh-TW.webp' alt='無聲短片，25 秒：是 Killzone 的作用，還是換個時間也一樣？黃金 1 小時圖上，倫敦盤掃過亞洲盤高點，到紐約時間 05:00，價格收回亞洲盤區間內。只掃過一邊的情況共 805 次，其中 38% 收回區間內。同樣的方框換到其他時間：39%、38%、48%。黃金、EURUSD、GBPUSD 三個商品裡，Killzone 都不是最高。最後幾秒示範在自己的圖上要改哪一項設定。這不是勝率。' width='800'></a>

25 秒，無聲。歡迎分享：[影片（MP4）](https://github.com/FibAlgo/free-tradingview-indicators/raw/media/killzone-or-just-the-clock.zh-TW.mp4) · [三個商品的對照圖](assets/killzone-three-markets-gold-eurusd-gbpusd.zh-TW.png)

指標會在你的圖上統計這種情況，結果顯示在表格裡，也會比較紐約盤和倫敦盤。適用 1 小時和更短週期的圖表，只用已收盤的 K 棒，不提供買賣訊號。

[在 TradingView 開啟](https://tw.tradingview.com/script/vfbJz2cM-ICT-Session-Killzones-Sweep-Outcome-Record-FibAlgo/) · [程式碼](indicators/ict-session-killzones-sweep-outcome-record.pine)

**是 Killzone 特別，還是換個時段也一樣？** 我們在 OANDA 的黃金（`OANDA:XAUUSD`）、EURUSD 和 GBPUSD 1 小時圖上統計，每個商品約 1,030 個交易日（到 2026 年 12 月 24 日）。接著把指標的時區換成另外三個，再各統計一次。這樣亞洲盤、倫敦盤、紐約盤三個時段會一起移到一天裡的其他時間：東京時間 02:00–05:00，就是紐約時間 12:00–15:00。時段名稱不變，只換時間。倫敦時段只掃過亞洲盤區間的其中一邊之後，到倫敦時段結束時，價格收在亞洲盤區間內的比例：

| 時區設定 | 倫敦時段（紐約冬令時間） | 黃金 | EURUSD | GBPUSD |
|---|---|---:|---:|---:|
| `America/New_York` | **02:00–05:00，Killzone** | 805 次中 **38%** | 745 次中 **36%** | 712 次中 **28%** |
| `America/Los_Angeles` | 05:00–08:00 | 819 次中 39% | 878 次中 28% | 863 次中 32% |
| `Asia/Tokyo` | 12:00–15:00 | 616 次中 38% | 649 次中 37% | 675 次中 35% |
| `Asia/Dubai` | 17:00–20:00 | 507 次中 48% | 459 次中 42% | 467 次中 46% |

**三個商品裡，比例最高的都不是 Killzone 時段。** 指標表格裡「London > NY」那一列（紐約盤只掃過倫敦盤區間的其中一邊）也是這樣：Killzone 時段，黃金、EURUSD、GBPUSD 依序是 32%、35%、35%，其他時間在 24% 到 45% 之間。這些比例不是勝率，反過來做也一樣：統計的只是價格收在哪裡，不是走了多遠。上表最後一列也不是更好的 Killzone：17:00–20:00 是每日收盤後的清淡時段，黃金 17:00 到 18:00 休市，所以冬令時間期間，這個時段裡只有兩根 1 小時 K 棒。

**自己試試：** 把指標加到 1 小時圖上，打開設定，在「Time zone for all windows」裡依序輸入上表的時區，寫法要完全一樣。換時區只改時間，不換市場。每次都看指標自己的表格裡「Asia > London」（倫敦盤掃過亞洲盤區間）這一列的「One side, closed back in」欄。東京和杜拜沒有夏令時間，所以紐約夏令時間期間，這兩個時段會晚一小時：13:00–16:00 和 18:00–21:00。免費方案在 1 小時圖上大約能載入 210 個交易日，15 分鐘圖上大約只有 55 個，所以你的數字會和我們的不同。這只是快速對照，不是證明。

**你圖上的這個比例，會不會只是碰巧？** [用你自己的 K 棒測測看（簡體中文）](https://fibalgo.github.io/smart-money-concepts-backtest/?lang=zh)，在瀏覽器裡就能跑，不用安裝。網頁會統計：倫敦盤只掃過亞洲盤區間一邊之後收回區間內的比例，在你的 K 棒上是多少，在只靠運氣的隨機行情裡又是多少。需要 1 小時圖或更短週期的 CSV：MT5 可以免費匯出，TradingView 要 Plus 以上的方案，網頁裡有步驟。用 MT5 檔案的話，還要在網頁裡選這個檔案用的是哪個時區，Killzone 的結果才會出來。手邊沒有檔案？先點隨機產生的圖表，看看結果長什麼樣子。檔案只留在你的裝置上。

### ICT Order Blocks（訂單塊）

訂單塊是強勢行情啟動前的最後一根反向 K 棒。這個指標依那根 K 棒的實體（不含影線）畫出方框，最多給五顆星。之後如果有 K 棒收盤穿過方框的另一側，方框會轉為 Breaker Block（突破區塊）。星級和下面的百分比，是幫那根強勢 K 棒打分數：實體多大、影線多短、有沒有留下 FVG、成交量有沒有放大。**80% 是評分，不是有 80% 的機率守得住。**

<a href='https://tw.tradingview.com/script/TTeQ7rTf-FibAlgo-ICT-Order-Blocks/'><img src='https://fibalgo.com/images/showcase/v2/ict-order-blocks-card-960.webp' alt='ICT Order Blocks：一個看跌訂單塊，以及被跌破後轉成的 Breaker Block' width='720'></a>

[在 TradingView 開啟](https://tw.tradingview.com/script/TTeQ7rTf-FibAlgo-ICT-Order-Blocks/) · [程式碼](indicators/ict-order-blocks.pine) · [中文說明（簡體）](https://fibalgo.com/zh/library/ict-order-blocks?utm_source=github&utm_medium=referral&utm_campaign=readme_tw&utm_content=order-blocks)

**方框什麼時候才會出現？那根強勢 K 棒收盤之後。** 強勢，是指實體大於 K 棒的平均波幅（14 根 K 棒的 ATR），而且收盤要越過訂單塊。方框從訂單塊那根 K 棒畫起，也就是往回數一到十根。所以看歷史圖時，方框好像一直都在，其實當時誰也看不到。星級要等下一根 K 棒收盤才確定。在那之前，星星後面會帶一個 +：還可能升，但不會降。影線進到方框裡算碰到，收盤穿過另一側（看漲訂單塊是收在下方）才算突破。程式碼不會偷看後面的 K 棒：每一步只用當時已收盤的 K 棒，也不抓其他週期的資料。**不要拿歷史圖判斷訂單塊準不準：** 圖上最多保留十個方框，更早的會消失；Breaker Block 再被收盤穿過，也會消失。圖上還看得到的訂單塊，都是還沒被突破的；下面的統計把被突破的也算在內。

<a href='https://tw.tradingview.com/script/TTeQ7rTf-FibAlgo-ICT-Order-Blocks/'><img src='assets/order-block-when-you-see-the-box.zh-TW.png' alt='訂單塊的方框什麼時候才看得到？黃金 1 小時圖，2026 年 11 月 13 日。方框從訂單塊那根 K 棒畫起，但要等四根之後的強勢 K 棒收盤才出現，中間那一段是事後往左補畫的。再過一根，星級確定：三星加變成四星。方框的起點預設在 1 到 10 根之前。星級滿分 5 顆，不是機率。' width='720'></a>

真實例子：黃金 1 小時圖（OANDA），藍色那根 K 棒從 2026 年 11 月 13 日 01:00（UTC，台灣時間 09:00）開始。白色是上漲，灰色是下跌。這個訂單塊沒撐多久：後來有一根 K 棒收在它下方，方框變成了 Breaker Block。這一段圖裡沒有畫。

**訂單塊比別的區域更守得住嗎？這兩份統計裡看不出明顯差別。** Trading Edge Journal 在標普 500 期貨（ES）的 5 分鐘圖上統計了 11,282 個訂單塊：第一次碰到時守住的占 69.1%，同樣高度的隨機區域是 68.8%。守住，是指在 K 棒收盤穿過另一側之前，價格先離開了一個訂單塊的高度。我們用的是另一種規則，資料是 1974 年以來的週線匯率：價格回到訂單塊 2,461 次，其中 30.4% 在跌破訂單塊之前先創了新高（看跌訂單塊則反過來）；只靠運氣的隨機行情是 27.9% 到 31.3%。這兩份統計用的都不是這個指標的規則，這些數字也都不是勝率。每個數字只和自己的對照組比。[更多統計，大多是別人做的（簡體中文）](https://github.com/FibAlgo/smart-money-concepts-backtest/blob/main/WHO-TESTED-ICT.zh-CN.md) · [用你自己的圖表測試訂單塊（簡體中文）](https://fibalgo.github.io/smart-money-concepts-backtest/?lang=zh)

**看星級，能知道哪些訂單塊守得住嗎？** 我們的統計裡看不出來。我們把這個指標的規則用在七個美元貨幣對的週線上（聯準會匯率，最早從 1974 年開始）。價格回到看漲訂單塊之後，有多少次在跌破之前先創了新高？看跌訂單塊反過來算。

| 星級 | 次數 | 先創新高 | 純靠運氣通常是 |
|---|---:|---:|---:|
| 四星和五星 | 1,517 | 13.2% | 11.2% 到 14.9% |
| 一到三星 | 118 | 15.3% | 7.5% 到 19.4% |
| 相差 | | −2.1 個百分點 | −6.8 到 +5.8 個百分點 |

「通常」是指：在每次漲跌都由擲硬幣決定的隨機行情裡，100 次有 95 次落在這個範圍。**這些不是勝率：** 前高離得遠，訂單塊的另一邊離得近。也不是星星越少越好：換成歐洲央行 1999 年以來的匯率，差別的方向剛好相反，同樣沒有超出運氣的範圍。

**這份統計看不出什麼：** 幾個百分點的差別，這裡可能看不出來。匯率沒有成交量，所以星級裡的成交量部分沒有測到。星級確定之前就被價格碰到的訂單塊沒有算進來，一到三星的 557 個裡有 428 個是這樣。黃金、股票和分鐘、小時圖也不包括在內。不要和上面的 30.4% 比，兩邊的規則不同。想自己重算一遍，可以用 [order_block_stars.py](https://github.com/FibAlgo/smart-money-concepts-backtest/blob/main/order_block_stars.py)（英文）。

**為什麼 TradingView 上顯示原始碼受保護？** 腳本發布之後，TradingView 不允許再改這一項。這裡的程式碼和那邊的第 3 版一字不差。

**下面三個也已開源：** [FVG](#ict-fair-value-gapsfvg) · [流動性價位](#ict-liquidity-levels流動性價位) · [市場結構](#ict-market-structure市場結構)

### ICT Fair Value Gaps（FVG）

價格走得快時，第一根和第三根 K 棒的影線碰不到一起，中間留下缺口。指標在缺口上畫一個方框：看漲的叫 BISI，看跌的叫 SIBI，中間一條虛線是中線（CE）。價格碰到中線，方框變淡。有 K 棒收盤穿過方框的另一側，它就轉為反轉缺口（IFVG）。

<a href='https://tw.tradingview.com/script/SoBOPZzT-FibAlgo-ICT-Fair-Value-Gaps/'><img src='https://fibalgo.com/images/showcase/v2/ict-fair-value-gaps-card-960.webp' alt='ICT Fair Value Gaps：上方一個看跌缺口，下方一個看漲缺口' width='720'></a>

[在 TradingView 開啟](https://tw.tradingview.com/script/SoBOPZzT-FibAlgo-ICT-Fair-Value-Gaps/) · [程式碼](indicators/ict-fair-value-gaps.pine) · [中文說明（簡體）](https://fibalgo.com/zh/library/ict-fair-value-gaps?utm_source=github&utm_medium=referral&utm_campaign=readme_tw&utm_content=fair-value-gaps)

**方框什麼時候確定？** 第三根 K 棒收盤時出現。因為它從第一根畫起，看歷史圖時會顯得比實際早兩根。出現之後，上下緣不再變，程式碼裡也沒有任何地方用到後面的 K 棒。**但不要拿歷史圖判斷缺口準不準。** 每種只保留最新的 20 個方框；IFVG 再被收盤反向穿過，也會消失。變成 IFVG 後，整個方框都換成新顏色，看起來就像從一開始就是 IFVG。

[這個想法怎麼測的，結果如何（簡體中文）](https://github.com/FibAlgo/smart-money-concepts-backtest/blob/main/README.zh-CN.md#公允价值缺口fvg) · [還有誰測過（簡體中文）](https://github.com/FibAlgo/smart-money-concepts-backtest/blob/main/WHO-TESTED-ICT.zh-CN.md#公允价值缺口)

TradingView 上顯示原始碼受保護；這裡的程式碼和那邊的第 3 版相同。

### ICT Liquidity Levels（流動性價位）

停損單常常掛在前高上方不遠處和前低下方不遠處。指標在這些位置各畫一條線：波段高點是 BSL，波段低點是 SSL，兩個點價格幾乎相同時是 EQH 和 EQL。影線越過這條線、收盤又回來，就是掃蕩：線變灰，並標上 ×。K 棒收盤越過這條線，線就消失。在 1 小時以下的圖上，還會顯示 1 小時圖的價位。

<a href='https://tw.tradingview.com/script/Ian8gdjt-FibAlgo-ICT-Liquidity-Levels/'><img src='https://fibalgo.com/images/showcase/v2/ict-liquidity-levels-card-960.webp' alt='ICT Liquidity Levels：買方流動性、賣方流動性和兩個等低點' width='720'></a>

[在 TradingView 開啟](https://tw.tradingview.com/script/Ian8gdjt-FibAlgo-ICT-Liquidity-Levels/) · [程式碼](indicators/ict-liquidity-levels.pine) · [中文說明（簡體）](https://fibalgo.com/zh/library/ict-liquidity-levels?utm_source=github&utm_medium=referral&utm_campaign=readme_tw&utm_content=liquidity-levels)

**線什麼時候確定？** 波段高點左右各要有五個更低的高點，所以線在高點之後五根 K 棒才出現，雖然它從高點畫起。1 小時圖的價位，用的是 1 小時 K 棒：在 5 分鐘圖上，這樣的線要在高點之後五個多小時才出現。掃蕩在那根 K 棒收盤後才標出。**不要拿歷史圖判斷這些價位準不準：** 被收盤越過的線已經不在了，每一側只保留 20 條，1 小時圖的另外保留 10 條。程式碼裡有 `lookahead_on`，它可能讓腳本看到未來。這裡它和 `[1]` 一起用，所以只讀取大週期已收盤的 K 棒。

[這個想法怎麼測的，結果如何（簡體中文）](https://github.com/FibAlgo/smart-money-concepts-backtest/blob/main/README.zh-CN.md#流动性扫荡liquidity-sweep) · [還有誰測過（簡體中文）](https://github.com/FibAlgo/smart-money-concepts-backtest/blob/main/WHO-TESTED-ICT.zh-CN.md#流动性扫荡)

TradingView 上顯示原始碼受保護；這裡的程式碼和那邊的第 2 版相同。

### ICT Market Structure（市場結構）

指標標出收盤越過最近一個波段高點或低點的 K 棒。順著趨勢突破是 BOS（結構突破）。第一次逆著趨勢收盤突破，小結構裡叫 CHoCH（特徵轉變），大結構裡叫 MSS（市場結構轉變）。虛線屬於小波段，左右各 5 根 K 棒；實線屬於大波段，左右各 15 根。HH、HL、LH、LL 標的是大波段。兩條細點線是還沒被突破的大波段高點和低點，背景顏色表示大趨勢的方向。

<a href='https://tw.tradingview.com/script/alJwRVBI-FibAlgo-ICT-Market-Structure/'><img src='https://fibalgo.com/images/showcase/v2/ict-market-structure-card-960.webp' alt='ICT Market Structure：CHoCH、MSS 和 BOS 線，以及標為 LL、HL、HH 的波段高低點' width='720'></a>

[在 TradingView 開啟](https://tw.tradingview.com/script/alJwRVBI-FibAlgo-ICT-Market-Structure/) · [程式碼](indicators/ict-market-structure.pine) · [中文說明（簡體）](https://fibalgo.com/zh/library/ict-market-structure?utm_source=github&utm_medium=referral&utm_campaign=readme_tw&utm_content=market-structure)

**什麼時候確定？** 波段要等 5 根或 15 根 K 棒之後才知道，所以 HH、HL、LH、LL 在它們所在的高點或低點之後 15 根才出現。突破在那根 K 棒收盤時確定，那根 K 棒在線的最右端。BOS、CHoCH、MSS 的文字寫在線的中間，下面是更早的 K 棒，所以不要從文字的位置開始數。圖上保留最新的 290 次突破和 200 個波段名稱。

[這個想法怎麼測的，結果如何（簡體中文）](https://github.com/FibAlgo/smart-money-concepts-backtest/blob/main/README.zh-CN.md#结构突破boschochmss) · [還有誰測過（簡體中文）](https://github.com/FibAlgo/smart-money-concepts-backtest/blob/main/WHO-TESTED-ICT.zh-CN.md#结构突破)

TradingView 上顯示原始碼受保護；這裡的程式碼和那邊的第 2 版相同。

**相關指標（簡體中文頁面），原始碼不公開，註冊 [FibAlgo 免費帳號](https://fibalgo.com/zh/signup?plan=basic&utm_source=github&utm_medium=referral&utm_campaign=readme_tw&utm_content=market-structure)就能用：** [Silver Bullet](https://fibalgo.com/zh/library/ict-silver-bullet?utm_source=github&utm_medium=referral&utm_campaign=readme_tw&utm_content=market-structure) · [Key Levels](https://fibalgo.com/zh/library/ict-key-levels?utm_source=github&utm_medium=referral&utm_campaign=readme_tw&utm_content=market-structure) · [Killzones & Sessions](https://fibalgo.com/zh/library/ict-killzones-sessions?utm_source=github&utm_medium=referral&utm_campaign=readme_tw&utm_content=market-structure)

### Previous Day and Week High-Low Outcome Record（昨高昨低、上週高低點紀錄）

價格越過昨日高點後，當天收盤是跌回高點下方，還是仍在高點上方？昨日低點則反過來看。面板會在你的圖上統計這兩種情況；上週的高點和低點也一樣，以當週收盤為準。

黃金（OANDA）15 分鐘圖，2025 年 6 月 1 日到 2026 年 12 月 23 日：金價 203 次突破前一天的高點，**其中 100 次當天又收在該高點下方。** 擲 203 次硬幣，正面通常出現 88 到 115 次。

<a href='https://tw.tradingview.com/script/FYIHt6Ta-Previous-Day-and-Week-High-Low-Outcome-Record-FibAlgo/'><img src='assets/previous-day-high-gold-coin-flip.zh-TW.png' alt='黃金（OANDA）15 分鐘圖，依日線收盤統計，2025 年 6 月 1 日到 2026 年 12 月 23 日共 399 個交易日。金價 203 次突破昨日高點，其中 100 次收在該高點或其下方。擲 203 次公平硬幣，正面通常出現 88 到 115 次。金價從 3,303 漲到 5,021 期間，116 次中有 46 次（硬幣：48 到 68 次）；從 5,015 跌到 3,626 期間，87 次中有 54 次（硬幣：35 到 52 次）。事後才能看清當時處在哪段行情，所以這不是交易訊號。' width='720'></a>

**收盤跌回昨日高點下方，不代表放空就能賺錢。** 面板只看當天收在哪裡，不統計價格先往上衝了多少。金價下跌那段，87 次突破裡有 54 次收盤跌回昨日高點下方；上漲那段，116 次裡只有 46 次。事後才能看清當時處在哪段行情，所以這不是交易訊號。

另外三條線也像擲硬幣：價格越過昨日低點、上週高點或上週低點共 266 次，其中 **134 次**收盤又回到原來那一側，約一半；分開看兩段行情，也都是一半左右。

面板最多保留約 200 天，所以上面的數字是分前後兩段統計的：2025 年 6 月 1 日到 2026 年 3 月 13 日，以及 2026 年 3 月 15 日到 12 月 23 日。兩段在 3 月分開就是這個原因，日期不是我們挑的。你自己的面板只顯示最近一段：最多約 200 天，免費方案在 15 分鐘圖上大約只有 55 天。天數這麼少，光憑運氣，比例也可能離一半很遠。

<p><a href='https://tw.tradingview.com/script/FYIHt6Ta-Previous-Day-and-Week-High-Low-Outcome-Record-FibAlgo/'>在 TradingView 開啟</a> · <a href='indicators/previous-day-week-high-low-outcome-record.pine'>程式碼</a> · <a href='https://fibalgo.com/zh/library/previous-day-and-week-high-low-outcome-record?utm_source=github&utm_medium=referral&utm_campaign=readme_tw'>中文說明（簡體）</a></p>

### Event Stats: Up-Rate After Events vs Base Rate（事件統計）

RSI 重新升破 30，接下來價格會怎麼走？在指標裡選這個事件（另外還有兩個可選：收盤突破前 20 根 K 棒的高點、實體很大的上漲 K 棒），你圖上的表格就會統計之後第 `h` 根 K 棒（`h` 可以自己設定）時價格怎麼走，並和全部 K 棒的平均值放在一起。如果差別可能只是運氣，表格也會直接寫出來。

**1 小時圖上，RSI 重新升破 30 之後，上漲的比例略高，平均卻沒多漲。** 我們在黃金、EURUSD、GBPUSD、NAS100 和比特幣上各統計了兩段歷史資料，總共十組，每個商品合計約八年（比特幣約六年）。RSI 重新升破 30 之後的第 10 根 K 棒，2,632 次裡，價格比升破時更高的約占 54%，全部 K 棒是 51%；平均漲跌幅是 +0.01 ATR，全部 K 棒是 +0.04 ATR（1 ATR 約等於一根普通 K 棒的波幅）。

<a href='https://tw.tradingview.com/script/XTglp3NU-Event-Stats-Up-Rate-After-Events-vs-Base-Rate-History-Only/'><img src='assets/rsi-30-five-markets-ten-hours-later.zh-TW.png' alt='RSI (14) 重新升破 30 之後 10 小時的統計：黃金、EURUSD、GBPUSD、NAS100 和比特幣的 1 小時圖，合計 2,632 次。10 小時後，價格比升破時更高的約占 54%，全部 K 棒則約為 51%。平均漲跌幅為 +0.01 ATR，全部 K 棒為 +0.04 ATR。上漲次數略多，但跌的時候平均跌得更多，漲跌大致抵銷。資料約八年，比特幣約六年，截至 2026 年 12 月 24 日。這是歷史統計，不是買進訊號。' width='720'></a>

**只看一張圖，結論可能完全不同。** 十組裡有九組，表格寫的都是 DIFFERENCE NOT SIGNIFICANT，也就是說，平均漲跌幅的差別可能只是運氣。剩下一組是 EURUSD 2023 年以來，表格標為超出 95% 範圍（光憑運氣，大約每 20 次會出現一次）：+0.34 ATR，全部 K 棒是 −0.03 ATR。再往前四年，同一個商品卻是 −0.17 ATR，全部 K 棒是 −0.05 ATR。所以最好看的那一組，也取決於你看的是哪幾年。換到黃金 15 分鐘圖（到 2026 年 12 月 24 日，10 根 K 棒只有兩個半小時），同一個事件的數字卻不好看：237 次裡，價格更高的只占 42%，全部 K 棒是 48%；平均跌 0.40 ATR，全部 K 棒平均跌 0.08 ATR。這個差別，表格也標為超出 95% 範圍。在這張圖上，三個事件我們都試了，只有這一個被標出來。試的圖和事件越多，就越容易剛好遇到這樣一個。

**自己試試看：** 打開 1 小時圖，把「Event」設為 `RSI crosses up through 30`。免費方案在 1 小時圖上大約能載入 210 個交易日，所以你的數字會和我們的不同，波動也更大。還沒收盤的 K 棒也會算進去，所以最新的數字在收盤前可能會變。這是歷史統計，不是買賣訊號。

**在你的圖上，RSI 比純靠運氣更準嗎？** [用你自己的 K 棒測測看（簡體中文）](https://fibalgo.github.io/technical-analysis-vs-coin-flip/?lang=zh)，在瀏覽器裡就能跑，不用安裝。RSI 重新升破 30，20 根 K 棒後價格更高的有多少次？RSI 重新跌破 70，20 根 K 棒後價格更低的有多少次？網頁會統計出來，並和 1,000 組只靠運氣的隨機行情放在一起比。這不是勝率。MACD、均線、布林通道和 19 種 K 棒型態也會一起統計。想換掉 30 和 70，到網頁下方「有自己的规则？」裡選 RSI 規則，改 `LOW, HIGH = 30, 70`，再按「统计我的规则」。需要一份 CSV，至少 300 根 K 棒，越多越好：3,000 根裡 RSI 大約只有 80 次訊號，37% 到 64% 之間都可能只是運氣。MT5 可以免費匯出，TradingView 要 Plus 以上的方案。檔案只留在你的裝置上。

[在 TradingView 開啟](https://tw.tradingview.com/script/XTglp3NU-Event-Stats-Up-Rate-After-Events-vs-Base-Rate-History-Only/) · [程式碼](indicators/event-stats-up-rate.pine)

<table>
<tr>
<td width='50%' valign='top'>
<a href='https://tw.tradingview.com/script/Ehi8E9aQ-Measured-Move-Fibonacci-Extension-Zones-FibAlgo/'><img src='https://fibalgo.com/images/showcase/v2/measured-move-fibonacci-extension-zones-card-960.webp' alt='Measured Move and Fibonacci Extension Zones：波段高低點 A、B、C，以及上方的 AB=CD 區域' width='100%'></a>
<p><b>Measured Move &amp; Fibonacci Extension Zones（AB=CD 與斐波那契擴展）</b><br>當 AB=CD 等幅目標和斐波那契擴展落在同一個價位，而且市場以前在那裡轉過向時，畫出一個區域；沒有重合時只畫一條 AB=CD 線。每個區域都配一個隨機區域：一樣寬，在價格的同一側。圖上的數字顯示價格在兩者各有多大比例轉向。兩個數字接近，代表在這張圖上，這些區域不比隨機的準。這是測量，不是預測。</p>
<p>黃金 15 分鐘圖，歷史資料到 2026 年 12 月 24 日：最近 50 個區域裡，價格碰到 25 個，其中 11 個出現轉向（44%）；隨機區域碰到 22 個，其中 7 個轉向（32%）。次數太少，還看不出什麼：把「Figures」設為「Full table」，再把「Zones counted」調到 500，表格會統計這張圖上全部 187 個區域，結果是 <b>46% 比 45%</b>。免費方案載入的 K 棒較少，圖上大約只有 45 個區域，兩個比例的波動會更大。從碰到區域的 K 棒收盤價算，價格先回頭走 1 個 ATR，而不是先繼續走 1 個 ATR，才算轉向。碰到的那根 K 棒就收在區域另一側之外不算轉向。</p>
<p><a href='https://tw.tradingview.com/script/Ehi8E9aQ-Measured-Move-Fibonacci-Extension-Zones-FibAlgo/'>在 TradingView 開啟</a> · <a href='indicators/measured-move-fibonacci-extension-zones.pine'>程式碼</a> · <a href='https://fibalgo.com/zh/library/measured-move-fibonacci-extension-zones?utm_source=github&utm_medium=referral&utm_campaign=readme_tw'>中文說明（簡體）</a></p>
</td>
<td width='50%' valign='top'>
<a href='https://tw.tradingview.com/script/XnzWnj5H-Wyckoff-Cause-and-Effect-Count-FibAlgo/'><img src='https://fibalgo.com/images/showcase/v2/wyckoff-cause-and-effect-count-card-960.webp' alt='Wyckoff Cause and Effect Count：標為 Cause 的盤整區間和標為 Effect 的目標區' width='100%'></a>
<p><b>Wyckoff Cause and Effect Count（威科夫因果法則：OX 圖計數）</b><br>用威科夫的 OX 圖（點數圖）計數衡量一個已經走完的盤整區間，畫出由此得到的目標區。同時追蹤反方向、同樣距離的第二個目標。面板顯示價格到達這兩個目標的比例。</p>
<p>黃金 15 分鐘圖，歷史資料到 2026 年 12 月 24 日：119 個盤整區間走完後，價格有 61 次到達 OX 圖計數給出的目標，有 68 次到達反方向的等距目標。其中 77 次只到達了一邊：35 次是計數目標，42 次是反方向。面板自己也寫著「gap could be chance」（差距可能只是運氣）。</p>
<p><a href='https://tw.tradingview.com/script/XnzWnj5H-Wyckoff-Cause-and-Effect-Count-FibAlgo/'>在 TradingView 開啟</a> · <a href='indicators/wyckoff-cause-and-effect-count.pine'>程式碼</a> · <a href='https://fibalgo.com/zh/library/wyckoff-cause-and-effect-count?utm_source=github&utm_medium=referral&utm_campaign=readme_tw'>中文說明（簡體）</a></p>
</td>
</tr>
<tr>
<td width='50%' valign='top'>
<a href='https://tw.tradingview.com/script/fsuwwORA-FibAlgo-Wyckoff-Nine-Tests/'><img src='https://fibalgo.com/images/showcase/v2/wyckoff-nine-tests-card-960.webp' alt='Wyckoff Nine Tests：九項買進與賣出測試的表格，K 棒上標出賣壓高潮' width='100%'></a>
<p><b>Wyckoff Nine Tests（威科夫九項測試）</b><br>依威科夫的九項買進測試和九項賣出測試逐項評分，附儀表板，可設定快訊。</p>
<p><a href='https://tw.tradingview.com/script/fsuwwORA-FibAlgo-Wyckoff-Nine-Tests/'>在 TradingView 開啟</a> · <a href='indicators/wyckoff-nine-tests.pine'>程式碼</a> · <a href='https://fibalgo.com/zh/library/wyckoff-nine-tests?utm_source=github&utm_medium=referral&utm_campaign=readme_tw'>中文說明（簡體）</a></p>
</td>
<td width='50%' valign='top'>
<a href='https://tw.tradingview.com/script/NgUIOUIH-FibAlgo-Closed-Candle-Fib-Zone-Lite/'><img src='https://fibalgo.com/images/showcase/v2/closed-candle-fib-zone-lite-card-960.webp' alt='Closed-Candle Fib Zone Lite：最近一段波段的斐波那契回撤，以及標為 Inside 和 Beyond 的 K 棒' width='100%'></a>
<p><b>Closed-Candle Fib Zone Lite（斐波那契回撤）</b><br>在最近一段已確認的波段上畫出斐波那契（費波那契）回撤價位。每根 K 棒收盤後，收盤價沒有越過波段起點的標為 Inside，越過的標為 Beyond。</p>
<p><a href='https://tw.tradingview.com/script/NgUIOUIH-FibAlgo-Closed-Candle-Fib-Zone-Lite/'>在 TradingView 開啟</a> · <a href='indicators/closed-candle-fib-zone-lite.pine'>程式碼</a> · <a href='https://fibalgo.com/zh/library/closed-candle-fib-zone-lite?utm_source=github&utm_medium=referral&utm_campaign=readme_tw'>中文說明（簡體）</a></p>
</td>
</tr>
<tr>
<td width='50%' valign='top'>
<a href='https://tw.tradingview.com/script/5EVLqeu6-FibAlgo-Risk-Reward-Guardrail/'><img src='https://fibalgo.com/images/showcase/v2/risk-reward-guardrail-card-960.webp' alt='Risk and Reward Guardrail：參考價、-1R 停損，以及 1R、2R、3R 停利價位' width='100%'></a>
<p><b>Risk &amp; Reward Guardrail（部位大小與風險計算）</b><br><strong>在 USDJPY 上，預設匯率會算錯手數。請手動把報價幣別兌美元的匯率設為 1 日圓值多少美元。</strong> 依帳戶金額、單筆風險和停損距離算出部位大小，並照你設定的比例顯示當日虧損上限和剩餘額度，再用已收盤 K 棒的 ATR 畫出 -1R 停損價位和 1R、2R、3R 停利價位。不會讀取你的實際交易，也不提供買賣訊號。台股和新台幣帳戶的設定方式請看<a href='#台灣使用者的設定'>下面的說明</a>。</p>
<p><a href='https://tw.tradingview.com/script/5EVLqeu6-FibAlgo-Risk-Reward-Guardrail/'>在 TradingView 開啟</a> · <a href='indicators/risk-reward-guardrail.pine'>程式碼</a> · <a href='https://fibalgo.com/zh/library/risk-reward-guardrail?utm_source=github&utm_medium=referral&utm_campaign=readme_tw'>中文說明（簡體）</a></p>
</td>
<td width='50%' valign='top'>
<a href='https://tw.tradingview.com/script/4xJsWyqh-Reverse-RSI-MACD-EMA-Flip-Prices-Tipping-Point-FibAlgo/'><img src='https://fibalgo.com/images/indicators/reverse-rsi-macd-ema-flip-prices/1-1200.webp' alt='Reverse RSI, MACD & EMA Flip Prices（Tipping Point）：上下翻轉價位與最近 40 次盤中穿越紀錄條' width='100%'></a>
<p><b>Reverse RSI, MACD &amp; EMA Flip Prices — Tipping Point（指標翻轉價位）</b><br>在 1 分鐘到 1 小時標準 K 棒上跨三個週期反推 RSI（14，穿越 50）、MACD（12, 26, 9）、SuperTrend（ATR 10，倍數 3）、EMA 50 和 EMA 200 的公式，提前標出收盤價達到多少會讓指標翻轉，並用 40 格紀錄條統計近期盤中穿越有多少在收盤時保留或消失。EMA、MACD 和 RSI 的固定價位皆由上一根已收盤 K 棒算出（<code>lookahead_on</code> 只讀取已收盤 K 棒，無未來函數偏移）；只有 SuperTrend 價位（<code>~</code>）會隨目前未收盤 K 棒微調。只顯示指標翻轉位置，不提供買賣訊號。</p>
<p><a href='https://tw.tradingview.com/script/4xJsWyqh-Reverse-RSI-MACD-EMA-Flip-Prices-Tipping-Point-FibAlgo/'>在 TradingView 開啟</a> · <a href='indicators/reverse-rsi-macd-ema-flip-prices.pine'>程式碼</a> · <a href='https://fibalgo.com/zh/library/reverse-rsi-macd-ema-flip-prices?utm_source=github&utm_medium=referral&utm_campaign=readme_tw'>中文說明（簡體）</a></p>
</td>
</tr>
<tr>
<td width='50%' valign='top'>
<a href='https://tw.tradingview.com/script/KVQKLPM3-Liquidation-Price-by-Leverage-Trapdoor-FibAlgo/'><img src='https://fibalgo.com/images/indicators/liquidation-price-by-leverage/1-1200.webp' alt='Liquidation Price by Leverage（Trapdoor）：估算強平線、不同槓桿對比柱和 100 條 24 小時歷史路徑' width='100%'></a>
<p><b>Liquidation Price by Leverage — Trapdoor（依槓桿估算強平價）</b><br>依你輸入的槓桿倍數估算新開逐倉部位的強平價（預設 50x，並與 100x、20x、10x、5x 並排對比），在 1 分鐘到 1 小時標準圖上以最多 9,000 根歷史小時 K 棒繪製 100 條代表性 24 小時價格路徑，並統計有多少條在 24 小時內觸及該價位。<code>lookahead_on</code> 只讀取已收盤小時線（<code>[1]</code>，無未來函數偏移），不在歷史 K 棒上繪圖。僅用於衡量自身槓桿風險，不是其他交易者的爆倉熱力圖；未計入手續費和資金費率，行情異常劇烈或歷史前後半段檢核未通過時會隱藏計數。</p>
<p><a href='https://tw.tradingview.com/script/KVQKLPM3-Liquidation-Price-by-Leverage-Trapdoor-FibAlgo/'>在 TradingView 開啟</a> · <a href='indicators/liquidation-price-by-leverage.pine'>程式碼</a> · <a href='https://fibalgo.com/zh/library/liquidation-price-by-leverage?utm_source=github&utm_medium=referral&utm_campaign=readme_tw'>中文說明（簡體）</a></p>
</td>
<td width='50%' valign='top'>
<a href='https://tw.tradingview.com/script/K1f1NdBj-Volume-Above-Price-in-Sea-Level-FibAlgo/'><img src='https://fibalgo.com/images/indicators/volume-above-price/1-1200.webp' alt='Volume Above Price, in %（Sea Level）：價格上方成交量占比、藍色 50% Surface 中位線和 5% 陰影帶' width='100%'></a>
<p><b>Volume Above Price, in % — Sea Level（價格上方成交量占比）</b><br>在 1 分鐘到 1 週標準 K 棒的固定滾動視窗內，估算近期成交量中有多少百分比成交在目前價格（或你輸入的可選進場價）之上，並畫出 50% 中位線（Surface）及每檔 5% 的陰影帶。每根 K 棒的成交量按高低區間均勻分攤（無成交量資料時改按時間占比估算）。不使用 <code>request.security</code> 或 <code>lookahead_on</code>。僅描述成交量分布，不代表持倉盈虧、支撐壓力或買賣訊號。</p>
<p><a href='https://tw.tradingview.com/script/K1f1NdBj-Volume-Above-Price-in-Sea-Level-FibAlgo/'>在 TradingView 開啟</a> · <a href='indicators/volume-above-price.pine'>程式碼</a> · <a href='https://fibalgo.com/zh/library/volume-above-price?utm_source=github&utm_medium=referral&utm_campaign=readme_tw'>中文說明（簡體）</a></p>
</td>
</tr>
</table>

Charts by TradingView。圖中綠色是上漲、紅色是下跌，和台股的習慣相反。

### Pine 函式庫

- **ClosedBarFib（Pine 函式庫）**（[在 TradingView 開啟](https://tw.tradingview.com/script/q6l3c7Mr-ClosedBarFib/) · [程式碼](libraries/closedbarfib.pine)）：一組以已收盤 K 棒計算斐波那契的函式，可算出回撤價位和回撤比率、判斷 Inside / Beyond，以及更新高低交替的波段點。

## 使用方式

兩種方式擇一：

1. 開啟 TradingView 連結，按「在圖表上使用」。
2. 開啟這裡的 `.pine` 檔，把程式碼複製到 TradingView 的 Pine 編輯器，再按「新增至圖表」。

這裡的程式碼如果和 TradingView 上的版本不同，以 TradingView 上的為準。

## 更多免費指標

**另外還有更多免費指標，原始碼不公開。** [註冊免費帳號](https://fibalgo.com/zh/signup?plan=basic&utm_source=github&utm_medium=referral&utm_campaign=readme_tw)後，就能從[網站的指標庫](https://fibalgo.com/zh/library?utm_source=github&utm_medium=referral&utm_campaign=readme_tw)開啟。其中六個：

<table>
<tr>
<td width='33%' valign='top'>
<a href='https://fibalgo.com/zh/library/ict-killzones-sessions?utm_source=github&utm_medium=referral&utm_campaign=readme_tw&utm_content=ict-killzones-sessions'><img src='https://fibalgo.com/images/showcase/v2/ict-killzones-sessions-card-960.webp' alt='ICT Killzones and Sessions：亞洲盤、倫敦盤和紐約盤上午的 Killzone 方框' width='100%'></a>
<p><a href='https://fibalgo.com/zh/library/ict-killzones-sessions?utm_source=github&utm_medium=referral&utm_campaign=readme_tw&utm_content=ict-killzones-sessions'><b>ICT Killzones &amp; Sessions（Killzone 時段）</b></a><br>依紐約時間框出亞洲盤、倫敦盤、紐約盤上午和下午四個 Killzone，並延伸各時段的高低點。</p>
</td>
<td width='33%' valign='top'>
<a href='https://fibalgo.com/zh/library/ict-midnight-open?utm_source=github&utm_medium=referral&utm_campaign=readme_tw&utm_content=ict-midnight-open'><img src='https://fibalgo.com/images/showcase/v2/ict-midnight-open-card-960.webp' alt='ICT Midnight Open and True Day：00:00 的 Midnight Open 線和 18:00 的 Globex Open 線' width='100%'></a>
<p><a href='https://fibalgo.com/zh/library/ict-midnight-open?utm_source=github&utm_medium=referral&utm_campaign=readme_tw&utm_content=ict-midnight-open'><b>ICT Midnight Open &amp; True Day（午夜開盤價）</b></a><br>標出紐約時間 00:00 的 Midnight Open（ICT 通常說的 True Day Open）和 18:00 的 Globex Open。</p>
</td>
<td width='33%' valign='top'>
<a href='https://fibalgo.com/zh/library/ict-key-levels?utm_source=github&utm_medium=referral&utm_campaign=readme_tw&utm_content=ict-key-levels'><img src='https://fibalgo.com/images/showcase/v2/ict-key-levels-card-960.webp' alt='ICT Key Levels：前一日高點和低點、週開盤價和 Midnight Open' width='100%'></a>
<p><a href='https://fibalgo.com/zh/library/ict-key-levels?utm_source=github&utm_medium=referral&utm_campaign=readme_tw&utm_content=ict-key-levels'><b>ICT Key Levels（關鍵價位）</b></a><br>畫出前一日、前一週和前一月的高低點，日、週、月開盤價，Midnight Open，以及各交易時段的高低點。</p>
</td>
</tr>
<tr>
<td width='33%' valign='top'>
<a href='https://fibalgo.com/zh/library/ict-silver-bullet?utm_source=github&utm_medium=referral&utm_campaign=readme_tw&utm_content=ict-silver-bullet'><img src='https://fibalgo.com/images/showcase/v2/ict-silver-bullet-card-960.webp' alt='ICT Silver Bullet：10:00 到 11:00 的時段，裡面有一個 FVG' width='100%'></a>
<p><a href='https://fibalgo.com/zh/library/ict-silver-bullet?utm_source=github&utm_medium=referral&utm_campaign=readme_tw&utm_content=ict-silver-bullet'><b>ICT Silver Bullet（銀彈）</b></a><br>依紐約時間標出銀彈的三個小時（分別從 03:00、10:00 和 14:00 開始），並標出其中形成的 FVG。</p>
</td>
<td width='33%' valign='top'>
<a href='https://fibalgo.com/zh/library/wyckoff-accumulation-distribution?utm_source=github&utm_medium=referral&utm_campaign=readme_tw&utm_content=wyckoff-accumulation-distribution'><img src='https://fibalgo.com/images/showcase/v2/wyckoff-accumulation-distribution-card-960.webp' alt='Wyckoff Accumulation and Distribution：賣壓高潮之後的吸籌區間' width='100%'></a>
<p><a href='https://fibalgo.com/zh/library/wyckoff-accumulation-distribution?utm_source=github&utm_medium=referral&utm_campaign=readme_tw&utm_content=wyckoff-accumulation-distribution'><b>Wyckoff Accumulation &amp; Distribution（威科夫吸籌與派發）</b></a><br>找出吸籌與派發結構，標示 SC、AR、ST、Spring、SOS 等事件，並追蹤 A 到 E 階段。</p>
</td>
<td width='33%' valign='top'>
<a href='https://fibalgo.com/zh/library/wyckoff-vsa?utm_source=github&utm_medium=referral&utm_campaign=readme_tw&utm_content=wyckoff-vsa'><img src='https://fibalgo.com/images/showcase/v2/wyckoff-vsa-card-960.webp' alt='Wyckoff Volume Spread Analysis：標為 Supply、Demand 和 No Demand 的 K 棒和成交量' width='100%'></a>
<p><a href='https://fibalgo.com/zh/library/wyckoff-vsa?utm_source=github&utm_medium=referral&utm_campaign=readme_tw&utm_content=wyckoff-vsa'><b>Wyckoff Volume Spread Analysis（VSA 量價分析）</b></a><br>比較成交量（努力）和價差（結果），標出需求、供應、無需求和無供應的 K 棒。</p>
</td>
</tr>
</table>

Charts by TradingView。其他指標包括開盤缺口、Power of 3、威科夫 Spring 與上衝等。網站的中文目前以簡體為主，下面的台股計算機是繁體。

## 台股計算機（繁體中文，免費、免註冊）

| 計算機 | 可以算什麼 |
|---|---|
| [台股當沖計算機](https://fibalgo.com/zh/tools/taiwan-day-trade-calculator?utm_source=github&utm_medium=referral&utm_campaign=readme_tw) | 幾檔才回本，以及停利、停損扣掉手續費和證交稅後的實際損益。做多、做空、股票、ETF 都能算。 |
| [股票均價計算機](https://fibalgo.com/zh/tools/stock-average-calculator?utm_source=github&utm_medium=referral&utm_campaign=readme_tw) | 加碼攤平後的新均價、要漲多少才回本，以及買幾張才能攤到目標均價。 |
| [漲停計算機](https://fibalgo.com/zh/tools/price-limit-calculator?utm_source=github&utm_medium=referral&utm_campaign=readme_tw) | 今天的漲停價和跌停價，以及連續漲停或跌停每一天的股價和損益。 |

股票均價計算機和漲停計算機的結果沒有扣手續費和證交稅。

## 台灣使用者的設定

指標的設定畫面是英文，下面用 `這種字體` 寫出設定裡的原文。

**台股和新台幣帳戶（Risk & Reward Guardrail）：** `Account size` 填新台幣金額。`Account currency -> USD rate (manual)` 填 1 元新台幣等於多少美元，例如 1 美元兌 32 元時填 0.03125。`Symbol quote currency -> USD rate (manual)` 要看商品：台股填同樣的 0.03125，黃金、美股這類以美元計價的商品填 1.0。看台股時，表格裡的 `Size (units)` 就是股數，除以 1,000 就是張數。從台股換到美元商品時，記得把第二個匯率改回 1.0，不然算出來的部位會變成 32 倍。

**台股（Wyckoff Nine Tests）：** `Test 6: Comparison Symbol` 預設是標普 500 指數（`SP:SPX`）。上市股票請改成加權指數 `TWSE:IX0001`，上櫃股票請改成櫃買指數 `TPEX:IX0043`。

**Killzone 的台灣時間：** 指標用紐約時間計算，不用自己換算，下表方便你對照。美國夏令時間從 3 月第二個星期日到 11 月第一個星期日。

| 預設時段 | 紐約時間 | 台灣時間（美國冬令） | 台灣時間（美國夏令） |
|---|---|---|---|
| 亞洲盤 | 20:00–00:00 | 09:00–13:00 | 08:00–12:00 |
| 倫敦盤 | 02:00–05:00 | 15:00–18:00 | 14:00–17:00 |
| 紐約盤 | 07:00–10:00 | 20:00–23:00 | 19:00–22:00 |

台股 13:30 就收盤，沒有倫敦盤和紐約盤的資料。Killzone 指標請用在外匯、黃金、加密貨幣，或有夜盤的期貨。台指期夜盤 15:00 才開盤，所以美國夏令時間倫敦盤的第一個小時沒有資料。

## 其他中文內容（簡體）

- **教學：** [ICT 交易是什麼（附 Killzone 時間，與台灣時間相同）](https://fibalgo.com/zh/education/ict-trading?utm_source=github&utm_medium=referral&utm_campaign=readme_tw) · [FVG 和訂單塊的差別](https://fibalgo.com/zh/education/fair-value-gap-and-order-block?utm_source=github&utm_medium=referral&utm_campaign=readme_tw) · [威科夫吸籌：A 到 E 階段](https://fibalgo.com/zh/education/wyckoff-accumulation-schematic?utm_source=github&utm_medium=referral&utm_campaign=readme_tw) · [斐波那契回撤：畫法和實測結果](https://fibalgo.com/zh/education/fibonacci-trading-strategy-complete-guide?utm_source=github&utm_medium=referral&utm_campaign=readme_tw)
- **網頁工具，免註冊：** [每日 K 線小遊戲](https://fibalgo.com/zh/tools/chart-game?utm_source=github&utm_medium=referral&utm_campaign=readme_tw) · [交易模擬器](https://fibalgo.com/zh/tools/trading-simulator?utm_source=github&utm_medium=referral&utm_campaign=readme_tw) · [部位大小計算機（以美元計算）](https://fibalgo.com/zh/tools/position-size-calculator?utm_source=github&utm_medium=referral&utm_campaign=readme_tw)。英文介面：[COT 報告](https://fibalgo.com/tools/cot-report?utm_source=github&utm_medium=referral&utm_campaign=readme_tw)（[資料與 Python 程式碼](https://github.com/FibAlgo/cot-index)）
- **Python：** [ICT / SMC 回測（簡體中文）](https://github.com/FibAlgo/smart-money-concepts-backtest/blob/main/README.zh-CN.md)：用 TradingView 或 MetaTrader 5 匯出的 CSV，把訂單塊、FVG、流動性掃蕩、突破區塊和 OTE 與擲硬幣對照。測試 SMT 背離需要兩個商品的檔案。
- **Python：** [技術分析 vs 擲硬幣](https://github.com/FibAlgo/technical-analysis-vs-coin-flip/blob/main/README.zh-CN.md)：用 1974 年以來的匯率統計 RSI、MACD、K 棒型態和圖表型態的準確率，和擲硬幣比較。也可以[打開網頁（簡體中文），用你自己的圖表](https://fibalgo.github.io/technical-analysis-vs-coin-flip/?lang=zh)測試 RSI、MACD、K 棒型態或你自己的規則。
- **更多開源程式：** [部位大小計算機（手數）](https://github.com/FibAlgo/position-size-calculator/blob/main/README.zh-CN.md)：依單筆風險計算黃金、外匯、比特幣和指數的手數，只有一個 HTML 檔，可離線使用，另有 Python 版 · [Prop Firm 考核模擬器](https://github.com/FibAlgo/prop-firm-simulator/blob/main/README.zh-CN.md)：用一個 Python 檔算出你通過 44 個考核的機率 · [把 TradingView 快訊傳到 Telegram](https://github.com/FibAlgo/tradingview-telegram-alerts/blob/main/README.zh-CN.md)：不用架伺服器，貼上 JSON 或部署一個 Cloudflare Worker · [Pine Script 更新檢查](https://github.com/FibAlgo/pine-script-update-check/blob/main/README.zh-CN.md)：腳本更新後，使用者的哪些設定會被重設，附 Python 檢查工具

## 意見回饋

程式碼有錯、圖上的標示不對，或是說明看不懂，都歡迎開 Issue，中文、英文都可以。請寫上商品和週期，最好附上截圖。

如果對你有幫助，歡迎按個 Star，讓更多人找得到。

## 授權

[Mozilla Public License 2.0](LICENSE)，© FibAlgo。
