# FibAlgo: indicadores grátis para TradingView (código aberto, Pine Script v6)

[English](README.md) · [Español](README.es.md) · **Português** · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md)

Oito indicadores de código aberto e uma biblioteca, todos em Pine Script v6. A [FibAlgo](https://br.tradingview.com/u/FibAlgo/) publica esses scripts no TradingView com a licença MPL-2.0. Se o código daqui for diferente do que está no TradingView, vale o do TradingView.

Material educativo, não é recomendação de investimento. Nem todos os scripts usam só candles fechados: leia os comentários no início do código e a descrição no TradingView.

## Indicadores de código aberto

<table>
<tr>
<td width='50%' valign='top'>
<a href='https://br.tradingview.com/script/5EVLqeu6-FibAlgo-Risk-Reward-Guardrail/'><img src='https://fibalgo.com/images/showcase/v2/risk-reward-guardrail-card-960.webp' alt='Risk and Reward Guardrail em um gráfico: preço de referência, stop em -1R e níveis 1R, 2R e 3R' width='100%'></a>
<p><b>Risk &amp; Reward Guardrail (tamanho da posição e risco)</b><br>Calcula o tamanho da posição com o saldo da conta, o risco por operação e a distância até o stop. Mostra um limite de perda diária conforme a porcentagem que você escolher e marca 1R, 2R e 3R com o ATR de candles fechados. Não lê suas operações reais nem dá sinais de compra ou venda. Se a conta ou o ativo não estiver em dólar, informe a taxa de câmbio nas configurações.</p>
<p><a href='https://br.tradingview.com/script/5EVLqeu6-FibAlgo-Risk-Reward-Guardrail/'>Abrir no TradingView</a> · <a href='indicators/risk-reward-guardrail.pine'>Código</a> · <a href='https://fibalgo.com/pt/library/risk-reward-guardrail?utm_source=github&utm_medium=referral&utm_campaign=readme_pt'>Explicação em português</a></p>
</td>
<td width='50%' valign='top'>
<a href='https://br.tradingview.com/script/fsuwwORA-FibAlgo-Wyckoff-Nine-Tests/'><img src='https://fibalgo.com/images/showcase/v2/wyckoff-nine-tests-card-960.webp' alt='Wyckoff Nine Tests em um gráfico: tabela com nove testes de compra e nove de venda, e um clímax de venda marcado nos candles' width='100%'></a>
<p><b>Wyckoff Nine Tests (os nove testes de Wyckoff)</b><br>Pontua no gráfico os nove testes de compra e os nove de venda de Wyckoff, com painel e alertas.</p>
<p><a href='https://br.tradingview.com/script/fsuwwORA-FibAlgo-Wyckoff-Nine-Tests/'>Abrir no TradingView</a> · <a href='indicators/wyckoff-nine-tests.pine'>Código</a> · <a href='https://fibalgo.com/pt/library/wyckoff-nine-tests?utm_source=github&utm_medium=referral&utm_campaign=readme_pt'>Explicação em português</a></p>
</td>
</tr>
<tr>
<td width='50%' valign='top'>
<a href='https://br.tradingview.com/script/NgUIOUIH-FibAlgo-Closed-Candle-Fib-Zone-Lite/'><img src='https://fibalgo.com/images/showcase/v2/closed-candle-fib-zone-lite-card-960.webp' alt='Closed-Candle Fib Zone Lite em um gráfico: níveis de Fibonacci do último swing e candles marcados como Inside e Beyond' width='100%'></a>
<p><b>Closed-Candle Fib Zone Lite (retrações de Fibonacci)</b><br>Traça as retrações de Fibonacci no último swing confirmado. Marca cada candle fechado como Inside, ou como Beyond se ele fechou além do início do swing.</p>
<p><a href='https://br.tradingview.com/script/NgUIOUIH-FibAlgo-Closed-Candle-Fib-Zone-Lite/'>Abrir no TradingView</a> · <a href='indicators/closed-candle-fib-zone-lite.pine'>Código</a> · <a href='https://fibalgo.com/pt/library/closed-candle-fib-zone-lite?utm_source=github&utm_medium=referral&utm_campaign=readme_pt'>Explicação em português</a></p>
</td>
<td width='50%' valign='top'>
<a href='https://br.tradingview.com/script/FYIHt6Ta-Previous-Day-and-Week-High-Low-Outcome-Record-FibAlgo/'><img src='https://fibalgo.com/images/showcase/v2/previous-day-and-week-high-low-outcome-record-card-960.webp' alt='Previous Day and Week High-Low Outcome Record em um gráfico: uma máxima diária varrida e uma mínima diária rompida' width='100%'></a>
<p><b>Previous Day and Week High-Low Outcome Record (máximas e mínimas anteriores)</b><br>Registra se o preço varreu (Swept) ou rompeu (Broke) a máxima e a mínima do dia e da semana anteriores. Quem decide é o fechamento do dia ou da semana em andamento.</p>
<p><a href='https://br.tradingview.com/script/FYIHt6Ta-Previous-Day-and-Week-High-Low-Outcome-Record-FibAlgo/'>Abrir no TradingView</a> · <a href='indicators/previous-day-week-high-low-outcome-record.pine'>Código</a> · <a href='https://fibalgo.com/pt/library/previous-day-and-week-high-low-outcome-record?utm_source=github&utm_medium=referral&utm_campaign=readme_pt'>Explicação em português</a></p>
</td>
</tr>
<tr>
<td width='50%' valign='top'>
<a href='https://br.tradingview.com/script/Ehi8E9aQ-Measured-Move-Fibonacci-Extension-Zones-FibAlgo/'><img src='https://fibalgo.com/images/showcase/v2/measured-move-fibonacci-extension-zones-card-960.webp' alt='Measured Move and Fibonacci Extension Zones em um gráfico: pontos A, B e C e uma zona AB=CD acima do preço' width='100%'></a>
<p><b>Measured Move &amp; Fibonacci Extension Zones (AB=CD e extensões de Fibonacci)</b><br>Usa três pontos de virada confirmados: A, B e C. Só sombreia uma zona onde o movimento AB=CD e uma extensão de Fibonacci coincidem em um ponto de virada anterior a A; se não, desenha uma única linha AB=CD. São medições, não previsões.</p>
<p><a href='https://br.tradingview.com/script/Ehi8E9aQ-Measured-Move-Fibonacci-Extension-Zones-FibAlgo/'>Abrir no TradingView</a> · <a href='indicators/measured-move-fibonacci-extension-zones.pine'>Código</a> · <a href='https://fibalgo.com/pt/library/measured-move-fibonacci-extension-zones?utm_source=github&utm_medium=referral&utm_campaign=readme_pt'>Explicação em português</a></p>
</td>
<td width='50%' valign='top'>
<a href='https://br.tradingview.com/script/XnzWnj5H-Wyckoff-Cause-and-Effect-Count-FibAlgo/'><img src='https://fibalgo.com/images/showcase/v2/wyckoff-cause-and-effect-count-card-960.webp' alt='Wyckoff Cause and Effect Count em um gráfico: um range marcado como Cause e uma faixa de alvos marcada como Effect' width='100%'></a>
<p><b>Wyckoff Cause and Effect Count (causa e efeito, ponto e figura)</b><br>Encontra trading ranges já encerrados e transforma a contagem de ponto e figura em uma faixa de alvos, do mais próximo ao mais distante.</p>
<p><a href='https://br.tradingview.com/script/XnzWnj5H-Wyckoff-Cause-and-Effect-Count-FibAlgo/'>Abrir no TradingView</a> · <a href='indicators/wyckoff-cause-and-effect-count.pine'>Código</a> · <a href='https://fibalgo.com/pt/library/wyckoff-cause-and-effect-count?utm_source=github&utm_medium=referral&utm_campaign=readme_pt'>Explicação em português</a></p>
</td>
</tr>
</table>

Charts by TradingView

### Mais scripts de código aberto

- **ICT Session Killzones & Sweep Outcome Record (killzones do ICT)** ([Abrir no TradingView](https://br.tradingview.com/script/vfbJz2cM-ICT-Session-Killzones-Sweep-Outcome-Record-FibAlgo/) · [Código](indicators/ict-session-killzones-sweep-outcome-record.pine)): desenha as killzones da Ásia, de Londres e de Nova York com a máxima e a mínima de cada uma. Conta quantas vezes Londres varreu a máxima ou a mínima da Ásia e quantas vezes Nova York varreu as de Londres. Quando só um lado foi varrido, conta também quantas vezes a sessão acabou fechando dentro do range da sessão anterior. Precisa de um gráfico de 1 hora ou menor. Usa só candles fechados e não dá sinais de compra ou venda.
- **Event Stats: Up-Rate After Events vs Base Rate (estatística de eventos)** ([Abrir no TradingView](https://br.tradingview.com/script/XTglp3NU-Event-Stats-Up-Rate-After-Events-vs-Base-Rate-History-Only/) · [Código](indicators/event-stats-up-rate.pine)): conta quantas vezes o evento que você escolher apareceu no gráfico e o que o preço fez `h` candles depois (você define `h`), e compara com todos os candles. Mede os movimentos em ATR e dá a porcentagem de altas com um intervalo de Wilson de 95%. Inclui o candle aberto, então os números mais recentes podem mudar até ele fechar. É estatística, não um sinal nem uma previsão.
- **ClosedBarFib (biblioteca Pine)** ([Abrir no TradingView](https://br.tradingview.com/script/q6l3c7Mr-ClosedBarFib/) · [Código](libraries/closedbarfib.pine)): funções para trabalhar com Fibonacci em candles fechados: preço de cada nível, razão de retração, zona Inside ou Beyond e atualização do swing com pivôs alternados.

## Como usar

1. Abra o link do TradingView e adicione o indicador ao seu gráfico.
2. Ou abra aqui o arquivo `.pine`, copie o código para o Editor Pine do TradingView e clique em **Adicionar ao gráfico**.

## Mais conteúdo grátis

- **Mais 29 indicadores grátis, de código fechado:** estrutura de mercado, order blocks, FVG, varreduras de liquidez, fases de Wyckoff e outros. [Crie uma conta grátis na FibAlgo](https://fibalgo.com/pt/signup?plan=basic&utm_source=github&utm_medium=referral&utm_campaign=readme_pt) e abra todos pela [biblioteca](https://fibalgo.com/pt/library?utm_source=github&utm_medium=referral&utm_campaign=readme_pt). Cada um tem uma explicação em português.
- **Guias em português:** [Smart Money Concepts: order blocks, FVG e liquidez](https://fibalgo.com/pt/education/smart-money-concepts-trading?utm_source=github&utm_medium=referral&utm_campaign=readme_pt) · [Fibonacci no trading](https://fibalgo.com/pt/education/fibonacci-trading-strategy-complete-guide?utm_source=github&utm_medium=referral&utm_campaign=readme_pt) · [15 indicadores do TradingView, grátis e pagos](https://fibalgo.com/pt/education/best-tradingview-indicators-2025?utm_source=github&utm_medium=referral&utm_campaign=readme_pt)
- **Para praticar, sem cadastro:** [Simulador de trading](https://fibalgo.com/pt/tools/trading-simulator?utm_source=github&utm_medium=referral&utm_campaign=readme_pt) · [Qual é o gráfico verdadeiro?](https://fibalgo.com/pt/tools/chart-game?utm_source=github&utm_medium=referral&utm_campaign=readme_pt)
- **Em inglês, sem cadastro:** [Calculadora de lote e tamanho da posição](https://fibalgo.com/tools/position-size-calculator?utm_source=github&utm_medium=referral&utm_campaign=readme_pt) (contas em dólar) · [Lote de ouro, XAUUSD](https://fibalgo.com/tools/gold-lot-size-calculator?utm_source=github&utm_medium=referral&utm_campaign=readme_pt) · [Valor do pip](https://fibalgo.com/tools/pip-value-calculator?utm_source=github&utm_medium=referral&utm_campaign=readme_pt) · [Relatório COT](https://fibalgo.com/tools/cot-report?utm_source=github&utm_medium=referral&utm_campaign=readme_pt), com [dados e código em Python](https://github.com/FibAlgo/cot-index)
- **Python, em inglês:** [Análise técnica contra cara ou coroa](https://github.com/FibAlgo/technical-analysis-vs-coin-flip): quantas vezes o RSI, o MACD, os padrões de candles e as figuras gráficas acertaram em taxas de câmbio desde 1974. Você também pode testar a sua própria regra.

Antes de pagar qualquer coisa: [como conferir quem somos e as condições de reembolso](https://fibalgo.com/pt/trust?utm_source=github&utm_medium=referral&utm_campaign=readme_pt).

## Comentários

Achou um erro no código, um rótulo errado ou uma descrição confusa? Abra uma issue, em português ou em inglês. Informe o ativo e o tempo gráfico e, se puder, inclua uma captura de tela.

Se for útil para você, deixe uma estrela: ela ajuda outros traders a encontrar o repositório.

## Licença

[Mozilla Public License 2.0](LICENSE). © FibAlgo.
