# FibAlgo: indicadores gratis para TradingView (código abierto, Pine Script v6)

[English](README.md) · **Español** · [Português](README.pt-BR.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md)

Indicadores gratis de código abierto y una librería, todos en Pine Script v6. [FibAlgo](https://es.tradingview.com/u/FibAlgo/) los publica en TradingView con licencia MPL-2.0.

**Cuatro indicadores SMC con código abierto:** ICT Order Blocks, Fair Value Gaps, Liquidity Levels y Market Structure. Pusimos a prueba la idea que hay detrás de cada uno en tipos de cambio reales, junto a mercados inventados en los que una moneda al aire decide cada movimiento. Los order blocks, los fair value gaps y los barridos de liquidez no salieron mejor que la moneda. Las rupturas de estructura sí, en tipos de cambio semanales del dólar desde 1974, pero la mayor parte de esa ventaja viene de antes de 1999.

**Otros cuatro indicadores incluyen un grupo de control.** Previous Day and Week compara su resultado con lanzar una moneda al aire; Measured Move, con una zona al azar; Wyckoff Cause and Effect, con un objetivo a la misma distancia en sentido contrario; y Event Stats, con la media de todas las velas.

**Todo lo de este repositorio es gratis y no necesitas una cuenta de FibAlgo.** Además, tenemos **más indicadores gratis**, entre ellos killzones, Silver Bullet y acumulación de Wyckoff. Son de código cerrado y se abren desde [nuestra biblioteca](https://fibalgo.com/es/library?utm_source=github&utm_medium=referral&utm_campaign=readme_es&utm_content=readme-top) con una [cuenta gratis](https://fibalgo.com/es/signup?plan=basic&utm_source=github&utm_medium=referral&utm_campaign=readme_es&utm_content=readme-top): un correo electrónico y un código de 6 dígitos, sin contraseña. También vendemos indicadores de pago.

Material educativo, no es asesoramiento financiero.

## Indicadores de código abierto

### ICT Session Killzones & Sweep Outcome Record (killzones de ICT)

En un gráfico de 1 hora del oro con 1.027 días de mercado, Londres barrió un solo lado del rango de Asia **805 veces**. A las 05:00 de Nueva York, al cierre de la killzone de Londres, el precio estaba de nuevo dentro del rango en el **38 %** de esos casos. Con las mismas franjas desplazadas a otros tres momentos del día, el resultado fue del 39 %, el 38 % y el 48 %.

<a href='https://es.tradingview.com/script/vfbJz2cM-ICT-Session-Killzones-Sweep-Outcome-Record-FibAlgo/'><img src='assets/killzone-or-just-the-clock.webp' alt='Vídeo sin sonido de 25 segundos: ¿es la killzone o es solo la hora? En un gráfico de 1 hora del oro, Londres barre el máximo del rango de Asia y a las 05:00 de Nueva York el precio está otra vez dentro. Pasó en el 38 % de 805 barridos de un solo lado. Los mismos recuadros a otras tres horas del día: 39 %, 38 % y 48 %. En el oro, EURUSD y GBPUSD la killzone nunca tuvo el porcentaje más alto. Los últimos segundos muestran el único ajuste que hay que cambiar en tu gráfico. No es un porcentaje de aciertos.' width='800'></a>

25 segundos, sin sonido, con textos en inglés. Puedes compartir [el vídeo en MP4](https://github.com/FibAlgo/free-tradingview-indicators/raw/media/killzone-or-just-the-clock.mp4) o [los tres mercados en una imagen](assets/killzone-three-markets-gold-eurusd-gbpusd.png).

El indicador cuenta esos casos en tu gráfico y los muestra en una tabla. También compara Nueva York con Londres. Usa un gráfico de 1 hora o menos. Solo tiene en cuenta velas cerradas y no da señales de compra o venta.

[Abrir en TradingView](https://es.tradingview.com/script/vfbJz2cM-ICT-Session-Killzones-Sweep-Outcome-Record-FibAlgo/) · [Código](indicators/ict-session-killzones-sweep-outcome-record.pine)

**¿Es especial la killzone o pasa lo mismo a otras horas?** Contamos en los gráficos de 1 hora de OANDA del oro (`OANDA:XAUUSD`), EURUSD y GBPUSD, unos 1.030 días de mercado cada uno, hasta el 24 de diciembre de 2026. Después pusimos el indicador en otras tres zonas horarias y volvimos a contar. Así las franjas de Asia, Londres y Nueva York se desplazan en bloque a otro momento del día: las 02:00–05:00 de Tokio son las 12:00–15:00 de Nueva York. Las franjas conservan su nombre. Cuando Londres barrió un solo lado del rango de Asia, el precio estaba otra vez dentro al terminar la franja de Londres en este porcentaje de los casos:

| Zona horaria en los ajustes | Franja de Londres (hora de invierno de Nueva York) | Oro | EURUSD | GBPUSD |
|---|---|---:|---:|---:|
| `America/New_York` | **02:00–05:00, la killzone** | **38 %** de 805 | **36 %** de 745 | **28 %** de 712 |
| `America/Los_Angeles` | 05:00–08:00 | 39 % de 819 | 28 % de 878 | 32 % de 863 |
| `Asia/Tokyo` | 12:00–15:00 | 38 % de 616 | 37 % de 649 | 35 % de 675 |
| `Asia/Dubai` | 17:00–20:00 | 48 % de 507 | 42 % de 459 | 46 % de 467 |

**La killzone no tuvo el porcentaje más alto en ninguno de los tres mercados.** Tampoco en la fila “London > NY” del indicador (Nueva York barrió un solo lado del rango de Londres): en la killzone, 32 % en el oro, 35 % en EURUSD y 35 % en GBPUSD; a otras horas, entre el 24 % y el 45 %. No son porcentajes de aciertos, tampoco en sentido contrario: se cuenta dónde cerró el precio, no cuánto se movió. La última fila de la tabla de arriba tampoco es una killzone mejor: de 17:00 a 20:00 es el rato tranquilo que sigue al cierre diario, y el oro no cotiza de 17:00 a 18:00, así que en invierno esa franja solo tiene dos velas de 1 hora.

**Pruébalo:** añade el indicador a un gráfico de 1 hora, abre sus ajustes y escribe en “Time zone for all windows” una zona horaria de la tabla de arriba, exactamente como aparece ahí. Así cambia la hora, no el mercado. Con cada zona horaria, mira en la tabla del indicador la fila “Asia > London” (Londres barrió el rango de Asia), columna “One side, closed back in”. Tokio y Dubái no tienen horario de verano, así que durante el verano de Nueva York sus franjas caen una hora más tarde: de 13:00 a 16:00 y de 18:00 a 21:00. El plan gratuito carga unos 210 días de mercado en un gráfico de 1 hora y unos 55 en uno de 15 minutos, así que tus cifras no serán iguales a las nuestras. Es una comprobación rápida, no una demostración.

**¿Tu porcentaje es algo más que suerte?** [Compruébalo con tus propias velas en el navegador](https://fibalgo.github.io/smart-money-concepts-backtest/) (en inglés), sin instalar nada. La página mide con qué frecuencia el precio cierra otra vez dentro del rango de Asia cuando Londres barre un solo lado: primero en tus velas y luego en mercados inventados en los que solo decide el azar. Necesitas un CSV con velas de 1 hora o menos: MetaTrader 5 lo exporta gratis, TradingView a partir del plan Plus, y la página explica cómo. Con un archivo de MetaTrader, elige también su zona horaria en la página; hasta que lo hagas, no verás los resultados de las killzones. ¿Todavía no tienes un archivo? El gráfico inventado de la página te muestra cómo es un resultado. Tu archivo no sale de tu dispositivo.

### ICT Order Blocks

Un order block es la última vela en sentido contrario antes de un movimiento fuerte. Este indicador dibuja una caja a la altura del cuerpo de esa vela, sin las mechas, y le da hasta cinco estrellas. Si más tarde una vela cierra al otro lado de la caja, esta se convierte en un breaker block. Las estrellas y el porcentaje que aparece debajo puntúan la vela fuerte: su tamaño, si tiene poca mecha, si dejó un fair value gap y si tuvo mucho volumen. **Un 80 % es una puntuación, no un 80 % de probabilidad de que el bloque aguante.**

<a href='https://es.tradingview.com/script/TTeQ7rTf-FibAlgo-ICT-Order-Blocks/'><img src='https://fibalgo.com/images/showcase/v2/ict-order-blocks-card-960.webp' alt='ICT Order Blocks en un gráfico: un order block bajista y otro roto que pasó a ser breaker block' width='720'></a>

[Abrir en TradingView](https://es.tradingview.com/script/TTeQ7rTf-FibAlgo-ICT-Order-Blocks/) · [Código](indicators/ict-order-blocks.pine) · [Explicación en español](https://fibalgo.com/es/library/ict-order-blocks?utm_source=github&utm_medium=referral&utm_campaign=readme_es&utm_content=order-blocks)

**¿Cuándo ves la caja? Solo cuando la vela fuerte ya ha cerrado.** Fuerte significa que su cuerpo es mayor que el rango medio de las velas (ATR de 14 velas). Además, tiene que cerrar más allá del order block. La caja empieza en el propio order block, entre una y diez velas más atrás. Por eso, en las velas pasadas parece que la caja siempre estuvo ahí, pero en ese momento nadie podía verla. Las estrellas son definitivas cuando cierra la vela siguiente. Hasta entonces van seguidas de un +: aún pueden subir, pero no bajar. Si una mecha entra en la caja, cuenta como toque; si una vela cierra al otro lado (por debajo de un bloque alcista), como ruptura. El código nunca mira hacia adelante: en cada paso solo usa velas ya cerradas, y no usa otras temporalidades. **No juzgues los bloques por el histórico del gráfico:** muestra diez cajas como máximo. Las más antiguas desaparecen, y también un breaker block cuando una vela lo atraviesa y cierra al otro lado. Los order blocks que aún ves son los que no se han roto todavía; los recuentos de abajo incluyen también los rotos.

<a href='https://es.tradingview.com/script/TTeQ7rTf-FibAlgo-ICT-Order-Blocks/'><img src='assets/order-block-when-you-see-the-box.png' alt='¿Cuándo se ve por primera vez un order block en el gráfico? Oro, 1 hora, 13 de noviembre de 2026. La caja empieza en el order block, pero no se dibuja hasta cuatro velas después, cuando la vela fuerte ha cerrado. La parte intermedia se rellena después. Las estrellas son definitivas una vela más tarde: tres estrellas con un + pasaron a ser cuatro. Por defecto, la caja puede empezar entre 1 y 10 velas atrás. Las estrellas son una puntuación de hasta 5, no una probabilidad.' width='720'></a>

Un ejemplo real en un gráfico de 1 hora del oro (OANDA), con los textos en inglés. La vela azul abrió a la 01:00 UTC del 13 de noviembre de 2026. Las velas blancas subieron y las grises bajaron. Este bloque no duró: más tarde una vela cerró por debajo y la caja se convirtió en un breaker block. Esa parte no sale en la imagen.

**¿Aguantan los order blocks más que otras zonas? En estos dos recuentos no se ve una diferencia clara.** Trading Edge Journal contó 11.282 order blocks en futuros del S&P 500 (ES) de 5 minutos: el 69,1 % aguantó en el primer toque, frente al 68,8 % de las zonas al azar de la misma altura. Aguantar significa que el precio se alejó una vez la altura del bloque antes de que una vela cerrara al otro lado. Nosotros usamos otra regla, con tipos de cambio semanales desde 1974: el precio volvió a un order block 2.461 veces y en el 30,4 % de los casos marcó un nuevo máximo antes de caer por debajo del bloque (en los bajistas, al revés). Los mercados inventados en los que solo decide el azar dan entre el 27,9 % y el 31,3 %. Ninguno de los dos recuentos usa las reglas exactas de este indicador, y ninguna de estas cifras es un porcentaje de aciertos. Compara cada una solo con su propio grupo de control. [Más recuentos, la mayoría de otros autores (en inglés)](https://github.com/FibAlgo/smart-money-concepts-backtest/blob/main/WHO-TESTED-ICT.md) · [Prueba los order blocks en tu propio gráfico (en inglés)](https://fibalgo.github.io/smart-money-concepts-backtest/)

**¿Dicen las estrellas qué bloques aguantan?** En nuestro recuento no se aprecia. Aplicamos las reglas de este indicador a velas semanales de siete tipos de cambio del dólar (Reserva Federal, los más antiguos desde 1974). Cuando el precio volvió a un bloque alcista, ¿con qué frecuencia marcó un nuevo máximo antes de caer por debajo del bloque? En los bajistas se cuenta al revés.

| Estrellas | Casos | Primero el nuevo máximo | Lo habitual por puro azar |
|---|---:|---:|---:|
| 4 o 5 | 1.517 | 13,2 % | del 11,2 % al 14,9 % |
| 1 a 3 | 118 | 15,3 % | del 7,5 % al 19,4 % |
| Diferencia | | −2,1 puntos | de −6,8 a +5,8 puntos |

“Lo habitual” quiere decir en 95 de cada 100 mercados inventados en los que una moneda decide cada movimiento. **No son porcentajes de aciertos:** el máximo anterior está lejos y el otro lado del bloque, cerca. Tampoco es mejor tener menos estrellas: con los tipos del Banco Central Europeo desde 1999, la diferencia fue en sentido contrario, también dentro de lo que da el azar.

**Lo que este recuento no puede decir:** todavía podría esconderse una diferencia de unos pocos puntos. Los tipos de cambio no incluyen volumen, así que esa parte de las estrellas no está probada. No se cuentan los bloques que el precio tocó antes de que las estrellas fueran definitivas, entre ellos 428 de los 557 de 1 a 3 estrellas. Tampoco incluye oro, acciones ni gráficos intradía. No compares estas cifras con el 30,4 % de arriba, porque las reglas son distintas. Puedes repetir este recuento con [order_block_stars.py](https://github.com/FibAlgo/smart-money-concepts-backtest/blob/main/order_block_stars.py) (en inglés).

**¿Por qué TradingView muestra el código como protegido?** TradingView no permite cambiarlo una vez publicado el script. El código de aquí es idéntico, letra por letra, al de la versión 3 de allí.

**Los tres siguientes también son de código abierto:** [Fair Value Gaps](#ict-fair-value-gaps) · [Liquidity Levels](#ict-liquidity-levels) · [Market Structure](#ict-market-structure)

### ICT Fair Value Gaps

Cuando el precio se mueve rápido, las mechas de la primera y la tercera vela no llegan a tocarse. El indicador dibuja una caja sobre ese hueco: BISI si es alcista, SIBI si es bajista, con una línea discontinua en el centro (CE). La caja se atenúa cuando el precio llega al centro. Si una vela cierra más allá del lado opuesto, la caja pasa a ser un gap invertido (IFVG).

<a href='https://es.tradingview.com/script/SoBOPZzT-FibAlgo-ICT-Fair-Value-Gaps/'><img src='https://fibalgo.com/images/showcase/v2/ict-fair-value-gaps-card-960.webp' alt='ICT Fair Value Gaps en un gráfico: un gap bajista por encima del precio y uno alcista por debajo' width='720'></a>

[Abrir en TradingView](https://es.tradingview.com/script/SoBOPZzT-FibAlgo-ICT-Fair-Value-Gaps/) · [Código](indicators/ict-fair-value-gaps.pine) · [Explicación en español](https://fibalgo.com/es/library/ict-fair-value-gaps?utm_source=github&utm_medium=referral&utm_campaign=readme_es&utm_content=fair-value-gaps)

**¿Cuándo es definitiva la caja?** Aparece cuando cierra la tercera vela. Como empieza en la primera, en el histórico del gráfico parece dos velas más antigua de lo que fue. Después, sus bordes superior e inferior ya no se mueven, y nada en el código usa una vela posterior. **Pero no juzgues los gaps por el histórico del gráfico.** Solo quedan las 20 cajas más recientes de cada tipo, y un IFVG desaparece cuando una vela cierra atravesándolo en sentido contrario. Su nuevo color cubre la caja entera, así que parece que hubiera sido un IFVG desde el principio.

<a href='https://es.tradingview.com/script/SoBOPZzT-FibAlgo-ICT-Fair-Value-Gaps/'><img src='assets/fair-value-gap-when-you-see-the-box.png' alt='¿Cuándo se ve por primera vez un fair value gap en el gráfico? Oro, 1 hora, 13 de noviembre de 2026. La caja empieza en la primera de tres velas, pero no se dibuja hasta que cierra la tercera, dos velas después. La parte intermedia se añade después. Tres velas más tarde el precio tocó la línea discontinua del centro y la caja se atenuó.' width='720'></a>

Un ejemplo real en un gráfico de 1 hora del oro (OANDA), con los textos en inglés. La vela azul abrió a las 02:00 UTC del 13 de noviembre de 2026. Las velas blancas subieron y las grises bajaron. Este gap no aguantó: ocho velas después de aparecer la caja, una vela cerró por debajo y la caja pasó a ser un IFVG. Esa parte no sale en la imagen.

**¿Se rellenan los gaps más a menudo que por azar?** En nuestro recuento, no. En siete tipos de cambio del dólar, los más antiguos desde 1974, el 79,2 % de 7.998 gaps semanales se rellenó por completo en un año. En mercados inventados en los que solo decide el azar es entre el 80,5 % y el 84,5 %. Solo los años anteriores a 1999 quedaron por debajo: en una segunda serie de tipos de cambio, que empieza en 1999, se rellenó el 83,0 %, y el azar da entre el 79,8 % y el 84,8 %. Rellenado significa que el precio tocó el lado opuesto del gap; el indicador espera a que una vela cierre más allá. El 79,2 % no es la probabilidad de que una operación salga bien: solo dice cuántas veces volvió el precio. El recuento no incluye oro, acciones ni gráficos intradía. [Cómo lo contamos (en inglés)](https://github.com/FibAlgo/smart-money-concepts-backtest#what-exactly-is-counted) · [Quién más lo ha medido (en inglés)](https://github.com/FibAlgo/smart-money-concepts-backtest/blob/main/WHO-TESTED-ICT.md#fair-value-gaps)

TradingView muestra el código como protegido; el de aquí es el mismo que el de la versión 3 de allí.

### ICT Liquidity Levels

Muchas órdenes stop están justo por encima de los máximos anteriores y justo por debajo de los mínimos anteriores. El indicador dibuja una línea en cada uno: BSL en un máximo de swing, SSL en un mínimo de swing, y EQH o EQL cuando dos están casi al mismo precio. Si una mecha cruza la línea y la vela cierra de nuevo en el lado de origen, es un barrido: la línea se vuelve gris y recibe una ×. Si una vela cierra más allá de la línea, la línea desaparece. En gráficos de menos de 1 hora también ves los niveles del gráfico de 1 hora.

<a href='https://es.tradingview.com/script/Ian8gdjt-FibAlgo-ICT-Liquidity-Levels/'><img src='https://fibalgo.com/images/showcase/v2/ict-liquidity-levels-card-960.webp' alt='ICT Liquidity Levels en un gráfico: línea de buy side, línea de sell side y dos equal lows' width='720'></a>

[Abrir en TradingView](https://es.tradingview.com/script/Ian8gdjt-FibAlgo-ICT-Liquidity-Levels/) · [Código](indicators/ict-liquidity-levels.pine) · [Explicación en español](https://fibalgo.com/es/library/ict-liquidity-levels?utm_source=github&utm_medium=referral&utm_campaign=readme_es&utm_content=liquidity-levels)

**¿Cuándo es definitiva una línea?** Un máximo de swing necesita cinco máximos más bajos a cada lado, así que su línea aparece cinco velas después del máximo, aunque empieza en él. En los niveles del gráfico de 1 hora son velas de 1 hora: en un gráfico de 5 minutos, esa línea aparece más de cinco horas después del máximo. Un barrido se marca cuando su vela ha cerrado. **No juzgues los niveles por el histórico del gráfico:** las líneas que el precio cruzó al cierre ya no están, y solo quedan 20 a cada lado, más 10 del gráfico de 1 hora. En el código verás `lookahead_on`, que puede dejar que un script vea el futuro. Aquí se usa junto con `[1]`, así que solo lee velas ya cerradas de la temporalidad superior.

<a href='https://es.tradingview.com/script/Ian8gdjt-FibAlgo-ICT-Liquidity-Levels/'><img src='assets/liquidity-level-when-you-see-the-line.png' alt='¿Cuándo se ve por primera vez una línea de liquidez en el gráfico? Oro, 1 hora, 12 de noviembre de 2026. La línea empieza justo en el mínimo, pero no se dibuja hasta cinco velas después: por defecto, un mínimo necesita cinco velas más altas a cada lado. La parte discontinua se añade después. Si miras el histórico del gráfico, parece que la línea acertó el suelo. No fue así.' width='720'></a>

Un ejemplo real en un gráfico de 1 hora del oro (OANDA), con los textos en inglés. La vela azul abrió a las 20:00 UTC del 12 de noviembre de 2026. Las velas blancas subieron y las grises bajaron. El mínimo no aguantó: 31 velas después de aparecer la línea, una vela cerró por debajo y la línea desapareció. Esa parte no sale en la imagen.

**¿Se gira el precio después de un barrido?** No más a menudo que por azar, hasta donde pudimos medir. Contamos barridos con la misma regla en velas semanales de nueve tipos de cambio del dólar, los más antiguos desde 1974. Cuatro semanas después, el precio se había girado en el 47,1 % de 502 casos. En mercados inventados en los que solo decide el azar es entre el 45,1 % y el 54,8 %. No es un porcentaje de aciertos: solo compara dos cierres. El recuento no incluye oro, acciones ni gráficos intradía. [Cómo lo contamos (en inglés)](https://github.com/FibAlgo/smart-money-concepts-backtest#what-exactly-is-counted) · [Quién más lo ha medido (en inglés)](https://github.com/FibAlgo/smart-money-concepts-backtest/blob/main/WHO-TESTED-ICT.md#liquidity-sweeps)

TradingView muestra el código como protegido; el de aquí es el mismo que el de la versión 2 de allí.

### ICT Market Structure

El indicador marca la vela que cierra más allá del último máximo o mínimo de swing. Si va a favor de la tendencia, es un BOS (ruptura de estructura). El primer cierre en contra de la tendencia es un CHoCH (cambio de carácter) en la estructura pequeña y un MSS (cambio de estructura del mercado) en la grande. Las líneas discontinuas son de swings pequeños, con 5 velas a cada lado; las continuas, de swings grandes, con 15. HH, HL, LH y LL dan nombre a los swings grandes. Dos líneas finas de puntos muestran el máximo y el mínimo de swing grandes que aún no se han roto, y el fondo tiene el color de la tendencia grande.

<a href='https://es.tradingview.com/script/alJwRVBI-FibAlgo-ICT-Market-Structure/'><img src='https://fibalgo.com/images/showcase/v2/ict-market-structure-card-960.webp' alt='ICT Market Structure en un gráfico: líneas de CHoCH, MSS y BOS, con puntos de giro marcados como LL, HL y HH' width='720'></a>

[Abrir en TradingView](https://es.tradingview.com/script/alJwRVBI-FibAlgo-ICT-Market-Structure/) · [Código](indicators/ict-market-structure.pine) · [Explicación en español](https://fibalgo.com/es/library/ict-market-structure?utm_source=github&utm_medium=referral&utm_campaign=readme_es&utm_content=market-structure)

**¿Cuándo es definitivo?** Un swing solo se conoce 5 o 15 velas después, así que HH, HL, LH y LL aparecen 15 velas después del máximo o mínimo sobre el que están. Una ruptura es definitiva cuando cierra su vela. Esa vela está en el extremo derecho de la línea. La palabra BOS, CHoCH o MSS está en el centro de la línea, sobre una vela más antigua, así que no cuentes desde la palabra. El gráfico conserva las 290 rupturas y los 200 nombres de swing más recientes.

<a href='https://es.tradingview.com/script/alJwRVBI-FibAlgo-ICT-Market-Structure/'><img src='assets/market-structure-when-you-see-the-line.png' alt='¿Cuándo se ve por primera vez un cambio de carácter (CHoCH) en el gráfico? Oro, 1 hora, del 6 al 9 de noviembre de 2026. La línea empieza en el máximo anterior, pero no se dibuja hasta que una vela cierra por encima, 14 velas después en este ejemplo. La línea entera y su nombre se añaden después, así que el nombre está sobre una vela que nunca lo tuvo. Por defecto, un máximo necesita cinco velas más bajas a cada lado.' width='720'></a>

Un ejemplo real en un gráfico de 1 hora del oro (OANDA), con los textos en inglés. La vela azul abrió a las 00:00 UTC del 9 de noviembre de 2026. Las velas blancas subieron y las grises bajaron. El precio subió más ese día, pero 33 velas después de la ruptura una vela volvió a cerrar por debajo del máximo anterior. Esa parte no sale en la imagen, y el CHoCH se queda en el gráfico de todos modos.

**¿Sigue el precio después de una ruptura?** En tipos de cambio antiguos sí, algo más a menudo que por azar. Tomamos el inicio del movimiento y un objetivo a la misma distancia en el otro lado, en velas semanales de siete tipos de cambio del dólar, los más antiguos desde 1974. El precio llegó al objetivo antes que al inicio en el 57,5 % de 854 casos, contando juntos BOS, CHoCH y MSS. En mercados inventados en los que solo decide el azar es entre el 45,2 % y el 54,7 %. Contados por separado, CHoCH y MSS quedan dentro del rango del azar. **La ventaja viene sobre todo de antes de 1999.** Desde entonces es el 55,0 % (azar: del 43,9 % al 56,6 %), y el 53,5 % en una segunda serie de tipos de cambio (azar: del 44,0 % al 56,5 %), así que el azar por sí solo puede explicarlo. Antes de 1999, también las semanas sin ruptura siguieron en la dirección de las últimas diez semanas más a menudo que por azar, así que parte de la ventaja es que en esos años había tendencia. [Neely, Weller y Ulrich](https://fraser.stlouisfed.org/docs/publications/frbsl_wp/2006-046.pdf) vieron algo parecido con otras reglas de ruptura en cuatro tipos de cambio: 5,7 % al año después de costes en 1982–1990 y 1,9 % de 1991 a mediados de 2005. Ellos compararon con cero, no con una moneda al aire. Nuestro recuento no es un porcentaje de aciertos: no incluye costes, y otras 173 rupturas no llegaron a ninguno de los dos lados en un año. El recuento no incluye oro, acciones ni gráficos intradía. [Cómo lo contamos (en inglés)](https://github.com/FibAlgo/smart-money-concepts-backtest#what-exactly-is-counted) · [Quién más lo ha medido (en inglés)](https://github.com/FibAlgo/smart-money-concepts-backtest/blob/main/WHO-TESTED-ICT.md#break-of-structure-bos-and-change-of-character-choch)

TradingView muestra el código como protegido; el de aquí es el mismo que el de la versión 2 de allí.

<img src='assets/four-indicators-next-to-luck.png' alt='Cuatro dibujos ICT: cuándo se ven por primera vez y qué contamos, junto al azar. Los order blocks aparecen de 1 a 10 velas después; de las 2.461 veces que el precio volvió al bloque, en el 30,4 % marcó un nuevo máximo antes de romperlo, el azar da del 27,9 al 31,3 %. Los fair value gaps, 2 velas después; el 79,2 % de 7.998 se rellenó por completo en un año, azar del 80,5 al 84,5 %; desde 1999, 83,0 %, azar del 79,8 al 84,8 %. Los niveles de liquidez, 5 velas después; tras el 47,1 % de 502 barridos el precio se había girado cuatro semanas después, azar del 45,1 al 54,8 %. La estructura de mercado, solo cuando el precio rompe el nivel; tras el 57,5 % de 854 rupturas el precio recorrió otra vez la misma distancia antes de volver al inicio, azar del 45,2 al 54,7 %. Esa ventaja viene sobre todo de antes de 1999; desde entonces es el 55,0 %, azar del 43,9 al 56,6 %. Tipos de cambio semanales del dólar, los más antiguos desde 1974. Son recuentos, no operaciones.' width='800'>

Los cuatro, uno al lado del otro (en inglés). Son recuentos, no porcentajes de aciertos. Vienen de tipos de cambio semanales del dólar, no de los gráficos del oro de arriba.

**Relacionados, de código cerrado y gratis con una [cuenta de FibAlgo](https://fibalgo.com/es/signup?plan=basic&utm_source=github&utm_medium=referral&utm_campaign=readme_es&utm_content=market-structure):** [Silver Bullet](https://fibalgo.com/es/library/ict-silver-bullet?utm_source=github&utm_medium=referral&utm_campaign=readme_es&utm_content=market-structure) · [Key Levels](https://fibalgo.com/es/library/ict-key-levels?utm_source=github&utm_medium=referral&utm_campaign=readme_es&utm_content=market-structure) · [Killzones & Sessions](https://fibalgo.com/es/library/ict-killzones-sessions?utm_source=github&utm_medium=referral&utm_campaign=readme_es&utm_content=market-structure)

### Previous Day and Week High-Low Outcome Record (máximos y mínimos anteriores)

El precio rebasa el máximo o el mínimo de ayer. Al cierre del día, ¿está otra vez dentro o sigue fuera? El panel cuenta los dos casos en tu gráfico y hace lo mismo con el máximo y el mínimo de la semana pasada al cierre de la semana.

Oro (OANDA), gráfico de 15 minutos, del 1 de junio de 2025 al 23 de diciembre de 2026: el precio superó 203 veces el máximo del día anterior. **En 100 de esos 203 días cerró otra vez por debajo.** Si lanzas una moneda 203 veces, lo normal es que salgan entre 88 y 115 caras.

<a href='https://es.tradingview.com/script/FYIHt6Ta-Previous-Day-and-Week-High-Low-Outcome-Record-FibAlgo/'><img src='assets/previous-day-high-gold-coin-flip.png' alt='Oro (OANDA), gráfico de 15 minutos, cierres diarios, 399 días de mercado del 1 de junio de 2025 al 23 de diciembre de 2026. El oro superó 203 veces el máximo del día anterior y en 100 de esos días cerró otra vez por debajo o en la línea. Al lanzar una moneda 203 veces suelen salir entre 88 y 115 caras. Mientras el oro subía de 3.303 a 5.021: 46 de 116, caras: de 48 a 68. Mientras bajaba de 5.015 a 3.626: 54 de 87, caras: de 35 a 52. Solo después se sabe en qué periodo estabas, así que esto no es una señal.' width='720'></a>

**Que el día cierre otra vez por debajo del máximo no significa que un corto haya ganado dinero.** El panel solo mira dónde cerró el día, no cuánto subió antes el precio. Mientras el oro bajaba, 54 de 87 días cerraron otra vez por debajo del máximo del día anterior; mientras subía, solo 46 de 116. Solo después se sabe en qué periodo estabas, así que esto no es una señal.

En las otras tres líneas el resultado también se parece al de lanzar una moneda. El precio rebasó alguna de ellas (el mínimo del día anterior, el máximo o el mínimo de la semana anterior) 266 veces y cerró otra vez dentro **134 veces**: cerca de la mitad, en total y en cada periodo.

El panel guarda como máximo unos 200 días, así que las cifras de arriba suman dos periodos: del 1 de junio de 2025 al 13 de marzo de 2026 y del 15 de marzo al 23 de diciembre de 2026. Por eso el corte cae en marzo; no elegimos la fecha. Tu panel solo muestra los días más recientes: hasta unos 200, o unos 55 en el gráfico de 15 minutos del plan gratuito. Con tan pocos días, el azar por sí solo puede llevar el resultado muy lejos de la mitad.

<p><a href='https://es.tradingview.com/script/FYIHt6Ta-Previous-Day-and-Week-High-Low-Outcome-Record-FibAlgo/'>Abrir en TradingView</a> · <a href='indicators/previous-day-week-high-low-outcome-record.pine'>Código</a> · <a href='https://fibalgo.com/es/library/previous-day-and-week-high-low-outcome-record?utm_source=github&utm_medium=referral&utm_campaign=readme_es'>Explicación en español</a></p>

### Event Stats: Up-Rate After Events vs Base Rate (estadística de eventos)

El RSI vuelve a subir por encima de 30. ¿Qué hace el precio después? Elige ese evento, o uno de los otros dos (un cierre por encima del máximo de 20 velas o una vela alcista grande), y la tabla de tu gráfico muestra qué hizo el precio `h` velas después (tú eliges `h`), junto al promedio de todas las velas. También avisa cuando la diferencia puede deberse al azar.

**En el gráfico de 1 hora, después de ese evento el precio estuvo más alto con algo más de frecuencia, pero en promedio no subió más de lo habitual.** Leímos la tabla diez veces: oro, EURUSD, GBPUSD, NAS100 y Bitcoin, dos periodos en cada uno, unos ocho años por mercado (seis en Bitcoin). Diez velas después de que el RSI volviera a superar 30, el precio estaba más alto en cerca del 54 % de 2.632 casos, frente al 51 % para todas las velas. El movimiento medio fue de +0,01 ATR, frente a +0,04 ATR en todas las velas (1 ATR es el tamaño de una vela promedio).

<a href='https://es.tradingview.com/script/XTglp3NU-Event-Stats-Up-Rate-After-Events-vs-Base-Rate-History-Only/'><img src='assets/rsi-30-five-markets-ten-hours-later.png' alt='El RSI (14) vuelve a superar 30 en gráficos de 1 hora de oro, EURUSD, GBPUSD, NAS100 y Bitcoin, 2.632 veces en total. Diez horas después, el precio estaba más alto en cerca del 54 % de los casos, frente a cerca del 51 % para cualquier hora. El movimiento medio fue de +0,01 ATR, frente a +0,04 ATR para cualquier hora. El precio subió un poco más a menudo, pero la caída media fue mayor que la subida media, así que las subidas y las bajadas casi se compensaron. Unos ocho años de datos, seis en Bitcoin, hasta el 24 de diciembre de 2026. Es un recuento del pasado, no una señal de compra.' width='720'></a>

**Un solo gráfico puede contar otra historia.** En nueve de las diez lecturas, la tabla mostró DIFFERENCE NOT SIGNIFICANT: el azar puede explicar la diferencia entre los movimientos medios. En la décima, EURUSD desde 2023, la tabla marcó la diferencia como fuera del intervalo del 95 % (el azar por sí solo produce algo así más o menos una de cada 20 veces): +0,34 ATR frente a −0,03 ATR en todas las velas. En los cuatro años anteriores, el mismo mercado dio −0,17 ATR frente a −0,05 ATR. Así que hasta la lectura más favorable depende de los años que elijas. En el gráfico del oro de 15 minutos, con datos hasta el 24 de diciembre de 2026 (ahí diez velas son solo dos horas y media), las cifras del mismo evento fueron malas: el precio estaba más alto en el 42 % de 237 casos, frente al 48 % para todas las velas, y el movimiento medio fue de −0,40 ATR frente a −0,08 ATR. La tabla también marcó esa diferencia como fuera del intervalo del 95 %. Allí probamos los tres eventos y la tabla solo marcó este. Cuantos más gráficos y eventos pruebes, más fácil es que el azar te dé uno así.

**Pruébalo:** abre un gráfico de 1 hora y elige `RSI crosses up through 30` en “Event”. El plan gratuito carga ahí unos 210 días de mercado, así que tus cifras serán distintas de las nuestras y variarán más. La vela abierta también cuenta, por lo que las cifras más recientes pueden cambiar hasta que cierre. Es estadística del pasado, no una señal de compra ni de venta.

**¿En tu gráfico el RSI acierta más que el azar?** [Compruébalo con tus propias velas en el navegador](https://fibalgo.github.io/technical-analysis-vs-coin-flip/) (en inglés), sin instalar nada. La página cuenta cuántas veces el precio estaba más alto 20 velas después de que el RSI volviera a superar 30, y cuántas estaba más bajo 20 velas después de que volviera a caer por debajo de 70. Al lado verás el mismo recuento en 1.000 mercados inventados en los que solo decide el azar. No es un porcentaje de aciertos de operaciones. También cuenta el MACD, las medias móviles, las Bandas de Bollinger y 19 patrones de velas. Para otros niveles del RSI, elige la regla del RSI en “Have a rule of your own?”, cambia `LOW, HIGH = 30, 70` y pulsa “Count my rule”. Necesitas un CSV con al menos 300 velas, y cuantas más, mejor: 3.000 velas dan solo unas 80 señales del RSI, y entonces cualquier resultado entre el 37 % y el 64 %, más o menos, puede ser suerte. MetaTrader 5 lo exporta gratis, TradingView a partir del plan Plus. Tu archivo no sale de tu dispositivo.

[Abrir en TradingView](https://es.tradingview.com/script/XTglp3NU-Event-Stats-Up-Rate-After-Events-vs-Base-Rate-History-Only/) · [Código](indicators/event-stats-up-rate.pine)

<table>
<tr>
<td width='50%' valign='top'>
<a href='https://es.tradingview.com/script/Ehi8E9aQ-Measured-Move-Fibonacci-Extension-Zones-FibAlgo/'><img src='https://fibalgo.com/images/showcase/v2/measured-move-fibonacci-extension-zones-card-960.webp' alt='Measured Move and Fibonacci Extension Zones en un gráfico: puntos A, B y C y una zona AB=CD por encima del precio' width='100%'></a>
<p><b>Measured Move &amp; Fibonacci Extension Zones (AB=CD y extensiones de Fibonacci)</b><br>Dibuja una zona donde el movimiento AB=CD y una extensión de Fibonacci coinciden en el mismo precio y el mercado ya giró antes; si no coinciden, dibuja solo una línea AB=CD. A cada zona le asigna otra al azar, igual de ancha y en el mismo lado del precio. El texto del gráfico muestra con qué frecuencia giró el precio en unas y en otras. Si los dos números se parecen, en ese gráfico las zonas no acertaron más que el azar. Son mediciones, no pronósticos.</p>
<p>Oro, 15 minutos, hasta el 24 de diciembre de 2026: el precio llegó a 25 de las últimas 50 zonas y giró en 11 (44 %). De las zonas al azar, alcanzó 22 y giró en 7 (32 %). Son pocos casos. Al poner “Figures” en “Full table” y “Zones counted” en 500 entran las 187 zonas del gráfico: <b>46 % frente a 45 %</b>. El plan gratuito carga menos velas: verás unas 45 zonas, y los dos porcentajes variarán más. Hay giro si, desde el cierre de la vela que toca la zona, el precio retrocede 1 ATR antes de avanzar otro tanto. Si esa vela cierra más allá del borde opuesto, no cuenta como giro.</p>
<p><a href='https://es.tradingview.com/script/Ehi8E9aQ-Measured-Move-Fibonacci-Extension-Zones-FibAlgo/'>Abrir en TradingView</a> · <a href='indicators/measured-move-fibonacci-extension-zones.pine'>Código</a> · <a href='https://fibalgo.com/es/library/measured-move-fibonacci-extension-zones?utm_source=github&utm_medium=referral&utm_campaign=readme_es'>Explicación en español</a></p>
</td>
<td width='50%' valign='top'>
<a href='https://es.tradingview.com/script/XnzWnj5H-Wyckoff-Cause-and-Effect-Count-FibAlgo/'><img src='https://fibalgo.com/images/showcase/v2/wyckoff-cause-and-effect-count-card-960.webp' alt='Wyckoff Cause and Effect Count en un gráfico: un rango marcado como Cause y una banda de objetivos marcada como Effect' width='100%'></a>
<p><b>Wyckoff Cause and Effect Count (causa y efecto, punto y figura)</b><br>Con el conteo de punto y figura de Wyckoff, mide un rango de trading ya terminado y dibuja la banda de objetivos resultante. También sigue un segundo objetivo, a la misma distancia en sentido contrario. El panel muestra con qué frecuencia llegó el precio a cada uno.</p>
<p>Oro, 15 minutos, hasta el 24 de diciembre de 2026: de 119 rangos, el precio alcanzó el objetivo del recuento en 61 y el opuesto en 68. Podía alcanzar ambos. En los 77 casos en que solo alcanzó uno, llegó 35 veces al del recuento y 42 al opuesto. El panel dice “gap could be chance” (la diferencia puede deberse al azar).</p>
<p><a href='https://es.tradingview.com/script/XnzWnj5H-Wyckoff-Cause-and-Effect-Count-FibAlgo/'>Abrir en TradingView</a> · <a href='indicators/wyckoff-cause-and-effect-count.pine'>Código</a> · <a href='https://fibalgo.com/es/library/wyckoff-cause-and-effect-count?utm_source=github&utm_medium=referral&utm_campaign=readme_es'>Explicación en español</a></p>
</td>
</tr>
<tr>
<td width='50%' valign='top'>
<a href='https://es.tradingview.com/script/fsuwwORA-FibAlgo-Wyckoff-Nine-Tests/'><img src='https://fibalgo.com/images/showcase/v2/wyckoff-nine-tests-card-960.webp' alt='Wyckoff Nine Tests en un gráfico: tabla con nueve pruebas de compra y nueve de venta, y un clímax de venta marcado en las velas' width='100%'></a>
<p><b>Wyckoff Nine Tests (las nueve pruebas de Wyckoff)</b><br>Puntúa en el gráfico las nueve pruebas de compra y las nueve de venta de Wyckoff, con un panel y alertas.</p>
<p><a href='https://es.tradingview.com/script/fsuwwORA-FibAlgo-Wyckoff-Nine-Tests/'>Abrir en TradingView</a> · <a href='indicators/wyckoff-nine-tests.pine'>Código</a> · <a href='https://fibalgo.com/es/library/wyckoff-nine-tests?utm_source=github&utm_medium=referral&utm_campaign=readme_es'>Explicación en español</a></p>
</td>
<td width='50%' valign='top'>
<a href='https://es.tradingview.com/script/NgUIOUIH-FibAlgo-Closed-Candle-Fib-Zone-Lite/'><img src='https://fibalgo.com/images/showcase/v2/closed-candle-fib-zone-lite-card-960.webp' alt='Closed-Candle Fib Zone Lite en un gráfico: niveles de Fibonacci del último swing y velas marcadas como Inside y Beyond' width='100%'></a>
<p><b>Closed-Candle Fib Zone Lite (retrocesos de Fibonacci)</b><br>Traza los retrocesos de Fibonacci sobre el último swing confirmado. Al cerrar cada vela, la marca como Inside, o como Beyond si cerró más allá del inicio del swing.</p>
<p><a href='https://es.tradingview.com/script/NgUIOUIH-FibAlgo-Closed-Candle-Fib-Zone-Lite/'>Abrir en TradingView</a> · <a href='indicators/closed-candle-fib-zone-lite.pine'>Código</a> · <a href='https://fibalgo.com/es/library/closed-candle-fib-zone-lite?utm_source=github&utm_medium=referral&utm_campaign=readme_es'>Explicación en español</a></p>
</td>
</tr>
<tr>
<td width='50%' valign='top'>
<a href='https://es.tradingview.com/script/5EVLqeu6-FibAlgo-Risk-Reward-Guardrail/'><img src='https://fibalgo.com/images/showcase/v2/risk-reward-guardrail-card-960.webp' alt='Risk and Reward Guardrail en un gráfico: precio de referencia, stop loss en -1R y take profit en 1R, 2R y 3R' width='100%'></a>
<p><b>Risk &amp; Reward Guardrail (tamaño de posición y riesgo)</b><br><strong>En USDJPY, el tipo de cambio predeterminado da un lotaje incorrecto. Introduce el valor de un yen en dólares en el campo de conversión de la divisa cotizada a USD.</strong> Calcula el tamaño de la posición con el saldo de tu cuenta, el riesgo por operación y la distancia al stop. Muestra un límite de pérdida diaria según el porcentaje que elijas. También marca el stop loss en -1R y los niveles de take profit en 1R, 2R y 3R, calculados con el ATR de velas cerradas. No lee tus operaciones reales ni da señales de compra o venta. Si tu cuenta o el símbolo no están en dólares, escribe el tipo de cambio en la configuración.</p>
<p><a href='https://es.tradingview.com/script/5EVLqeu6-FibAlgo-Risk-Reward-Guardrail/'>Abrir en TradingView</a> · <a href='indicators/risk-reward-guardrail.pine'>Código</a> · <a href='https://fibalgo.com/es/library/risk-reward-guardrail?utm_source=github&utm_medium=referral&utm_campaign=readme_es'>Explicación en español</a></p>
</td>
</tr>
</table>

Charts by TradingView

### Librería de Pine

- **ClosedBarFib (librería de Pine)** ([Abrir en TradingView](https://es.tradingview.com/script/q6l3c7Mr-ClosedBarFib/) · [Código](libraries/closedbarfib.pine)): funciones para trabajar con Fibonacci en velas cerradas: precio de cada nivel, ratio de retroceso, zona Inside o Beyond y actualización del swing con pivotes alternos.

## Cómo usarlos

1. Abre el enlace de TradingView y añade el indicador a tu gráfico.
2. O abre aquí el archivo `.pine`, cópialo en el editor de Pine de TradingView y haz clic en **Añadir al gráfico**.

Si el código de aquí no coincide con el de TradingView, vale el de TradingView.

## Más contenido gratis

**Más indicadores gratis, de código cerrado.** [Crea una cuenta gratis en FibAlgo](https://fibalgo.com/es/signup?plan=basic&utm_source=github&utm_medium=referral&utm_campaign=readme_es) y ábrelos desde [la biblioteca](https://fibalgo.com/es/library?utm_source=github&utm_medium=referral&utm_campaign=readme_es); cada uno tiene su explicación en español. Seis de ellos:

<table>
<tr>
<td width='33%' valign='top'>
<a href='https://fibalgo.com/es/library/ict-killzones-sessions?utm_source=github&utm_medium=referral&utm_campaign=readme_es&utm_content=ict-killzones-sessions'><img src='https://fibalgo.com/images/showcase/v2/ict-killzones-sessions-card-960.webp' alt='ICT Killzones and Sessions en un gráfico: cajas de las killzones de Asia, Londres y Nueva York mañana' width='100%'></a>
<p><a href='https://fibalgo.com/es/library/ict-killzones-sessions?utm_source=github&utm_medium=referral&utm_campaign=readme_es&utm_content=ict-killzones-sessions'><b>ICT Killzones &amp; Sessions</b></a><br>Dibuja en hora de Nueva York las cuatro killzones ICT: Asia 20:00–00:00, Londres 02:00–05:00, NY AM 08:30–11:00 y NY PM 13:30–16:00.</p>
</td>
<td width='33%' valign='top'>
<a href='https://fibalgo.com/es/library/ict-key-levels?utm_source=github&utm_medium=referral&utm_campaign=readme_es&utm_content=ict-key-levels'><img src='https://fibalgo.com/images/showcase/v2/ict-key-levels-card-960.webp' alt='ICT Key Levels en un gráfico: máximo y mínimo del día anterior, apertura semanal y Midnight Open' width='100%'></a>
<p><a href='https://fibalgo.com/es/library/ict-key-levels?utm_source=github&utm_medium=referral&utm_campaign=readme_es&utm_content=ict-key-levels'><b>ICT Key Levels</b></a><br>Dibuja los máximos y mínimos del día, la semana y el mes anteriores, las aperturas diaria, semanal y mensual, el Midnight Open y los máximos y mínimos de las sesiones.</p>
</td>
<td width='33%' valign='top'>
<a href='https://fibalgo.com/es/library/ict-silver-bullet?utm_source=github&utm_medium=referral&utm_campaign=readme_es&utm_content=ict-silver-bullet'><img src='https://fibalgo.com/images/showcase/v2/ict-silver-bullet-card-960.webp' alt='ICT Silver Bullet en un gráfico: la franja de 10:00 a 11:00 con un fair value gap dentro' width='100%'></a>
<p><a href='https://fibalgo.com/es/library/ict-silver-bullet?utm_source=github&utm_medium=referral&utm_campaign=readme_es&utm_content=ict-silver-bullet'><b>ICT Silver Bullet</b></a><br>Sombrea las tres horas del Silver Bullet en hora de Nueva York, que empiezan a las 03:00, 10:00 y 14:00, y marca los fair value gaps que se forman dentro.</p>
</td>
</tr>
<tr>
<td width='33%' valign='top'>
<a href='https://fibalgo.com/es/library/ict-midnight-open?utm_source=github&utm_medium=referral&utm_campaign=readme_es&utm_content=ict-midnight-open'><img src='https://fibalgo.com/images/showcase/v2/ict-midnight-open-card-960.webp' alt='ICT Midnight Open and True Day en un gráfico: la línea de Midnight Open a las 00:00 y la de Globex Open a las 18:00' width='100%'></a>
<p><a href='https://fibalgo.com/es/library/ict-midnight-open?utm_source=github&utm_medium=referral&utm_campaign=readme_es&utm_content=ict-midnight-open'><b>ICT Midnight Open &amp; True Day</b></a><br>Marca el Midnight Open de las 00:00 (hora de Nueva York), llamado habitualmente True Day Open en ICT, y el Globex Open de las 18:00.</p>
</td>
<td width='33%' valign='top'>
<a href='https://fibalgo.com/es/library/wyckoff-accumulation-distribution?utm_source=github&utm_medium=referral&utm_campaign=readme_es&utm_content=wyckoff-accumulation-distribution'><img src='https://fibalgo.com/images/showcase/v2/wyckoff-accumulation-distribution-card-960.webp' alt='Wyckoff Accumulation and Distribution en un gráfico: un rango de acumulación tras un clímax de venta' width='100%'></a>
<p><a href='https://fibalgo.com/es/library/wyckoff-accumulation-distribution?utm_source=github&utm_medium=referral&utm_campaign=readme_es&utm_content=wyckoff-accumulation-distribution'><b>Wyckoff Accumulation &amp; Distribution</b></a><br>Busca rangos de acumulación y distribución de Wyckoff, etiqueta eventos como SC, AR, ST, spring y SOS y sigue las fases A a E.</p>
</td>
<td width='33%' valign='top'>
<a href='https://fibalgo.com/es/library/wyckoff-vsa?utm_source=github&utm_medium=referral&utm_campaign=readme_es&utm_content=wyckoff-vsa'><img src='https://fibalgo.com/images/showcase/v2/wyckoff-vsa-card-960.webp' alt='Wyckoff Volume Spread Analysis en un gráfico: barras marcadas como Supply, Demand y No Demand, con su volumen' width='100%'></a>
<p><a href='https://fibalgo.com/es/library/wyckoff-vsa?utm_source=github&utm_medium=referral&utm_campaign=readme_es&utm_content=wyckoff-vsa'><b>Wyckoff Volume Spread Analysis</b></a><br>Compara volumen (esfuerzo) y spread (resultado) y etiqueta barras de demanda, oferta, no demand y no supply.</p>
</td>
</tr>
</table>

Charts by TradingView. Los demás cubren opening gaps, Power of 3, springs de Wyckoff y más.

- **Guías en español:** [Qué es un FVG y qué es un order block](https://fibalgo.com/es/education/fair-value-gap-and-order-block?utm_source=github&utm_medium=referral&utm_campaign=readme_es) · [Liquidez: cómo reconocer un barrido](https://fibalgo.com/es/education/liquidity-sweep?utm_source=github&utm_medium=referral&utm_campaign=readme_es) · [Método Wyckoff, fases A a E](https://fibalgo.com/es/education/wyckoff-accumulation-schematic?utm_source=github&utm_medium=referral&utm_campaign=readme_es) · [Fibonacci en trading](https://fibalgo.com/es/education/fibonacci-trading-strategy-complete-guide?utm_source=github&utm_medium=referral&utm_campaign=readme_es) · [30 patrones de velas japonesas, con PDF gratis](https://fibalgo.com/es/education/candlestick-patterns-cheat-sheet?utm_source=github&utm_medium=referral&utm_campaign=readme_es)
- **Calculadoras en el navegador, sin cuenta:** [Lotaje y tamaño de posición](https://fibalgo.com/es/tools/position-size-calculator?utm_source=github&utm_medium=referral&utm_campaign=readme_es) (cuentas en dólares) · [Lotaje de oro, XAUUSD](https://fibalgo.com/es/tools/gold-lot-size-calculator?utm_source=github&utm_medium=referral&utm_campaign=readme_es) · [Valor del pip](https://fibalgo.com/es/tools/pip-value-calculator?utm_source=github&utm_medium=referral&utm_campaign=readme_es) · [Riesgo/beneficio](https://fibalgo.com/es/tools/risk-reward-calculator?utm_source=github&utm_medium=referral&utm_campaign=readme_es) · [Fibonacci](https://fibalgo.com/es/tools/fibonacci-retracement-calculator?utm_source=github&utm_medium=referral&utm_campaign=readme_es) · [Drawdown para cuentas de fondeo](https://fibalgo.com/es/tools/prop-firm-drawdown-calculator?utm_source=github&utm_medium=referral&utm_campaign=readme_es) · [Puntos pivote](https://fibalgo.com/es/tools/pivot-point-calculator?utm_source=github&utm_medium=referral&utm_campaign=readme_es) · [Horarios del mercado y killzones](https://fibalgo.com/es/tools/trading-sessions-killzones?utm_source=github&utm_medium=referral&utm_campaign=readme_es)
- **Para practicar, sin cuenta:** [Simulador de trading](https://fibalgo.com/es/tools/trading-simulator?utm_source=github&utm_medium=referral&utm_campaign=readme_es) · [¿Cuál es el gráfico real?](https://fibalgo.com/es/tools/chart-game?utm_source=github&utm_medium=referral&utm_campaign=readme_es)
- **Python, en inglés:** [Backtest de ICT / SMC](https://github.com/FibAlgo/smart-money-concepts-backtest): compara order blocks, fair value gaps, barridos de liquidez, breaker blocks y OTE con el resultado de lanzar una moneda al aire. Usa tu CSV de TradingView o MetaTrader 5. Para la divergencia SMT hacen falta dos gráficos.
- **En inglés:** [Informe COT](https://fibalgo.com/tools/cot-report?utm_source=github&utm_medium=referral&utm_campaign=readme_es), con [datos y código en Python](https://github.com/FibAlgo/cot-index) · [Análisis técnico contra una moneda al aire](https://github.com/FibAlgo/technical-analysis-vs-coin-flip): cuántas veces acertaron el RSI, el MACD, los patrones de velas y las figuras chartistas en tipos de cambio desde 1974. También puedes probar el RSI, el MACD, los patrones de velas o tu propia regla [con tu propio gráfico, en el navegador](https://fibalgo.github.io/technical-analysis-vs-coin-flip/).
- **Código abierto, en inglés:** [Calculadora de lotaje](https://github.com/FibAlgo/position-size-calculator): un solo archivo HTML que funciona sin conexión, con versión en Python · [Simulador de pruebas de fondeo](https://github.com/FibAlgo/prop-firm-simulator): tu probabilidad de superar 44 pruebas de prop firms, en un solo archivo de Python · [Alertas de TradingView en Telegram](https://github.com/FibAlgo/tradingview-telegram-alerts): pega el JSON o usa un Cloudflare Worker, sin servidor propio · [Comprobador de actualizaciones de Pine Script](https://github.com/FibAlgo/pine-script-update-check): qué ajustes de tus usuarios vuelven a los valores predeterminados cuando actualizas tu script, medido en TradingView

Antes de pagar nada: [cómo comprobar quiénes somos y las condiciones de reembolso](https://fibalgo.com/es/trust?utm_source=github&utm_medium=referral&utm_campaign=readme_es).

## Comentarios

¿Un error en el código, una etiqueta equivocada o una descripción que no se entiende? Abre un issue, en español o en inglés. Indica el símbolo y la temporalidad y, si puedes, añade una captura.

Si te resulta útil, deja una estrella: ayuda a que otros traders lo encuentren.

## Licencia

[Mozilla Public License 2.0](LICENSE). © FibAlgo.
