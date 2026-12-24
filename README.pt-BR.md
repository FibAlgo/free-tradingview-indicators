# FibAlgo: indicadores grátis para TradingView (código aberto, Pine Script v6)

[English](README.md) · [Español](README.es.md) · **Português** · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md)

Indicadores grátis de código aberto e uma biblioteca, todos em Pine Script v6. A [FibAlgo](https://br.tradingview.com/u/FibAlgo/) publica esses scripts no TradingView com a licença MPL-2.0.

**Quatro indicadores SMC com código aberto:** ICT Order Blocks, Fair Value Gaps, Liquidity Levels e Market Structure. Testamos a ideia por trás de cada um em taxas de câmbio reais, ao lado de mercados inventados em que um cara ou coroa decide cada movimento. Order blocks, fair value gaps e varreduras de liquidez não se saíram melhor do que o cara ou coroa. Os rompimentos de estrutura, sim, em taxas semanais do dólar desde 1974, mas a maior parte dessa vantagem vem de antes de 1999.

**Outros quatro indicadores incluem um grupo de controle.** Previous Day and Week compara o resultado com um cara ou coroa; Measured Move, com uma zona aleatória; Wyckoff Cause and Effect, com um alvo à mesma distância no sentido contrário; e Event Stats, com a média de todos os candles.

**Tudo o que está neste repositório é grátis, e você não precisa de conta na FibAlgo.** Temos também **mais indicadores grátis**, entre eles killzones, Silver Bullet e acumulação de Wyckoff. O código deles é fechado, e eles abrem na [biblioteca de indicadores do nosso site](https://fibalgo.com/pt/library?utm_source=github&utm_medium=referral&utm_campaign=readme_pt&utm_content=readme-top) com uma [conta grátis](https://fibalgo.com/pt/signup?plan=basic&utm_source=github&utm_medium=referral&utm_campaign=readme_pt&utm_content=readme-top): um e-mail e um código de 6 dígitos, sem senha. Também vendemos indicadores pagos.

Material educativo, não é recomendação de investimento.

## Indicadores de código aberto

### ICT Session Killzones & Sweep Outcome Record (killzones do ICT)

Em um gráfico de 1 hora do ouro com 1.027 dias de negociação, Londres varreu só um lado da faixa da Ásia **805 vezes**. Às 05:00 de Nova York, no fim da killzone de Londres, o preço já estava de volta à faixa em **38%** desses casos. Com as mesmas janelas deslocadas para outros três momentos do dia, o resultado foi de 39%, 38% e 48%.

<a href='https://br.tradingview.com/script/vfbJz2cM-ICT-Session-Killzones-Sweep-Outcome-Record-FibAlgo/'><img src='assets/killzone-or-just-the-clock.webp' alt='Vídeo sem som de 25 segundos: é a killzone ou é só o horário? Em um gráfico de 1 hora do ouro, Londres varre a máxima da faixa da Ásia e às 05:00 de Nova York o preço está de volta à faixa. Isso aconteceu em 38% de 805 varreduras de um único lado. As mesmas caixas em outros três horários do dia: 39%, 38% e 48%. No ouro, no EURUSD e no GBPUSD, a killzone nunca teve a maior porcentagem. Os últimos segundos mostram a única configuração a mudar no seu gráfico. Não é uma taxa de acerto.' width='800'></a>

25 segundos, sem som, com textos em inglês. Você pode compartilhar [o vídeo em MP4](https://github.com/FibAlgo/free-tradingview-indicators/raw/media/killzone-or-just-the-clock.mp4) ou [os três mercados em uma imagem](assets/killzone-three-markets-gold-eurusd-gbpusd.png).

O indicador conta esses casos no seu gráfico e mostra o resultado em uma tabela. Também compara Nova York com Londres. Use um gráfico de 1 hora ou menos. Só considera candles fechados e não dá sinais de compra ou venda.

[Abrir no TradingView](https://br.tradingview.com/script/vfbJz2cM-ICT-Session-Killzones-Sweep-Outcome-Record-FibAlgo/) · [Código](indicators/ict-session-killzones-sweep-outcome-record.pine)

**A killzone é especial ou acontece o mesmo em outros horários?** Contamos nos gráficos de 1 hora da OANDA do ouro (`OANDA:XAUUSD`), do EURUSD e do GBPUSD, cerca de 1.030 dias de negociação cada um, até 24 de dezembro de 2026. Depois colocamos o indicador em outros três fusos horários e contamos de novo. Assim as janelas da Ásia, de Londres e de Nova York vão em bloco para outro momento do dia: 02:00–05:00 em Tóquio são 12:00–15:00 em Nova York. As janelas mantêm os nomes. Quando Londres varreu um único lado da faixa da Ásia, o preço estava de volta à faixa no fim da janela de Londres nesta porcentagem dos casos:

| Fuso horário na configuração | Janela de Londres (horário de inverno de Nova York) | Ouro | EURUSD | GBPUSD |
|---|---|---:|---:|---:|
| `America/New_York` | **02:00–05:00, a killzone** | **38%** de 805 | **36%** de 745 | **28%** de 712 |
| `America/Los_Angeles` | 05:00–08:00 | 39% de 819 | 28% de 878 | 32% de 863 |
| `Asia/Tokyo` | 12:00–15:00 | 38% de 616 | 37% de 649 | 35% de 675 |
| `Asia/Dubai` | 17:00–20:00 | 48% de 507 | 42% de 459 | 46% de 467 |

**A killzone não teve a maior porcentagem em nenhum dos três mercados.** Na linha “London > NY” do indicador (Nova York varreu um único lado da faixa de Londres) também não: na killzone, 32% no ouro, 35% no EURUSD e 35% no GBPUSD; nos outros horários, entre 24% e 45%. Não são taxas de acerto, nem no sentido contrário: conta-se onde o preço fechou, não quanto ele andou. A última linha da tabela acima também não é uma killzone melhor: das 17:00 às 20:00 é o horário calmo logo depois do fechamento diário, e o ouro não é negociado das 17:00 às 18:00, então no inverno essa janela tem só dois candles de 1 hora.

**Teste no seu gráfico:** adicione o indicador a um gráfico de 1 hora, abra as configurações e digite em “Time zone for all windows” um fuso horário da tabela acima, exatamente como está escrito. Isso muda o horário, não o mercado. Para cada fuso, veja na tabela do indicador a linha “Asia > London” (Londres varreu a faixa da Ásia), coluna “One side, closed back in”. Tóquio e Dubai não têm horário de verão, então, no verão de Nova York, as janelas dessas duas cidades caem uma hora mais tarde: das 13:00 às 16:00 e das 18:00 às 21:00. O plano gratuito carrega cerca de 210 dias de negociação no gráfico de 1 hora e cerca de 55 no de 15 minutos, então os seus números não serão iguais aos nossos. É uma verificação rápida, não uma prova.

**A sua porcentagem é mais do que sorte?** [Teste com os seus próprios candles no navegador](https://fibalgo.github.io/smart-money-concepts-backtest/) (em inglês), sem instalar nada. A página mede com que frequência o preço fecha de novo dentro da faixa da Ásia quando Londres varre um único lado dela: primeiro nos seus candles, depois em mercados inventados em que só o acaso decide. Você precisa de um CSV com candles de 1 hora ou menos: o MetaTrader 5 exporta de graça, o TradingView a partir do plano Plus, e a página mostra como. Com um arquivo do MetaTrader, escolha também o fuso horário dele na página; sem isso, os resultados das killzones não aparecem. Ainda não tem um arquivo? O gráfico inventado da página mostra como é um resultado. O seu arquivo não sai do seu dispositivo.

### ICT Order Blocks

Um order block é o último candle no sentido contrário antes de um movimento forte. Este indicador desenha uma caixa na altura do corpo desse candle, sem os pavios, e dá a ela até cinco estrelas. Se depois um candle fecha do outro lado da caixa, ela vira um breaker block. As estrelas e a porcentagem logo abaixo avaliam o candle forte: o tamanho, se tem pouco pavio, se deixou um fair value gap e se teve volume alto. **80% é uma pontuação, não 80% de chance de o bloco segurar.**

<a href='https://br.tradingview.com/script/TTeQ7rTf-FibAlgo-ICT-Order-Blocks/'><img src='https://fibalgo.com/images/showcase/v2/ict-order-blocks-card-960.webp' alt='ICT Order Blocks em um gráfico: um order block de baixa e outro rompido que virou breaker block' width='720'></a>

[Abrir no TradingView](https://br.tradingview.com/script/TTeQ7rTf-FibAlgo-ICT-Order-Blocks/) · [Código](indicators/ict-order-blocks.pine) · [Explicação em português](https://fibalgo.com/pt/library/ict-order-blocks?utm_source=github&utm_medium=referral&utm_campaign=readme_pt&utm_content=order-blocks)

**Quando você vê a caixa? Só depois que o candle forte fecha.** Forte quer dizer que o corpo dele é maior do que a amplitude média dos candles (ATR de 14 candles). Ele também precisa fechar além do order block. A caixa começa no próprio order block, de um a dez candles antes. Por isso, nos candles passados parece que a caixa sempre esteve ali, mas naquele momento ninguém podia vê-la. As estrelas ficam definitivas quando o candle seguinte fecha. Até lá, vêm seguidas de um +: ainda podem subir, mas não cair. Se um pavio entra na caixa, conta como toque; se um candle fecha do outro lado (abaixo de um bloco de alta), como rompimento. O código nunca olha para a frente: em cada passo usa só candles já fechados, e não usa outros tempos gráficos. **Não julgue os blocos pelo histórico do gráfico:** ele mostra no máximo dez caixas. As mais antigas somem, e um breaker block também, quando um candle o atravessa e fecha do outro lado. Os order blocks que você ainda vê são os que não foram rompidos; as contagens abaixo incluem também os rompidos.

<a href='https://br.tradingview.com/script/TTeQ7rTf-FibAlgo-ICT-Order-Blocks/'><img src='assets/order-block-when-you-see-the-box.png' alt='Quando você vê um order block no gráfico pela primeira vez? Ouro, 1 hora, 13 de novembro de 2026. A caixa começa no order block, mas só é desenhada quatro candles depois, quando o candle forte fecha. O trecho entre os dois é preenchido depois. As estrelas ficam definitivas um candle mais tarde: três estrelas com um + viraram quatro. Por padrão, a caixa pode começar de 1 a 10 candles atrás. As estrelas são uma pontuação de até 5, não uma probabilidade.' width='720'></a>

Um exemplo real em um gráfico de 1 hora do ouro (OANDA), com os textos em inglês. O candle azul abriu à 01:00 UTC de 13 de novembro de 2026. Os candles brancos subiram e os cinza caíram. Este bloco não durou: mais tarde, um candle fechou abaixo dele e a caixa virou um breaker block. Essa parte não aparece na imagem.

**Os order blocks seguram mais do que outras zonas? Nestas duas contagens não aparece uma diferença clara.** O Trading Edge Journal contou 11.282 order blocks em futuros do S&P 500 (ES) de 5 minutos: 69,1% seguraram no primeiro toque, contra 68,8% das zonas aleatórias da mesma altura. Segurar quer dizer que o preço se afastou uma vez a altura do bloco antes de um candle fechar do outro lado. Nós usamos outra regra, com taxas de câmbio semanais desde 1974: o preço voltou a um order block 2.461 vezes e em 30,4% dos casos fez uma nova máxima antes de cair abaixo do bloco (nos de baixa, o contrário). Mercados inventados em que só o acaso decide dão de 27,9% a 31,3%. Nenhuma das duas contagens usa as regras exatas deste indicador, e nenhum destes números é uma taxa de acerto. Compare cada um apenas com o seu próprio grupo de controle. [Mais contagens, a maioria de outros autores (em inglês)](https://github.com/FibAlgo/smart-money-concepts-backtest/blob/main/WHO-TESTED-ICT.md) · [Teste order blocks no seu próprio gráfico (em inglês)](https://fibalgo.github.io/smart-money-concepts-backtest/)

**As estrelas dizem quais blocos seguram?** Na nossa contagem, isso não aparece. Aplicamos as regras deste indicador a candles semanais de sete taxas de câmbio do dólar (Federal Reserve, as mais antigas desde 1974). Quando o preço voltou a um bloco de alta, com que frequência fez uma nova máxima antes de cair abaixo do bloco? Nos de baixa, conta-se o contrário.

| Estrelas | Casos | Nova máxima primeiro | O normal por puro acaso |
|---|---:|---:|---:|
| 4 ou 5 | 1.517 | 13,2% | de 11,2% a 14,9% |
| 1 a 3 | 118 | 15,3% | de 7,5% a 19,4% |
| Diferença | | −2,1 pontos | de −6,8 a +5,8 pontos |

“O normal” quer dizer em 95 de cada 100 mercados inventados em que uma moeda decide cada movimento. **Não são taxas de acerto:** a máxima anterior está longe e o outro lado do bloco, perto. Ter menos estrelas também não é melhor: com as taxas do Banco Central Europeu desde 1999, a diferença foi no sentido contrário, também dentro do que o acaso dá.

**O que esta contagem não consegue dizer:** ainda pode haver uma diferença de poucos pontos escondida. As taxas de câmbio não têm volume, então essa parte das estrelas não foi testada. Ficam de fora os blocos que o preço tocou antes de as estrelas serem definitivas, entre eles 428 dos 557 com 1 a 3 estrelas. Ouro, ações e gráficos intradiários também não entram. Não compare estes números com os 30,4% acima, porque as regras são diferentes. Você pode repetir esta contagem com [order_block_stars.py](https://github.com/FibAlgo/smart-money-concepts-backtest/blob/main/order_block_stars.py) (em inglês).

**Por que o TradingView mostra o código como protegido?** O TradingView não permite mudar isso depois que o script é publicado. O código daqui é idêntico, letra por letra, ao da versão 3 de lá.

**Os três seguintes também têm código aberto:** [Fair Value Gaps](#ict-fair-value-gaps) · [Liquidity Levels](#ict-liquidity-levels) · [Market Structure](#ict-market-structure)

### ICT Fair Value Gaps

Quando o preço anda rápido, os pavios do primeiro e do terceiro candle não chegam a se tocar. O indicador desenha uma caixa sobre esse espaço: BISI quando é de alta, SIBI quando é de baixa, com uma linha tracejada no meio (CE). A caixa fica mais clara quando o preço chega ao meio. Se um candle fecha além do lado oposto, ela vira um gap invertido (IFVG).

<a href='https://br.tradingview.com/script/SoBOPZzT-FibAlgo-ICT-Fair-Value-Gaps/'><img src='https://fibalgo.com/images/showcase/v2/ict-fair-value-gaps-card-960.webp' alt='ICT Fair Value Gaps em um gráfico: um gap de baixa acima do preço e um de alta abaixo' width='720'></a>

[Abrir no TradingView](https://br.tradingview.com/script/SoBOPZzT-FibAlgo-ICT-Fair-Value-Gaps/) · [Código](indicators/ict-fair-value-gaps.pine) · [Explicação em português](https://fibalgo.com/pt/library/ict-fair-value-gaps?utm_source=github&utm_medium=referral&utm_campaign=readme_pt&utm_content=fair-value-gaps)

**Quando a caixa é definitiva?** Ela aparece quando o terceiro candle fecha. Como começa no primeiro, no histórico do gráfico parece dois candles mais antiga do que foi. Depois disso, o topo e o fundo dela não mudam mais, e nada no código usa um candle posterior. **Mas não julgue os gaps pelo histórico do gráfico.** Só ficam as 20 caixas mais recentes de cada tipo, e um IFVG some quando um candle fecha atravessando-o no sentido contrário. A nova cor cobre a caixa inteira, então parece que ela foi um IFVG desde o começo.

<a href='https://br.tradingview.com/script/SoBOPZzT-FibAlgo-ICT-Fair-Value-Gaps/'><img src='assets/fair-value-gap-when-you-see-the-box.png' alt='Quando você vê um fair value gap no gráfico pela primeira vez? Ouro, 1 hora, 13 de novembro de 2026. A caixa começa no primeiro de três candles, mas só é desenhada quando o terceiro fecha, dois candles depois. O trecho entre os dois é acrescentado depois. Três candles mais tarde o preço tocou a linha tracejada no meio e a caixa ficou mais clara.' width='720'></a>

Um exemplo real em um gráfico de 1 hora do ouro (OANDA), com os textos em inglês. O candle azul abriu às 02:00 UTC de 13 de novembro de 2026. Os candles brancos subiram e os cinza caíram. Este gap não segurou: oito candles depois de a caixa aparecer, um candle fechou abaixo dela e ela virou um IFVG. Essa parte não aparece na imagem.

**Os gaps são preenchidos mais vezes do que por acaso?** Na nossa contagem, não. Em sete taxas de câmbio do dólar, as mais antigas desde 1974, 79,2% de 7.998 gaps semanais foram totalmente preenchidos em até um ano. Em mercados inventados em que só o acaso decide, são de 80,5% a 84,5%. Só os anos antes de 1999 ficaram abaixo: em uma segunda série de taxas, que começa em 1999, 83,0% foram preenchidos, e o acaso dá de 79,8% a 84,8%. Preenchido quer dizer que o preço tocou o lado oposto do gap; o indicador espera um candle fechar além dele. 79,2% não é a chance de uma operação dar certo: só diz quantas vezes o preço voltou. A contagem não inclui ouro, ações nem gráficos intradiários. [Como contamos (em inglês)](https://github.com/FibAlgo/smart-money-concepts-backtest#what-exactly-is-counted) · [Quem mais já mediu (em inglês)](https://github.com/FibAlgo/smart-money-concepts-backtest/blob/main/WHO-TESTED-ICT.md#fair-value-gaps)

O TradingView mostra o código como protegido; o daqui é o mesmo da versão 3 de lá.

### ICT Liquidity Levels

Muitas ordens stop ficam logo acima das máximas anteriores e logo abaixo das mínimas anteriores. O indicador desenha uma linha em cada uma: BSL em uma máxima de swing, SSL em uma mínima de swing, e EQH ou EQL quando duas ficam quase no mesmo preço. Se um pavio passa da linha e o candle fecha de novo do lado de onde veio, é uma varredura: a linha fica cinza e recebe um ×. Se um candle fecha além da linha, a linha some. Em gráficos abaixo de 1 hora você também vê os níveis do gráfico de 1 hora.

<a href='https://br.tradingview.com/script/Ian8gdjt-FibAlgo-ICT-Liquidity-Levels/'><img src='https://fibalgo.com/images/showcase/v2/ict-liquidity-levels-card-960.webp' alt='ICT Liquidity Levels em um gráfico: linha de buy side, linha de sell side e duas mínimas iguais' width='720'></a>

[Abrir no TradingView](https://br.tradingview.com/script/Ian8gdjt-FibAlgo-ICT-Liquidity-Levels/) · [Código](indicators/ict-liquidity-levels.pine) · [Explicação em português](https://fibalgo.com/pt/library/ict-liquidity-levels?utm_source=github&utm_medium=referral&utm_campaign=readme_pt&utm_content=liquidity-levels)

**Quando uma linha é definitiva?** Uma máxima de swing precisa de cinco máximas mais baixas de cada lado, então a linha aparece cinco candles depois da máxima, embora comece nela. Nos níveis do gráfico de 1 hora, são candles de 1 hora: em um gráfico de 5 minutos, essa linha aparece mais de cinco horas depois da máxima. Uma varredura é marcada quando o candle dela fecha. **Não julgue os níveis pelo histórico do gráfico:** as linhas que o preço cruzou no fechamento já sumiram, e só ficam 20 de cada lado, mais 10 do gráfico de 1 hora. No código você vai ver `lookahead_on`, que pode deixar um script enxergar o futuro. Aqui ele é usado junto com `[1]`, então só lê candles já fechados do tempo gráfico maior.

<a href='https://br.tradingview.com/script/Ian8gdjt-FibAlgo-ICT-Liquidity-Levels/'><img src='assets/liquidity-level-when-you-see-the-line.png' alt='Quando você vê uma linha de liquidez no gráfico pela primeira vez? Ouro, 1 hora, 12 de novembro de 2026. A linha começa bem na mínima, mas só é desenhada cinco candles depois: por padrão, uma mínima precisa de cinco candles mais altos de cada lado. A parte tracejada é acrescentada depois. Olhando o histórico do gráfico, parece que a linha acertou o fundo. Não acertou.' width='720'></a>

Um exemplo real em um gráfico de 1 hora do ouro (OANDA), com os textos em inglês. O candle azul abriu às 20:00 UTC de 12 de novembro de 2026. Os candles brancos subiram e os cinza caíram. A mínima não segurou: 31 candles depois de a linha aparecer, um candle fechou abaixo dela e a linha sumiu. Essa parte não aparece na imagem.

**O preço vira depois de uma varredura?** Não mais vezes do que por acaso, até onde conseguimos medir. Contamos varreduras com a mesma regra em candles semanais de nove taxas de câmbio do dólar, as mais antigas desde 1974. Quatro semanas depois, o preço tinha virado em 47,1% de 502 casos. Em mercados inventados em que só o acaso decide, são de 45,1% a 54,8%. Não é uma taxa de acerto: só compara dois fechamentos. A contagem não inclui ouro, ações nem gráficos intradiários. [Como contamos (em inglês)](https://github.com/FibAlgo/smart-money-concepts-backtest#what-exactly-is-counted) · [Quem mais já mediu (em inglês)](https://github.com/FibAlgo/smart-money-concepts-backtest/blob/main/WHO-TESTED-ICT.md#liquidity-sweeps)

O TradingView mostra o código como protegido; o daqui é o mesmo da versão 2 de lá.

### ICT Market Structure

O indicador marca o candle que fecha além da última máxima ou mínima de swing. A favor da tendência, é um BOS (rompimento de estrutura). O primeiro fechamento contra a tendência é um CHoCH (mudança de caráter) na estrutura pequena e um MSS (mudança na estrutura do mercado) na grande. As linhas tracejadas são dos swings pequenos, com 5 candles de cada lado; as contínuas, dos swings grandes, com 15. HH, HL, LH e LL dão nome aos swings grandes. Duas linhas finas pontilhadas mostram a máxima e a mínima de swing grandes que ainda não foram rompidas, e o fundo tem a cor da tendência grande.

<a href='https://br.tradingview.com/script/alJwRVBI-FibAlgo-ICT-Market-Structure/'><img src='https://fibalgo.com/images/showcase/v2/ict-market-structure-card-960.webp' alt='ICT Market Structure em um gráfico: linhas de CHoCH, MSS e BOS, com pontos de swing marcados como LL, HL e HH' width='720'></a>

[Abrir no TradingView](https://br.tradingview.com/script/alJwRVBI-FibAlgo-ICT-Market-Structure/) · [Código](indicators/ict-market-structure.pine) · [Explicação em português](https://fibalgo.com/pt/library/ict-market-structure?utm_source=github&utm_medium=referral&utm_campaign=readme_pt&utm_content=market-structure)

**Quando é definitivo?** Um swing só é conhecido 5 ou 15 candles depois, então HH, HL, LH e LL aparecem 15 candles depois da máxima ou mínima em que estão. Um rompimento é definitivo quando o candle dele fecha. Esse candle fica na ponta direita da linha. A palavra BOS, CHoCH ou MSS fica no meio da linha, sobre um candle mais antigo, então não conte a partir da palavra. O gráfico guarda os 290 rompimentos e os 200 nomes de swing mais recentes.

<a href='https://br.tradingview.com/script/alJwRVBI-FibAlgo-ICT-Market-Structure/'><img src='assets/market-structure-when-you-see-the-line.png' alt='Quando você vê uma mudança de caráter (CHoCH) no gráfico pela primeira vez? Ouro, 1 hora, 6 a 9 de novembro de 2026. A linha começa na máxima anterior, mas só é desenhada quando um candle fecha acima dela, 14 candles depois neste exemplo. A linha inteira e o nome são acrescentados depois, então o nome fica sobre um candle que nunca o teve. Por padrão, uma máxima precisa de cinco candles mais baixos de cada lado.' width='720'></a>

Um exemplo real em um gráfico de 1 hora do ouro (OANDA), com os textos em inglês. O candle azul abriu à 00:00 UTC de 9 de novembro de 2026. Os candles brancos subiram e os cinza caíram. O preço subiu mais naquele dia, mas 33 candles depois do rompimento um candle voltou a fechar abaixo da máxima anterior. Essa parte não aparece na imagem, e o CHoCH fica no gráfico de qualquer jeito.

**O preço continua depois de um rompimento?** Em taxas de câmbio antigas, sim, um pouco mais vezes do que por acaso. Pegamos o início do movimento e um alvo à mesma distância do outro lado, em candles semanais de sete taxas do dólar, as mais antigas desde 1974. O preço chegou ao alvo antes do início em 57,5% de 854 casos, com BOS, CHoCH e MSS contados juntos. Em mercados inventados em que só o acaso decide, são de 45,2% a 54,7%. Contados sozinhos, CHoCH e MSS ficam dentro da faixa do acaso. **A vantagem vem principalmente de antes de 1999.** Desde então são 55,0% (acaso: de 43,9% a 56,6%), e 53,5% em uma segunda série de taxas (acaso: de 44,0% a 56,5%), então o acaso sozinho pode explicar. Antes de 1999, também as semanas sem rompimento seguiram na direção das últimas dez semanas mais vezes do que por acaso, então parte da vantagem é que as taxas tinham tendência naqueles anos. [Neely, Weller e Ulrich](https://fraser.stlouisfed.org/docs/publications/frbsl_wp/2006-046.pdf) encontraram algo parecido com outras regras de rompimento em quatro taxas de câmbio: 5,7% ao ano depois dos custos em 1982–1990 e 1,9% de 1991 a meados de 2005. Eles compararam com zero, não com um cara ou coroa. A nossa contagem não é uma taxa de acerto: não inclui custos, e outros 173 rompimentos não chegaram a nenhum dos dois lados em um ano. A contagem não inclui ouro, ações nem gráficos intradiários. [Como contamos (em inglês)](https://github.com/FibAlgo/smart-money-concepts-backtest#what-exactly-is-counted) · [Quem mais já mediu (em inglês)](https://github.com/FibAlgo/smart-money-concepts-backtest/blob/main/WHO-TESTED-ICT.md#break-of-structure-bos-and-change-of-character-choch)

O TradingView mostra o código como protegido; o daqui é o mesmo da versão 2 de lá.

<img src='assets/four-indicators-next-to-luck.png' alt='Quatro desenhos ICT: quando você os vê pela primeira vez e o que contamos, ao lado do acaso. Order blocks aparecem de 1 a 10 candles depois; das 2.461 vezes em que o preço voltou ao bloco, em 30,4% fez uma nova máxima antes de rompê-lo, o acaso dá de 27,9 a 31,3%. Fair value gaps, 2 candles depois; 79,2% de 7.998 foram totalmente preenchidos em um ano, acaso de 80,5 a 84,5%; desde 1999, 83,0%, acaso de 79,8 a 84,8%. Níveis de liquidez, 5 candles depois; após 47,1% de 502 varreduras o preço tinha virado quatro semanas depois, acaso de 45,1 a 54,8%. A estrutura de mercado, só quando o preço rompe o nível; após 57,5% de 854 rompimentos o preço andou de novo a mesma distância antes de voltar ao início, acaso de 45,2 a 54,7%. Essa vantagem vem principalmente de antes de 1999; desde então são 55,0%, acaso de 43,9 a 56,6%. Taxas de câmbio semanais do dólar, as mais antigas desde 1974. São contagens, não operações.' width='800'>

Os quatro, lado a lado (em inglês). São contagens, não taxas de acerto. Vêm de taxas de câmbio semanais do dólar, não dos gráficos do ouro acima.

**Relacionados, de código fechado e grátis com uma [conta na FibAlgo](https://fibalgo.com/pt/signup?plan=basic&utm_source=github&utm_medium=referral&utm_campaign=readme_pt&utm_content=market-structure):** [Silver Bullet](https://fibalgo.com/pt/library/ict-silver-bullet?utm_source=github&utm_medium=referral&utm_campaign=readme_pt&utm_content=market-structure) · [Key Levels](https://fibalgo.com/pt/library/ict-key-levels?utm_source=github&utm_medium=referral&utm_campaign=readme_pt&utm_content=market-structure) · [Killzones & Sessions](https://fibalgo.com/pt/library/ict-killzones-sessions?utm_source=github&utm_medium=referral&utm_campaign=readme_pt&utm_content=market-structure)

### Previous Day and Week High-Low Outcome Record (máximas e mínimas anteriores)

O preço ultrapassa a máxima ou a mínima de ontem. No fechamento do dia, já voltou para dentro ou continua fora? O painel conta os dois casos no seu gráfico e faz o mesmo com a máxima e a mínima da semana passada no fechamento da semana.

Ouro (OANDA), gráfico de 15 minutos, de 1º de junho de 2025 a 23 de dezembro de 2026: o preço superou 203 vezes a máxima do dia anterior. **Em 100 desses 203 dias, fechou de novo abaixo dela.** Jogue uma moeda 203 vezes e o normal é dar cara entre 88 e 115 vezes.

<a href='https://br.tradingview.com/script/FYIHt6Ta-Previous-Day-and-Week-High-Low-Outcome-Record-FibAlgo/'><img src='assets/previous-day-high-gold-coin-flip.png' alt='Ouro (OANDA), gráfico de 15 minutos, fechamentos diários, 399 dias de negociação de 1º de junho de 2025 a 23 de dezembro de 2026. O ouro superou 203 vezes a máxima do dia anterior e em 100 desses dias fechou de novo abaixo dela ou na linha. Em 203 lançamentos de uma moeda, costuma dar cara entre 88 e 115 vezes. Enquanto o ouro subia de 3.303 para 5.021: 46 de 116, caras: de 48 a 68. Enquanto caía de 5.015 para 3.626: 54 de 87, caras: de 35 a 52. Só depois dá para saber em que período você estava, então isto não é um sinal.' width='720'></a>

**O dia fechar de novo abaixo da máxima não quer dizer que uma operação de venda tenha dado lucro.** O painel só olha onde o dia fechou, não quanto o preço subiu antes. Enquanto o ouro caía, 54 de 87 dias fecharam de novo abaixo da máxima do dia anterior; enquanto subia, só 46 de 116. Só depois dá para saber em que período você estava, então isto não é um sinal.

Nas outras três linhas o resultado também parece o de um cara ou coroa. O preço ultrapassou alguma delas (a mínima do dia anterior, a máxima ou a mínima da semana anterior) 266 vezes e fechou de novo dentro **134 vezes**: cerca de metade, no total e em cada período.

O painel guarda no máximo cerca de 200 dias, então os números acima somam dois períodos: de 1º de junho de 2025 a 13 de março de 2026 e de 15 de março a 23 de dezembro de 2026. Por isso o corte cai em março; não fomos nós que escolhemos a data. O seu painel mostra só os dias mais recentes: até cerca de 200, ou cerca de 55 no gráfico de 15 minutos do plano gratuito. Com tão poucos dias, o acaso, por si só, já pode levar o resultado para bem longe da metade.

<p><a href='https://br.tradingview.com/script/FYIHt6Ta-Previous-Day-and-Week-High-Low-Outcome-Record-FibAlgo/'>Abrir no TradingView</a> · <a href='indicators/previous-day-week-high-low-outcome-record.pine'>Código</a> · <a href='https://fibalgo.com/pt/library/previous-day-and-week-high-low-outcome-record?utm_source=github&utm_medium=referral&utm_campaign=readme_pt'>Explicação em português</a></p>

### Event Stats: Up-Rate After Events vs Base Rate (estatística de eventos)

O RSI volta a ficar acima de 30. O que o preço faz depois? Escolha esse evento, ou um dos outros dois (um fechamento acima da máxima de 20 candles ou um candle de alta grande), e a tabela no seu gráfico mostra o que o preço fez `h` candles depois (você define `h`), ao lado da média de todos os candles. Ela também avisa quando a diferença pode ser obra do acaso.

**No gráfico de 1 hora, depois desse evento o preço ficou mais alto com um pouco mais de frequência, mas em média não subiu mais do que o normal.** Lemos a tabela dez vezes: ouro, EURUSD, GBPUSD, NAS100 e Bitcoin, dois períodos em cada um, cerca de oito anos por mercado (seis no Bitcoin). Dez candles depois de o RSI voltar a ficar acima de 30, o preço estava mais alto em cerca de 54% de 2.632 casos, contra 51% para todos os candles. O movimento médio foi de +0,01 ATR, contra +0,04 ATR em todos os candles (1 ATR é o tamanho de um candle médio).

<a href='https://br.tradingview.com/script/XTglp3NU-Event-Stats-Up-Rate-After-Events-vs-Base-Rate-History-Only/'><img src='assets/rsi-30-five-markets-ten-hours-later.png' alt='O RSI (14) volta a ficar acima de 30 em gráficos de 1 hora de ouro, EURUSD, GBPUSD, NAS100 e Bitcoin, 2.632 vezes no total. Dez horas depois, o preço estava mais alto em cerca de 54% dos casos, contra cerca de 51% para qualquer hora. O movimento médio foi de +0,01 ATR, contra +0,04 ATR para qualquer hora. O preço subiu com um pouco mais de frequência, mas a queda média foi maior que a alta média, então altas e quedas quase se anularam. Cerca de oito anos de dados, seis no Bitcoin, até 24 de dezembro de 2026. É uma contagem do passado, não um sinal de compra.' width='720'></a>

**Um único gráfico pode contar outra história.** Em nove das dez leituras, a tabela mostrou DIFFERENCE NOT SIGNIFICANT: o acaso pode explicar a diferença entre os movimentos médios. Na décima, EURUSD desde 2023, a tabela marcou a diferença como fora do intervalo de 95% (o acaso sozinho produz algo assim mais ou menos uma vez em cada 20): +0,34 ATR contra −0,03 ATR em todos os candles. Nos quatro anos anteriores, o mesmo mercado deu −0,17 ATR contra −0,05 ATR. Ou seja, até a leitura mais favorável depende dos anos que você escolhe. No gráfico de 15 minutos do ouro, com dados até 24 de dezembro de 2026 (ali, dez candles são apenas duas horas e meia), os números do mesmo evento foram ruins: o preço estava mais alto em 42% de 237 casos, contra 48% para todos os candles, e o movimento médio foi de −0,40 ATR contra −0,08 ATR. A tabela também marcou essa diferença como fora do intervalo de 95%. Ali testamos os três eventos, e a tabela só marcou este. Quanto mais gráficos e eventos você testar, mais fácil é encontrar um assim por puro acaso.

**Teste você mesmo:** abra um gráfico de 1 hora e escolha `RSI crosses up through 30` em “Event”. O plano gratuito carrega ali cerca de 210 dias de negociação, então seus números serão diferentes dos nossos e vão oscilar mais. O candle aberto também entra na conta, por isso os números mais recentes podem mudar até ele fechar. É estatística do passado, não um sinal de compra ou venda.

**No seu gráfico, o RSI acerta mais do que o acaso?** [Teste com os seus próprios candles no navegador](https://fibalgo.github.io/technical-analysis-vs-coin-flip/) (em inglês), sem instalar nada. A página conta quantas vezes o preço estava mais alto 20 candles depois de o RSI voltar a ficar acima de 30, e quantas vezes estava mais baixo 20 candles depois de ele voltar a ficar abaixo de 70. Ao lado aparece a mesma contagem em 1.000 mercados inventados em que só o acaso decide. Não é uma taxa de acerto de operações. Ela também conta o MACD, as médias móveis, as Bandas de Bollinger e 19 padrões de candles. Para outros níveis do RSI, escolha a regra do RSI em “Have a rule of your own?”, mude `LOW, HIGH = 30, 70` e clique em “Count my rule”. Você precisa de um CSV com pelo menos 300 candles, e quanto mais, melhor: 3.000 candles dão só uns 80 sinais do RSI, e aí qualquer resultado entre cerca de 37% e 64% pode ser sorte. O MetaTrader 5 exporta de graça, o TradingView a partir do plano Plus. O seu arquivo não sai do seu dispositivo.

[Abrir no TradingView](https://br.tradingview.com/script/XTglp3NU-Event-Stats-Up-Rate-After-Events-vs-Base-Rate-History-Only/) · [Código](indicators/event-stats-up-rate.pine)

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

### Biblioteca Pine

- **ClosedBarFib (biblioteca Pine)** ([Abrir no TradingView](https://br.tradingview.com/script/q6l3c7Mr-ClosedBarFib/) · [Código](libraries/closedbarfib.pine)): funções para trabalhar com Fibonacci em candles fechados: preço de cada nível, razão de retração, zona Inside ou Beyond e atualização do swing com pivôs alternados.

## Como usar

1. Abra o link do TradingView e adicione o indicador ao seu gráfico.
2. Ou abra aqui o arquivo `.pine`, copie o código para o Editor Pine do TradingView e clique em **Adicionar ao gráfico**.

Se o código daqui for diferente do que está no TradingView, vale o do TradingView.

## Mais conteúdo grátis

**Mais indicadores grátis, de código fechado.** [Crie uma conta grátis na FibAlgo](https://fibalgo.com/pt/signup?plan=basic&utm_source=github&utm_medium=referral&utm_campaign=readme_pt) e abra todos pela [biblioteca](https://fibalgo.com/pt/library?utm_source=github&utm_medium=referral&utm_campaign=readme_pt); cada um tem uma explicação em português. Seis deles:

<table>
<tr>
<td width='33%' valign='top'>
<a href='https://fibalgo.com/pt/library/ict-key-levels?utm_source=github&utm_medium=referral&utm_campaign=readme_pt&utm_content=ict-key-levels'><img src='https://fibalgo.com/images/showcase/v2/ict-key-levels-card-960.webp' alt='ICT Key Levels em um gráfico: máxima e mínima do dia anterior, abertura semanal e Midnight Open' width='100%'></a>
<p><a href='https://fibalgo.com/pt/library/ict-key-levels?utm_source=github&utm_medium=referral&utm_campaign=readme_pt&utm_content=ict-key-levels'><b>ICT Key Levels</b></a><br>Desenha as máximas e mínimas do dia, da semana e do mês anteriores, as aberturas diária, semanal e mensal, o Midnight Open e as máximas e mínimas das sessões.</p>
</td>
<td width='33%' valign='top'>
<a href='https://fibalgo.com/pt/library/ict-silver-bullet?utm_source=github&utm_medium=referral&utm_campaign=readme_pt&utm_content=ict-silver-bullet'><img src='https://fibalgo.com/images/showcase/v2/ict-silver-bullet-card-960.webp' alt='ICT Silver Bullet em um gráfico: a janela das 10:00 às 11:00 com um fair value gap dentro' width='100%'></a>
<p><a href='https://fibalgo.com/pt/library/ict-silver-bullet?utm_source=github&utm_medium=referral&utm_campaign=readme_pt&utm_content=ict-silver-bullet'><b>ICT Silver Bullet</b></a><br>Destaca as três horas do Silver Bullet no horário de Nova York, que começam às 03:00, 10:00 e 14:00, e marca os fair value gaps que se formam dentro delas.</p>
</td>
<td width='33%' valign='top'>
<a href='https://fibalgo.com/pt/library/wyckoff-vsa?utm_source=github&utm_medium=referral&utm_campaign=readme_pt&utm_content=wyckoff-vsa'><img src='https://fibalgo.com/images/showcase/v2/wyckoff-vsa-card-960.webp' alt='Wyckoff Volume Spread Analysis em um gráfico: barras marcadas como Supply, Demand e No Demand, com o volume' width='100%'></a>
<p><a href='https://fibalgo.com/pt/library/wyckoff-vsa?utm_source=github&utm_medium=referral&utm_campaign=readme_pt&utm_content=wyckoff-vsa'><b>Wyckoff Volume Spread Analysis</b></a><br>Compara volume (esforço) e spread (resultado) e rotula barras de demanda, oferta, no demand e no supply.</p>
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

Charts by TradingView. Os outros incluem opening gaps, Power of 3, springs de Wyckoff e mais.

- **Guias em português:** [Smart Money Concepts: order blocks, FVG e liquidez](https://fibalgo.com/pt/education/smart-money-concepts-trading?utm_source=github&utm_medium=referral&utm_campaign=readme_pt) · [Fibonacci no trading](https://fibalgo.com/pt/education/fibonacci-trading-strategy-complete-guide?utm_source=github&utm_medium=referral&utm_campaign=readme_pt) · [15 indicadores do TradingView, grátis e pagos](https://fibalgo.com/pt/education/best-tradingview-indicators-2025?utm_source=github&utm_medium=referral&utm_campaign=readme_pt)
- **Para praticar, sem cadastro:** [Simulador de trading](https://fibalgo.com/pt/tools/trading-simulator?utm_source=github&utm_medium=referral&utm_campaign=readme_pt) · [Qual é o gráfico verdadeiro?](https://fibalgo.com/pt/tools/chart-game?utm_source=github&utm_medium=referral&utm_campaign=readme_pt)
- **Em inglês, sem cadastro:** [Calculadora de lote e tamanho da posição](https://fibalgo.com/tools/position-size-calculator?utm_source=github&utm_medium=referral&utm_campaign=readme_pt) (contas em dólar) · [Lote de ouro, XAUUSD](https://fibalgo.com/tools/gold-lot-size-calculator?utm_source=github&utm_medium=referral&utm_campaign=readme_pt) · [Valor do pip](https://fibalgo.com/tools/pip-value-calculator?utm_source=github&utm_medium=referral&utm_campaign=readme_pt) · [Relatório COT](https://fibalgo.com/tools/cot-report?utm_source=github&utm_medium=referral&utm_campaign=readme_pt), com [dados e código em Python](https://github.com/FibAlgo/cot-index)
- **Python, em inglês:** [Backtest de ICT / SMC](https://github.com/FibAlgo/smart-money-concepts-backtest): compare order blocks, fair value gaps, varreduras de liquidez, breaker blocks e OTE com um cara ou coroa. Use seu CSV do TradingView ou MetaTrader 5. Para a divergência SMT, use dois gráficos.
- **Python, em inglês:** [Análise técnica contra cara ou coroa](https://github.com/FibAlgo/technical-analysis-vs-coin-flip): quantas vezes o RSI, o MACD, os padrões de candles e as figuras gráficas acertaram em taxas de câmbio desde 1974. Você também pode testar o RSI, o MACD, os padrões de candles ou a sua própria regra [no seu próprio gráfico, no navegador](https://fibalgo.github.io/technical-analysis-vs-coin-flip/).
- **Código aberto, em inglês:** [Calculadora de lote](https://github.com/FibAlgo/position-size-calculator): um único arquivo HTML que funciona offline, com versão em Python · [Simulador de desafios de prop firms](https://github.com/FibAlgo/prop-firm-simulator): a sua chance de passar em 44 desafios, em um único arquivo Python · [Alertas do TradingView no Telegram](https://github.com/FibAlgo/tradingview-telegram-alerts): cole o JSON ou use um Cloudflare Worker, sem servidor próprio · [Verificador de atualizações do Pine Script](https://github.com/FibAlgo/pine-script-update-check): quais configurações dos seus usuários voltam ao padrão quando você atualiza o seu script, medido no TradingView

Antes de pagar qualquer coisa: [como conferir quem somos e as condições de reembolso](https://fibalgo.com/pt/trust?utm_source=github&utm_medium=referral&utm_campaign=readme_pt).

## Comentários

Achou um erro no código, um rótulo errado ou uma descrição confusa? Abra uma issue, em português ou em inglês. Informe o ativo e o tempo gráfico e, se puder, inclua uma captura de tela.

Se for útil para você, deixe uma estrela: ela ajuda outros traders a encontrar o repositório.

## Licença

[Mozilla Public License 2.0](LICENSE). © FibAlgo.
