# FibAlgo: indicadores gratis para TradingView (código abierto, Pine Script v6)

[English](README.md) · **Español** · [Português](README.pt-BR.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md)

Ocho indicadores de código abierto y una librería, todos en Pine Script v6. [FibAlgo](https://es.tradingview.com/u/FibAlgo/) los publica en TradingView con licencia MPL-2.0.

**Cuatro indicadores incluyen un grupo de control.** Previous Day and Week compara su resultado con lanzar una moneda al aire; Measured Move, con una zona al azar; Wyckoff Cause and Effect, con un objetivo a la misma distancia en sentido contrario; y Event Stats, con la media de todas las velas. También vendemos indicadores de pago; todo lo de aquí es gratis.

Material educativo, no es asesoramiento financiero. Si el código de aquí no coincide con el de TradingView, vale el de TradingView.

## Indicadores de código abierto

### ICT Session Killzones & Sweep Outcome Record (killzones de ICT)

En este gráfico del oro de 15 minutos, Londres barrió un solo lado del rango de Asia en **173 de 232 días de mercado**. A las 05:00 de Nueva York, al cierre de la killzone de Londres, el precio estaba de nuevo dentro del rango en el **38 % de esos 173 días**.

[![Rangos de Asia, Londres y Nueva York en el gráfico del oro de 15 minutos y tabla de barridos](assets/ict-killzones-xauusd-15m.png)](https://es.tradingview.com/script/vfbJz2cM-ICT-Session-Killzones-Sweep-Outcome-Record-FibAlgo/)

La tabla cuenta esos casos en el historial de tu gráfico. También compara Nueva York con Londres. Usa un gráfico de 1 hora o menos. Solo cuenta velas cerradas y no da señales de compra o venta.

[Abrir en TradingView](https://es.tradingview.com/script/vfbJz2cM-ICT-Session-Killzones-Sweep-Outcome-Record-FibAlgo/) · [Código](indicators/ict-session-killzones-sweep-outcome-record.pine)

**¿Es especial la killzone o pasa lo mismo a otras horas?** El gráfico de 1 hora carga más historial, así que contamos ahí: oro, EURUSD y GBPUSD, unos 1.030 días de mercado cada uno, hasta el 24 de diciembre de 2026. Después desplazamos juntos los tres horarios (Asia, Londres y Nueva York) a otros tres momentos del día. La tabla muestra con qué frecuencia el segundo periodo terminó con el precio otra vez dentro del rango del primero tras barrer un solo lado.

| Asia > London, gráfico de 1 hora | Oro | EURUSD | GBPUSD |
|---|---:|---:|---:|
| **Nueva York: horas de la killzone** | **38 %** (805) | **36 %** (745) | **28 %** (712) |
| Los Ángeles: 3 horas después | 39 % (819) | 28 % (878) | 32 % (863) |
| Dubái: 8 o 9 horas antes | 48 % (507) | 42 % (459) | 46 % (467) |
| Tokio: 13 o 14 horas antes | 38 % (616) | 37 % (649) | 35 % (675) |

**La killzone no tuvo el porcentaje más alto en ninguno de los tres mercados.** Tampoco en London > NY: 32 %, 35 % y 35 % en la killzone, y entre el 24 % y el 45 % a otras horas. “Asia > London” quiere decir que Londres barrió el rango de Asia. Entre paréntesis figura el número de barridos contados. No son porcentajes de aciertos. Al cambiar de ciudad cambia la hora, no el mercado; la diferencia horaria depende del horario de verano de Nueva York.

**Pruébalo:** abre un gráfico de 1 hora y, en “Time zone for all windows”, cambia `America/New_York` por `America/Los_Angeles`, `Asia/Dubai` o `Asia/Tokyo`. Luego mira en la tabla de tu gráfico la fila “Asia > London”, columna “One side, closed back in”. El plan gratuito carga unos 210 días de mercado en un gráfico de 1 hora y unos 55 en uno de 15 minutos, así que tus cifras no serán iguales a las nuestras. Además, los mercados se mueven menos a ciertas horas. Es una comprobación rápida, no una demostración. ¿Es algo más que suerte? [Pruébalo con tu propio gráfico](https://github.com/FibAlgo/smart-money-concepts-backtest#london-sweeps-asia-does-price-come-back) (en inglés).

### Previous Day and Week High-Low Outcome Record (máximos y mínimos anteriores)

El precio rebasa el máximo o el mínimo de ayer. Al cierre del día, ¿está otra vez dentro o sigue fuera? El panel cuenta los dos casos en tu gráfico y hace lo mismo con el máximo y el mínimo de la semana pasada al cierre de la semana.

Oro (OANDA), gráfico de 15 minutos, del 1 de junio de 2025 al 24 de diciembre de 2026: el precio superó 203 veces el máximo del día anterior. **En 100 de esos 203 días cerró otra vez por debajo.** Si lanzas una moneda 203 veces, lo normal es que salgan entre 88 y 115 caras.

<a href='https://es.tradingview.com/script/FYIHt6Ta-Previous-Day-and-Week-High-Low-Outcome-Record-FibAlgo/'><img src='assets/previous-day-high-gold-coin-flip.png' alt='Oro (OANDA), gráfico de 15 minutos, cierres diarios, 399 días de mercado del 1 de junio de 2025 al 24 de diciembre de 2026. El oro superó 203 veces el máximo del día anterior y en 100 de esos días cerró otra vez por debajo o en la línea. Al lanzar una moneda 203 veces suelen salir entre 88 y 115 caras. Mientras el oro subía de 3.303 a 5.021: 46 de 116, caras: de 48 a 68. Mientras bajaba de 5.015 a 3.626: 54 de 87, caras: de 35 a 52. Solo después se sabe en qué periodo estabas, así que esto no es una señal.' width='720'></a>

Las dos mitades se inclinan en sentidos opuestos. Mientras el oro subía de 3.303 a 5.021, cerró otra vez por debajo en 46 de 116 casos (caras: de 48 a 68). Mientras bajaba de 5.015 a 3.626, en 54 de 87 (caras: de 35 a 52). Solo después se sabe en qué periodo estabas, así que esto no es una señal.

Si sumamos el mínimo de ayer y el máximo y el mínimo de la semana pasada, el precio cerró otra vez dentro **234 de 469 veces**, casi exactamente la mitad. “Dentro” quiere decir otra vez por debajo de un máximo, por encima de un mínimo o justo en la línea. El panel no abarca tanto historial de una sola vez, así que lo leímos dos veces: una con datos hasta el 13 de marzo de 2026 y otra hasta el 24 de diciembre de 2026. En total son 399 días de mercado.

<p><a href='https://es.tradingview.com/script/FYIHt6Ta-Previous-Day-and-Week-High-Low-Outcome-Record-FibAlgo/'>Abrir en TradingView</a> · <a href='indicators/previous-day-week-high-low-outcome-record.pine'>Código</a> · <a href='https://fibalgo.com/es/library/previous-day-and-week-high-low-outcome-record?utm_source=github&utm_medium=referral&utm_campaign=readme_es'>Explicación en español</a></p>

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

### Más scripts de código abierto

- **Event Stats: Up-Rate After Events vs Base Rate (estadística de eventos)** ([Abrir en TradingView](https://es.tradingview.com/script/XTglp3NU-Event-Stats-Up-Rate-After-Events-vs-Base-Rate-History-Only/) · [Código](indicators/event-stats-up-rate.pine)): elige uno de tres eventos, por ejemplo, que el RSI vuelva a subir por encima de 30. La tabla muestra qué hizo el precio `h` velas después (tú eliges `h`), junto a la media de todas las velas, y avisa cuando la diferencia puede deberse al azar. Incluye la vela abierta, así que las cifras más recientes pueden cambiar hasta que cierre. Es estadística, no una señal ni un pronóstico.

  Oro, 15 minutos, hasta el 24 de diciembre de 2026: diez velas después de que el RSI volviera a superar 30, el precio estaba más alto en el 42 % de 237 casos, frente al 48 % para todas las velas. De media bajó 0,40 ATR, frente a 0,08 ATR en todas las velas. El panel señala que la diferencia entre los movimientos medios queda fuera del intervalo del 95 %, no la diferencia entre los porcentajes de subidas. Los otros dos eventos no destacaron. Con tres pruebas, una puede destacar por azar.

- **ClosedBarFib (librería de Pine)** ([Abrir en TradingView](https://es.tradingview.com/script/q6l3c7Mr-ClosedBarFib/) · [Código](libraries/closedbarfib.pine)): funciones para trabajar con Fibonacci en velas cerradas: precio de cada nivel, ratio de retroceso, zona Inside o Beyond y actualización del swing con pivotes alternos.

## Cómo usarlos

1. Abre el enlace de TradingView y añade el indicador a tu gráfico.
2. O abre aquí el archivo `.pine`, cópialo en el editor de Pine de TradingView y haz clic en **Añadir al gráfico**.

## Más contenido gratis

**29 indicadores gratis más, de código cerrado.** [Crea una cuenta gratis en FibAlgo](https://fibalgo.com/es/signup?plan=basic&utm_source=github&utm_medium=referral&utm_campaign=readme_es) y ábrelos desde [la biblioteca](https://fibalgo.com/es/library?utm_source=github&utm_medium=referral&utm_campaign=readme_es); cada uno tiene su explicación en español. Seis de ellos:

<table>
<tr>
<td width='33%' valign='top'>
<a href='https://fibalgo.com/es/library/ict-killzones-sessions?utm_source=github&utm_medium=referral&utm_campaign=readme_es&utm_content=ict-killzones-sessions'><img src='https://fibalgo.com/images/showcase/v2/ict-killzones-sessions-card-960.webp' alt='ICT Killzones and Sessions en un gráfico: cajas de las killzones de Asia, Londres y Nueva York mañana' width='100%'></a>
<p><a href='https://fibalgo.com/es/library/ict-killzones-sessions?utm_source=github&utm_medium=referral&utm_campaign=readme_es&utm_content=ict-killzones-sessions'><b>ICT Killzones &amp; Sessions</b></a><br>Dibuja en hora de Nueva York las cuatro killzones ICT: Asia 20:00–00:00, Londres 02:00–05:00, NY AM 08:30–11:00 y NY PM 13:30–16:00.</p>
</td>
<td width='33%' valign='top'>
<a href='https://fibalgo.com/es/library/ict-order-blocks?utm_source=github&utm_medium=referral&utm_campaign=readme_es&utm_content=ict-order-blocks'><img src='https://fibalgo.com/images/showcase/v2/ict-order-blocks-card-960.webp' alt='ICT Order Blocks en un gráfico: un order block bajista y otro roto que pasó a ser breaker block' width='100%'></a>
<p><a href='https://fibalgo.com/es/library/ict-order-blocks?utm_source=github&utm_medium=referral&utm_campaign=readme_es&utm_content=ict-order-blocks'><b>ICT Order Blocks</b></a><br>Detecta order blocks ICT, convierte los fallidos en breaker blocks, sigue su mitigación y puntúa la fuerza de cada bloque.</p>
</td>
<td width='33%' valign='top'>
<a href='https://fibalgo.com/es/library/ict-market-structure?utm_source=github&utm_medium=referral&utm_campaign=readme_es&utm_content=ict-market-structure'><img src='https://fibalgo.com/images/showcase/v2/ict-market-structure-card-960.webp' alt='ICT Market Structure en un gráfico: líneas de CHoCH, MSS y BOS, con puntos de giro marcados como LL, HL y HH' width='100%'></a>
<p><a href='https://fibalgo.com/es/library/ict-market-structure?utm_source=github&utm_medium=referral&utm_campaign=readme_es&utm_content=ict-market-structure'><b>ICT Market Structure</b></a><br>Marca break of structure (BOS), change of character (CHoCH) y market structure shift (MSS), con puntos de giro HH, HL, LH y LL.</p>
</td>
</tr>
<tr>
<td width='33%' valign='top'>
<a href='https://fibalgo.com/es/library/ict-midnight-open?utm_source=github&utm_medium=referral&utm_campaign=readme_es&utm_content=ict-midnight-open'><img src='https://fibalgo.com/images/showcase/v2/ict-midnight-open-card-960.webp' alt='ICT Midnight Open and True Day en un gráfico: la línea de Midnight Open a las 00:00 y la de Globex Open a las 18:00' width='100%'></a>
<p><a href='https://fibalgo.com/es/library/ict-midnight-open?utm_source=github&utm_medium=referral&utm_campaign=readme_es&utm_content=ict-midnight-open'><b>ICT Midnight Open &amp; True Day</b></a><br>Marca el Midnight Open de las 00:00 (hora de Nueva York), llamado habitualmente True Day Open en ICT, y el Globex Open de las 18:00.</p>
</td>
<td width='33%' valign='top'>
<a href='https://fibalgo.com/es/library/ict-liquidity-levels?utm_source=github&utm_medium=referral&utm_campaign=readme_es&utm_content=ict-liquidity-levels'><img src='https://fibalgo.com/images/showcase/v2/ict-liquidity-levels-card-960.webp' alt='ICT Liquidity Levels en un gráfico: línea de buy side, línea de sell side y dos equal lows' width='100%'></a>
<p><a href='https://fibalgo.com/es/library/ict-liquidity-levels?utm_source=github&utm_medium=referral&utm_campaign=readme_es&utm_content=ict-liquidity-levels'><b>ICT Liquidity Levels</b></a><br>Mapea la liquidez buy side y sell side, equal highs y equal lows, y los barridos de liquidez, también desde temporalidades mayores.</p>
</td>
<td width='33%' valign='top'>
<a href='https://fibalgo.com/es/library/wyckoff-vsa?utm_source=github&utm_medium=referral&utm_campaign=readme_es&utm_content=wyckoff-vsa'><img src='https://fibalgo.com/images/showcase/v2/wyckoff-vsa-card-960.webp' alt='Wyckoff Volume Spread Analysis en un gráfico: barras marcadas como Supply, Demand y No Demand, con su volumen' width='100%'></a>
<p><a href='https://fibalgo.com/es/library/wyckoff-vsa?utm_source=github&utm_medium=referral&utm_campaign=readme_es&utm_content=wyckoff-vsa'><b>Wyckoff Volume Spread Analysis</b></a><br>Compara volumen (esfuerzo) y spread (resultado) y etiqueta barras de demanda, oferta, no demand y no supply.</p>
</td>
</tr>
</table>

Charts by TradingView. Los otros 23 cubren fair value gaps, opening gaps, acumulación de Wyckoff y más.

- **Guías en español:** [Qué es un FVG y qué es un order block](https://fibalgo.com/es/education/fair-value-gap-and-order-block?utm_source=github&utm_medium=referral&utm_campaign=readme_es) · [Liquidez: cómo reconocer un barrido](https://fibalgo.com/es/education/liquidity-sweep?utm_source=github&utm_medium=referral&utm_campaign=readme_es) · [Método Wyckoff, fases A a E](https://fibalgo.com/es/education/wyckoff-accumulation-schematic?utm_source=github&utm_medium=referral&utm_campaign=readme_es) · [Fibonacci en trading](https://fibalgo.com/es/education/fibonacci-trading-strategy-complete-guide?utm_source=github&utm_medium=referral&utm_campaign=readme_es) · [30 patrones de velas japonesas, con PDF gratis](https://fibalgo.com/es/education/candlestick-patterns-cheat-sheet?utm_source=github&utm_medium=referral&utm_campaign=readme_es)
- **Calculadoras en el navegador, sin cuenta:** [Lotaje y tamaño de posición](https://fibalgo.com/es/tools/position-size-calculator?utm_source=github&utm_medium=referral&utm_campaign=readme_es) (cuentas en dólares) · [Lotaje de oro, XAUUSD](https://fibalgo.com/es/tools/gold-lot-size-calculator?utm_source=github&utm_medium=referral&utm_campaign=readme_es) · [Valor del pip](https://fibalgo.com/es/tools/pip-value-calculator?utm_source=github&utm_medium=referral&utm_campaign=readme_es) · [Riesgo/beneficio](https://fibalgo.com/es/tools/risk-reward-calculator?utm_source=github&utm_medium=referral&utm_campaign=readme_es) · [Fibonacci](https://fibalgo.com/es/tools/fibonacci-retracement-calculator?utm_source=github&utm_medium=referral&utm_campaign=readme_es) · [Drawdown para cuentas de fondeo](https://fibalgo.com/es/tools/prop-firm-drawdown-calculator?utm_source=github&utm_medium=referral&utm_campaign=readme_es) · [Puntos pivote](https://fibalgo.com/es/tools/pivot-point-calculator?utm_source=github&utm_medium=referral&utm_campaign=readme_es) · [Horarios del mercado y killzones](https://fibalgo.com/es/tools/trading-sessions-killzones?utm_source=github&utm_medium=referral&utm_campaign=readme_es)
- **Para practicar, sin cuenta:** [Simulador de trading](https://fibalgo.com/es/tools/trading-simulator?utm_source=github&utm_medium=referral&utm_campaign=readme_es) · [¿Cuál es el gráfico real?](https://fibalgo.com/es/tools/chart-game?utm_source=github&utm_medium=referral&utm_campaign=readme_es)
- **Python, en inglés:** [Backtest de ICT / SMC](https://github.com/FibAlgo/smart-money-concepts-backtest): compara order blocks, barridos de liquidez, breaker blocks y OTE con el resultado de lanzar una moneda al aire. Usa tu CSV de TradingView o MetaTrader 5. Para la divergencia SMT hacen falta dos gráficos.
- **En inglés:** [Informe COT](https://fibalgo.com/tools/cot-report?utm_source=github&utm_medium=referral&utm_campaign=readme_es), con [datos y código en Python](https://github.com/FibAlgo/cot-index) · [Análisis técnico contra una moneda al aire](https://github.com/FibAlgo/technical-analysis-vs-coin-flip): cuántas veces acertaron el RSI, el MACD, los patrones de velas y las figuras chartistas en tipos de cambio desde 1974. También puedes probar tu propia regla.
- **Código abierto, en inglés:** [Calculadora de lotaje](https://github.com/FibAlgo/position-size-calculator): un solo archivo HTML que funciona sin conexión, con versión en Python · [Simulador de pruebas de fondeo](https://github.com/FibAlgo/prop-firm-simulator): tu probabilidad de superar 44 pruebas de prop firms, en un solo archivo de Python · [Alertas de TradingView en Telegram](https://github.com/FibAlgo/tradingview-telegram-alerts): pega el JSON o usa un Cloudflare Worker, sin servidor propio · [Comprobador de actualizaciones de Pine Script](https://github.com/FibAlgo/pine-script-update-check): qué ajustes de tus usuarios vuelven a los valores predeterminados cuando actualizas tu script, medido en TradingView

Antes de pagar nada: [cómo comprobar quiénes somos y las condiciones de reembolso](https://fibalgo.com/es/trust?utm_source=github&utm_medium=referral&utm_campaign=readme_es).

## Comentarios

¿Un error en el código, una etiqueta equivocada o una descripción que no se entiende? Abre un issue, en español o en inglés. Indica el símbolo y la temporalidad y, si puedes, añade una captura.

Si te resulta útil, deja una estrella: ayuda a que otros traders lo encuentren.

## Licencia

[Mozilla Public License 2.0](LICENSE). © FibAlgo.
