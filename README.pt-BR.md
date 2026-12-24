# FibAlgo: indicadores grátis para TradingView (código aberto, Pine Script v6)

[English](README.md) · [Español](README.es.md) · **Português** · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md)

Oito indicadores de código aberto e uma biblioteca, todos em Pine Script v6. A [FibAlgo](https://br.tradingview.com/u/FibAlgo/) publica esses scripts no TradingView com a licença MPL-2.0.

**Quatro indicadores incluem um grupo de controle.** Previous Day and Week compara o resultado com um cara ou coroa; Measured Move, com uma zona aleatória; Wyckoff Cause and Effect, com um alvo à mesma distância no sentido contrário; e Event Stats, com a média de todos os candles. Também vendemos indicadores pagos; tudo o que está aqui é grátis.

Material educativo, não é recomendação de investimento. Se o código daqui for diferente do que está no TradingView, vale o do TradingView.

## Indicadores de código aberto

### ICT Session Killzones & Sweep Outcome Record (killzones do ICT)

Neste gráfico de 15 minutos do ouro, Londres varreu só um lado da faixa da Ásia em **173 de 232 dias de negociação**. Às 05:00 de Nova York, no fim da killzone de Londres, o preço já estava de volta à faixa em **38% desses 173 dias**.

[![Faixas da Ásia, de Londres e de Nova York no gráfico do ouro de 15 minutos e tabela de varreduras](assets/ict-killzones-xauusd-15m.png)](https://br.tradingview.com/script/vfbJz2cM-ICT-Session-Killzones-Sweep-Outcome-Record-FibAlgo/)

A tabela conta esses casos no histórico do seu gráfico. Também compara Nova York com Londres. Use um gráfico de 1 hora ou menos. Só considera candles fechados e não dá sinais de compra ou venda.

[Abrir no TradingView](https://br.tradingview.com/script/vfbJz2cM-ICT-Session-Killzones-Sweep-Outcome-Record-FibAlgo/) · [Código](indicators/ict-session-killzones-sweep-outcome-record.pine)

**A killzone é especial ou acontece o mesmo em outros horários?** O gráfico de 1 hora carrega mais histórico, então contamos nele: ouro, EURUSD e GBPUSD, cerca de 1.030 dias de negociação cada, até 24 de dezembro de 2026. Depois deslocamos juntos os três períodos (Ásia, Londres e Nova York) para outros três momentos do dia. A tabela mostra com que frequência o segundo período terminou com o preço de volta à faixa do primeiro depois de varrer um único lado.

| Asia > London, gráfico de 1 hora | Ouro | EURUSD | GBPUSD |
|---|---:|---:|---:|
| **Nova York: horário da killzone** | **38%** (805) | **36%** (745) | **28%** (712) |
| Los Angeles: 3 horas depois | 39% (819) | 28% (878) | 32% (863) |
| Dubai: 8 ou 9 horas antes | 48% (507) | 42% (459) | 46% (467) |
| Tóquio: 13 ou 14 horas antes | 38% (616) | 37% (649) | 35% (675) |

**A killzone não teve a maior porcentagem em nenhum dos três mercados.** Em London > NY também não: 32%, 35% e 35% na killzone, e entre 24% e 45% nos outros horários. “Asia > London” quer dizer que Londres varreu a faixa da Ásia. Entre parênteses está o número de varreduras contadas. Não são taxas de acerto. Mudar a cidade muda a hora, não o mercado; a diferença de fuso depende do horário de verão de Nova York.

**Teste no seu gráfico:** abra um gráfico de 1 hora e, em “Time zone for all windows”, troque `America/New_York` por `America/Los_Angeles`, `Asia/Dubai` ou `Asia/Tokyo`. Depois veja, na tabela do seu gráfico, a linha “Asia > London”, coluna “One side, closed back in”. O plano gratuito carrega cerca de 210 dias de negociação no gráfico de 1 hora e cerca de 55 no de 15 minutos, então os seus números não serão iguais aos nossos. Além disso, os mercados se movem menos em certos horários. É uma verificação rápida, não uma prova. É mais do que sorte? [Teste com o seu próprio gráfico](https://github.com/FibAlgo/smart-money-concepts-backtest#london-sweeps-asia-does-price-come-back) (em inglês).

### Previous Day and Week High-Low Outcome Record (máximas e mínimas anteriores)

O preço ultrapassa a máxima ou a mínima de ontem. No fechamento do dia, já voltou para dentro ou continua fora? O painel conta os dois casos no seu gráfico e faz o mesmo com a máxima e a mínima da semana passada no fechamento da semana.

Ouro (OANDA), gráfico de 15 minutos, de 1º de junho de 2025 a 24 de dezembro de 2026: o preço superou 203 vezes a máxima do dia anterior. **Em 100 desses 203 dias, fechou de novo abaixo dela.** Jogue uma moeda 203 vezes e o normal é dar cara entre 88 e 115 vezes.

<a href='https://br.tradingview.com/script/FYIHt6Ta-Previous-Day-and-Week-High-Low-Outcome-Record-FibAlgo/'><img src='assets/previous-day-high-gold-coin-flip.png' alt='Ouro (OANDA), gráfico de 15 minutos, fechamentos diários, 399 dias de negociação de 1º de junho de 2025 a 24 de dezembro de 2026. O ouro superou 203 vezes a máxima do dia anterior e em 100 desses dias fechou de novo abaixo dela ou na linha. Em 203 lançamentos de uma moeda, costuma dar cara entre 88 e 115 vezes. Enquanto o ouro subia de 3.303 para 5.021: 46 de 116, caras: de 48 a 68. Enquanto caía de 5.015 para 3.626: 54 de 87, caras: de 35 a 52. Só depois dá para saber em que período você estava, então isto não é um sinal.' width='720'></a>

As duas metades pendem para lados opostos. Enquanto o ouro subia de 3.303 para 5.021, fechou de novo abaixo em 46 de 116 casos (caras: de 48 a 68). Enquanto caía de 5.015 para 3.626, em 54 de 87 (caras: de 35 a 52). Só depois dá para saber em que período você estava, então isto não é um sinal.

Somando a mínima de ontem e a máxima e a mínima da semana passada, o preço fechou de novo dentro **234 de 469 vezes**, quase exatamente a metade. “Dentro” quer dizer de novo abaixo de uma máxima, acima de uma mínima ou exatamente na linha. O painel não abrange tanto histórico de uma só vez, então fizemos duas leituras: uma com dados até 13 de março de 2026 e outra até 24 de dezembro de 2026. São 399 dias de negociação no total.

<p><a href='https://br.tradingview.com/script/FYIHt6Ta-Previous-Day-and-Week-High-Low-Outcome-Record-FibAlgo/'>Abrir no TradingView</a> · <a href='indicators/previous-day-week-high-low-outcome-record.pine'>Código</a> · <a href='https://fibalgo.com/pt/library/previous-day-and-week-high-low-outcome-record?utm_source=github&utm_medium=referral&utm_campaign=readme_pt'>Explicação em português</a></p>

<table>
<tr>
<td width='50%' valign='top'>
<a href='https://br.tradingview.com/script/Ehi8E9aQ-Measured-Move-Fibonacci-Extension-Zones-FibAlgo/'><img src='https://fibalgo.com/images/showcase/v2/measured-move-fibonacci-extension-zones-card-960.webp' alt='Measured Move and Fibonacci Extension Zones em um gráfico: pontos A, B e C e uma zona AB=CD acima do preço' width='100%'></a>
<p><b>Measured Move &amp; Fibonacci Extension Zones (AB=CD e extensões de Fibonacci)</b><br>Desenha uma zona onde o movimento AB=CD e uma extensão de Fibonacci coincidem no mesmo preço e o mercado já virou antes; se não coincidirem, desenha só uma linha AB=CD. Para cada zona, acompanha outra aleatória, da mesma largura e do mesmo lado do preço. O texto no gráfico mostra com que frequência o preço virou em cada uma. Se os dois números forem parecidos, nesse gráfico as zonas não acertaram mais que o acaso. São medições, não previsões.</p>
<p>Ouro, 15 minutos, até 24 de dezembro de 2026: o preço atingiu 25 das últimas 50 zonas e inverteu a direção em 11 (44%). Das zonas aleatórias, atingiu 22 e inverteu a direção em 7 (32%). São poucos casos. Com “Figures” em “Full table” e “Zones counted” em 500, entram as 187 zonas do gráfico: <b>46% contra 45%</b>. O plano gratuito carrega menos candles: você verá cerca de 45 zonas, e as duas porcentagens vão variar mais. Contamos uma reversão se, a partir do fechamento do candle que tocou a zona, o preço voltar 1 ATR antes de avançar mais 1 ATR. Se esse candle fechar além da borda oposta, não conta como reversão.</p>
<p><a href='https://br.tradingview.com/script/Ehi8E9aQ-Measured-Move-Fibonacci-Extension-Zones-FibAlgo/'>Abrir no TradingView</a> · <a href='indicators/measured-move-fibonacci-extension-zones.pine'>Código</a> · <a href='https://fibalgo.com/pt/library/measured-move-fibonacci-extension-zones?utm_source=github&utm_medium=referral&utm_campaign=readme_pt'>Explicação em português</a></p>
</td>
<td width='50%' valign='top'>
<a href='https://br.tradingview.com/script/XnzWnj5H-Wyckoff-Cause-and-Effect-Count-FibAlgo/'><img src='https://fibalgo.com/images/showcase/v2/wyckoff-cause-and-effect-count-card-960.webp' alt='Wyckoff Cause and Effect Count em um gráfico: um range marcado como Cause e uma faixa de alvos marcada como Effect' width='100%'></a>
<p><b>Wyckoff Cause and Effect Count (causa e efeito, ponto e figura)</b><br>Com a contagem de ponto e figura de Wyckoff, mede um range já encerrado e desenha a faixa de alvos resultante. Também acompanha um segundo alvo, à mesma distância no sentido contrário. O painel mostra com que frequência o preço chegou a cada um.</p>
<p>Ouro, 15 minutos, até 24 de dezembro de 2026: em 119 faixas de negociação, o preço atingiu o alvo da contagem em 61 e o alvo oposto em 68. Podia atingir os dois. Nos 77 casos em que atingiu só um, chegou 35 vezes ao da contagem e 42 ao oposto. O painel diz “gap could be chance” (a diferença pode ser obra do acaso).</p>
<p><a href='https://br.tradingview.com/script/XnzWnj5H-Wyckoff-Cause-and-Effect-Count-FibAlgo/'>Abrir no TradingView</a> · <a href='indicators/wyckoff-cause-and-effect-count.pine'>Código</a> · <a href='https://fibalgo.com/pt/library/wyckoff-cause-and-effect-count?utm_source=github&utm_medium=referral&utm_campaign=readme_pt'>Explicação em português</a></p>
</td>
</tr>
<tr>
<td width='50%' valign='top'>
<a href='https://br.tradingview.com/script/fsuwwORA-FibAlgo-Wyckoff-Nine-Tests/'><img src='https://fibalgo.com/images/showcase/v2/wyckoff-nine-tests-card-960.webp' alt='Wyckoff Nine Tests em um gráfico: tabela com nove testes de compra e nove de venda, e um clímax de venda marcado nos candles' width='100%'></a>
<p><b>Wyckoff Nine Tests (os nove testes de Wyckoff)</b><br>Pontua no gráfico os nove testes de compra e os nove de venda de Wyckoff, com painel e alertas.</p>
<p><a href='https://br.tradingview.com/script/fsuwwORA-FibAlgo-Wyckoff-Nine-Tests/'>Abrir no TradingView</a> · <a href='indicators/wyckoff-nine-tests.pine'>Código</a> · <a href='https://fibalgo.com/pt/library/wyckoff-nine-tests?utm_source=github&utm_medium=referral&utm_campaign=readme_pt'>Explicação em português</a></p>
</td>
<td width='50%' valign='top'>
<a href='https://br.tradingview.com/script/NgUIOUIH-FibAlgo-Closed-Candle-Fib-Zone-Lite/'><img src='https://fibalgo.com/images/showcase/v2/closed-candle-fib-zone-lite-card-960.webp' alt='Closed-Candle Fib Zone Lite em um gráfico: níveis de Fibonacci do último swing e candles marcados como Inside e Beyond' width='100%'></a>
<p><b>Closed-Candle Fib Zone Lite (retrações de Fibonacci)</b><br>Traça as retrações de Fibonacci no último swing confirmado. Marca cada candle fechado como Inside, ou como Beyond se ele fechou além do início do swing.</p>
<p><a href='https://br.tradingview.com/script/NgUIOUIH-FibAlgo-Closed-Candle-Fib-Zone-Lite/'>Abrir no TradingView</a> · <a href='indicators/closed-candle-fib-zone-lite.pine'>Código</a> · <a href='https://fibalgo.com/pt/library/closed-candle-fib-zone-lite?utm_source=github&utm_medium=referral&utm_campaign=readme_pt'>Explicação em português</a></p>
</td>
</tr>
<tr>
<td width='50%' valign='top'>
<a href='https://br.tradingview.com/script/5EVLqeu6-FibAlgo-Risk-Reward-Guardrail/'><img src='https://fibalgo.com/images/showcase/v2/risk-reward-guardrail-card-960.webp' alt='Risk and Reward Guardrail em um gráfico: preço de referência, stop loss em -1R e take profit em 1R, 2R e 3R' width='100%'></a>
<p><b>Risk &amp; Reward Guardrail (tamanho da posição e risco)</b><br><strong>No USDJPY, a taxa de câmbio padrão dá uma lotagem incorreta. No campo de conversão da moeda de cotação para USD, informe o valor de um iene em dólares.</strong> Calcula o tamanho da posição com o saldo da conta, o risco por operação e a distância até o stop. Mostra um limite de perda diária conforme a porcentagem que você escolher. Também marca o stop loss em -1R e os níveis de take profit em 1R, 2R e 3R, calculados com o ATR de candles fechados. Não lê suas operações reais nem dá sinais de compra ou venda. Se a conta ou o ativo não estiver em dólar, informe a taxa de câmbio nas configurações.</p>
<p><a href='https://br.tradingview.com/script/5EVLqeu6-FibAlgo-Risk-Reward-Guardrail/'>Abrir no TradingView</a> · <a href='indicators/risk-reward-guardrail.pine'>Código</a> · <a href='https://fibalgo.com/pt/library/risk-reward-guardrail?utm_source=github&utm_medium=referral&utm_campaign=readme_pt'>Explicação em português</a></p>
</td>
</tr>
</table>

Charts by TradingView

### Mais scripts de código aberto

- **Event Stats: Up-Rate After Events vs Base Rate (estatística de eventos)** ([Abrir no TradingView](https://br.tradingview.com/script/XTglp3NU-Event-Stats-Up-Rate-After-Events-vs-Base-Rate-History-Only/) · [Código](indicators/event-stats-up-rate.pine)): escolha um de três eventos, por exemplo o RSI voltar a ficar acima de 30. A tabela mostra o que o preço fez `h` candles depois (você define `h`), ao lado da média de todos os candles, e avisa quando a diferença pode ser obra do acaso. Inclui o candle aberto, então os números mais recentes podem mudar até ele fechar. É estatística, não um sinal nem uma previsão.

  Ouro, 15 minutos, até 24 de dezembro de 2026: dez candles depois de o RSI voltar a cruzar o nível 30 para cima, o preço estava mais alto em 42% de 237 casos, contra 48% para todos os candles. A queda média foi de 0,40 ATR, contra 0,08 ATR em todos os candles. O painel indica que a diferença entre os movimentos médios ficou fora do intervalo de 95%, não a diferença entre os percentuais de alta. Os outros dois eventos não se destacaram. Em três testes, um pode se destacar por acaso.

- **ClosedBarFib (biblioteca Pine)** ([Abrir no TradingView](https://br.tradingview.com/script/q6l3c7Mr-ClosedBarFib/) · [Código](libraries/closedbarfib.pine)): funções para trabalhar com Fibonacci em candles fechados: preço de cada nível, razão de retração, zona Inside ou Beyond e atualização do swing com pivôs alternados.

## Como usar

1. Abra o link do TradingView e adicione o indicador ao seu gráfico.
2. Ou abra aqui o arquivo `.pine`, copie o código para o Editor Pine do TradingView e clique em **Adicionar ao gráfico**.

## Mais conteúdo grátis

**Mais 29 indicadores grátis, de código fechado.** [Crie uma conta grátis na FibAlgo](https://fibalgo.com/pt/signup?plan=basic&utm_source=github&utm_medium=referral&utm_campaign=readme_pt) e abra todos pela [biblioteca](https://fibalgo.com/pt/library?utm_source=github&utm_medium=referral&utm_campaign=readme_pt); cada um tem uma explicação em português. Seis deles:

<table>
<tr>
<td width='33%' valign='top'>
<a href='https://fibalgo.com/pt/library/ict-order-blocks?utm_source=github&utm_medium=referral&utm_campaign=readme_pt&utm_content=ict-order-blocks'><img src='https://fibalgo.com/images/showcase/v2/ict-order-blocks-card-960.webp' alt='ICT Order Blocks em um gráfico: um order block de baixa e outro rompido que virou breaker block' width='100%'></a>
<p><a href='https://fibalgo.com/pt/library/ict-order-blocks?utm_source=github&utm_medium=referral&utm_campaign=readme_pt&utm_content=ict-order-blocks'><b>ICT Order Blocks</b></a><br>Detecta order blocks do ICT, transforma os que falham em breaker blocks, acompanha a mitigação e avalia a força de cada bloco.</p>
</td>
<td width='33%' valign='top'>
<a href='https://fibalgo.com/pt/library/ict-liquidity-levels?utm_source=github&utm_medium=referral&utm_campaign=readme_pt&utm_content=ict-liquidity-levels'><img src='https://fibalgo.com/images/showcase/v2/ict-liquidity-levels-card-960.webp' alt='ICT Liquidity Levels em um gráfico: linha de buy side, linha de sell side e duas mínimas iguais' width='100%'></a>
<p><a href='https://fibalgo.com/pt/library/ict-liquidity-levels?utm_source=github&utm_medium=referral&utm_campaign=readme_pt&utm_content=ict-liquidity-levels'><b>ICT Liquidity Levels</b></a><br>Mapeia liquidez buy side e sell side, máximas e mínimas iguais e varreduras de liquidez (sweeps), também de tempos gráficos maiores.</p>
</td>
<td width='33%' valign='top'>
<a href='https://fibalgo.com/pt/library/ict-market-structure?utm_source=github&utm_medium=referral&utm_campaign=readme_pt&utm_content=ict-market-structure'><img src='https://fibalgo.com/images/showcase/v2/ict-market-structure-card-960.webp' alt='ICT Market Structure em um gráfico: linhas de CHoCH, MSS e BOS, com pontos de swing marcados como LL, HL e HH' width='100%'></a>
<p><a href='https://fibalgo.com/pt/library/ict-market-structure?utm_source=github&utm_medium=referral&utm_campaign=readme_pt&utm_content=ict-market-structure'><b>ICT Market Structure</b></a><br>Marca break of structure (BOS), change of character (CHoCH) e market structure shift (MSS), com pontos de swing HH, HL, LH e LL.</p>
</td>
</tr>
<tr>
<td width='33%' valign='top'>
<a href='https://fibalgo.com/pt/library/ict-midnight-open?utm_source=github&utm_medium=referral&utm_campaign=readme_pt&utm_content=ict-midnight-open'><img src='https://fibalgo.com/images/showcase/v2/ict-midnight-open-card-960.webp' alt='ICT Midnight Open and True Day em um gráfico: linha do Midnight Open às 00:00 e linha do Globex Open às 18:00' width='100%'></a>
<p><a href='https://fibalgo.com/pt/library/ict-midnight-open?utm_source=github&utm_medium=referral&utm_campaign=readme_pt&utm_content=ict-midnight-open'><b>ICT Midnight Open &amp; True Day</b></a><br>Marca o Midnight Open das 00:00 no horário de Nova York, normalmente chamado de True Day Open no ICT, e o Globex Open das 18:00.</p>
</td>
<td width='33%' valign='top'>
<a href='https://fibalgo.com/pt/library/ict-killzones-sessions?utm_source=github&utm_medium=referral&utm_campaign=readme_pt&utm_content=ict-killzones-sessions'><img src='https://fibalgo.com/images/showcase/v2/ict-killzones-sessions-card-960.webp' alt='ICT Killzones and Sessions em um gráfico: caixas das killzones da Ásia, de Londres e da manhã de Nova York' width='100%'></a>
<p><a href='https://fibalgo.com/pt/library/ict-killzones-sessions?utm_source=github&utm_medium=referral&utm_campaign=readme_pt&utm_content=ict-killzones-sessions'><b>ICT Killzones &amp; Sessions</b></a><br>Desenha as killzones do ICT no horário de Nova York: Ásia 20:00–00:00, Londres 02:00–05:00, NY AM 08:30–11:00 e NY PM 13:30–16:00.</p>
</td>
<td width='33%' valign='top'>
<a href='https://fibalgo.com/pt/library/wyckoff-accumulation-distribution?utm_source=github&utm_medium=referral&utm_campaign=readme_pt&utm_content=wyckoff-accumulation-distribution'><img src='https://fibalgo.com/images/showcase/v2/wyckoff-accumulation-distribution-card-960.webp' alt='Wyckoff Accumulation and Distribution em um gráfico: range de acumulação após um clímax de venda' width='100%'></a>
<p><a href='https://fibalgo.com/pt/library/wyckoff-accumulation-distribution?utm_source=github&utm_medium=referral&utm_campaign=readme_pt&utm_content=wyckoff-accumulation-distribution'><b>Wyckoff Accumulation &amp; Distribution</b></a><br>Detecta esquemas de acumulação e distribuição de Wyckoff, marca eventos como SC, AR, ST, spring e SOS e acompanha as fases A a E.</p>
</td>
</tr>
</table>

Charts by TradingView. Os outros 23 incluem fair value gaps, opening gaps, Wyckoff VSA e mais.

- **Guias em português:** [Smart Money Concepts: order blocks, FVG e liquidez](https://fibalgo.com/pt/education/smart-money-concepts-trading?utm_source=github&utm_medium=referral&utm_campaign=readme_pt) · [Fibonacci no trading](https://fibalgo.com/pt/education/fibonacci-trading-strategy-complete-guide?utm_source=github&utm_medium=referral&utm_campaign=readme_pt) · [15 indicadores do TradingView, grátis e pagos](https://fibalgo.com/pt/education/best-tradingview-indicators-2025?utm_source=github&utm_medium=referral&utm_campaign=readme_pt)
- **Para praticar, sem cadastro:** [Simulador de trading](https://fibalgo.com/pt/tools/trading-simulator?utm_source=github&utm_medium=referral&utm_campaign=readme_pt) · [Qual é o gráfico verdadeiro?](https://fibalgo.com/pt/tools/chart-game?utm_source=github&utm_medium=referral&utm_campaign=readme_pt)
- **Em inglês, sem cadastro:** [Calculadora de lote e tamanho da posição](https://fibalgo.com/tools/position-size-calculator?utm_source=github&utm_medium=referral&utm_campaign=readme_pt) (contas em dólar) · [Lote de ouro, XAUUSD](https://fibalgo.com/tools/gold-lot-size-calculator?utm_source=github&utm_medium=referral&utm_campaign=readme_pt) · [Valor do pip](https://fibalgo.com/tools/pip-value-calculator?utm_source=github&utm_medium=referral&utm_campaign=readme_pt) · [Relatório COT](https://fibalgo.com/tools/cot-report?utm_source=github&utm_medium=referral&utm_campaign=readme_pt), com [dados e código em Python](https://github.com/FibAlgo/cot-index)
- **Python, em inglês:** [Backtest de ICT / SMC](https://github.com/FibAlgo/smart-money-concepts-backtest): compare order blocks, varreduras de liquidez, breaker blocks e OTE com um cara ou coroa. Use seu CSV do TradingView ou MetaTrader 5. Para a divergência SMT, use dois gráficos.
- **Python, em inglês:** [Análise técnica contra cara ou coroa](https://github.com/FibAlgo/technical-analysis-vs-coin-flip): quantas vezes o RSI, o MACD, os padrões de candles e as figuras gráficas acertaram em taxas de câmbio desde 1974. Você também pode testar a sua própria regra.
- **Código aberto, em inglês:** [Calculadora de lote](https://github.com/FibAlgo/position-size-calculator): um único arquivo HTML que funciona offline, com versão em Python · [Simulador de desafios de prop firms](https://github.com/FibAlgo/prop-firm-simulator): a sua chance de passar em 44 desafios, em um único arquivo Python · [Alertas do TradingView no Telegram](https://github.com/FibAlgo/tradingview-telegram-alerts): cole o JSON ou use um Cloudflare Worker, sem servidor próprio · [Verificador de atualizações do Pine Script](https://github.com/FibAlgo/pine-script-update-check): quais configurações dos seus usuários voltam ao padrão quando você atualiza o seu script, medido no TradingView

Antes de pagar qualquer coisa: [como conferir quem somos e as condições de reembolso](https://fibalgo.com/pt/trust?utm_source=github&utm_medium=referral&utm_campaign=readme_pt).

## Comentários

Achou um erro no código, um rótulo errado ou uma descrição confusa? Abra uma issue, em português ou em inglês. Informe o ativo e o tempo gráfico e, se puder, inclua uma captura de tela.

Se for útil para você, deixe uma estrela: ela ajuda outros traders a encontrar o repositório.

## Licença

[Mozilla Public License 2.0](LICENSE). © FibAlgo.
