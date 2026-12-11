# T3 · Capítulo 3: Modelización de Empresas II

> Temporada 3 — La tesis de inversión · Fuente: [página del capítulo](https://www.capitalfaktoryresearch.com/el-origen-del-inversor/t3-captulo-3-modelizacin-de-empresas-ii) · [Vídeo](https://www.youtube.com/watch?v=XquYT4LwAhY)

<div class="video-embed">
<iframe src="https://www.youtube.com/embed/XquYT4LwAhY" title="Vídeo de la lección en YouTube" loading="lazy" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
</div>

## Qué vas a aprender

- A terminar la cuenta de resultados proyectada, desde las ventas hasta el beneficio neto, sin proyectar todavía los intereses.
- A elegir, partida a partida, entre proyectar un gasto como porcentaje de las ventas o en cifra absoluta.
- A ajustar un ratio por puntos porcentuales sin confundirlos con un porcentaje relativo.
- A leer el EBIT, el EBITDA y el EBIT ajustado sin tomar ninguna de las tres líneas como «la verdadera» por sistema.
- A cerrar el tramo final —impuestos, beneficio neto, BPA y dividendo— dejando cada supuesto a la vista.

## Antes de empezar

- Prerrequisito: [hipótesis clave de la tesis](01-estructura-de-una-tesis.md) — Supuesto futuro comprobable del que depende buena parte de la tesis y que luego se modeliza.
- Prerrequisito: [desglose de ingresos por segmento](02-modelizacion-i.md) — Separación de las ventas por líneas de negocio para proyectar cada línea con sus propias hipótesis.
- Prerrequisito: [crecimiento por volumen](02-modelizacion-i.md) — Parte del cambio de ventas atribuida a vender más o menos unidades.
- Prerrequisito: [crecimiento por precio](02-modelizacion-i.md) — Parte del cambio de ventas atribuida a cobrar más o menos por unidad, incluida la mezcla si se declara.
- Prerrequisito: [ratio de gasto sobre ventas](02-modelizacion-i.md) — Gasto de una partida dividido entre las ventas; mide su peso habitual y sirve de base para proyectarlo.
- Prerrequisito: [gasto no recurrente](02-modelizacion-i.md) — Gasto que no se espera repetir cada año y que se separa del gasto habitual antes de proyectar.
- Prerrequisito: [coste de los bienes vendidos](02-modelizacion-i.md) — Coste directo de producir o comprar lo vendido en el periodo.
- Prerrequisito: [cuenta de resultados](../temporada-1/03-el-lenguaje-del-beneficio.md) — Estado que muestra ventas, gastos y beneficio de un periodo, de arriba abajo.
- Prerrequisito: [beneficio bruto](../temporada-1/03-el-lenguaje-del-beneficio.md) — Ventas menos el coste directo de lo vendido.
- Prerrequisito: [margen bruto](../temporada-1/03-el-lenguaje-del-beneficio.md) — Beneficio bruto dividido entre las ventas, en porcentaje.
- Prerrequisito: [EBIT](../temporada-1/03-el-lenguaje-del-beneficio.md) — Beneficio antes de intereses e impuestos, tras contar el desgaste de los activos.
- Prerrequisito: [EBITDA](../temporada-1/03-el-lenguaje-del-beneficio.md) — EBIT más depreciación y amortización; antes de intereses e impuestos.

Estos conceptos se explican aquí por primera vez:

- punto porcentual
- proyección por porcentaje de ventas
- proyección en cifra absoluta
- EBIT ajustado
- tasa impositiva normalizada

El capítulo anterior dejó los ingresos proyectados por segmento y los gastos solo preparados. Este capítulo los cierra: proyecta el coste de los bienes vendidos, cada gasto operativo y el bloque de otros gastos, y baja hasta el beneficio neto. Queda fuera, a propósito, el cargo de intereses. Por eso el beneficio antes de impuestos proyectado de esta hoja es, todavía, el EBIT: es un cierre provisional de la cuenta, no la afirmación de que la empresa no pague intereses.

## Conceptos desde cero

### 1. Qué se cierra hoy y qué queda fuera

El mapa de la hoja no cambia. Sigue el orden de la temporada 1: ventas de cada línea y su total; coste de los bienes vendidos; beneficio bruto; gastos operativos; EBIT y EBITDA. Hoy se añaden dos pisos más:

1. **El bloque de otros gastos y las líneas ajustadas.** Debajo de los gastos habituales se separan las partidas no recurrentes ya preparadas en el capítulo anterior, y se calculan un EBIT ajustado y un EBITDA ajustado que las excluyen.
2. **El tramo final hasta el beneficio neto.** Impuesto sobre el beneficio antes de impuestos, beneficio neto, número de acciones, BPA, payout y dividendo por acción.

Lo que **no** entra hoy: el gasto y el ingreso por intereses, los intereses minoritarios y cualquier partida de balance o de caja. Esos llegarán con los capítulos 4 y 5, cuando la deuda se proyecte en el balance. Hasta entonces, toda celda de intereses en los años proyectados queda vacía y el impuesto se aplica sobre el EBIT.

!!! example "Ejemplo"
    Una empresa ficticia enseña dos columnas nuevas al final de su cuenta: «EBT = EBIT, intereses pendientes» y «impuesto, 22 % sobre ese EBT provisional». Nada está mal en provisionalizar así, siempre que la hoja diga en voz alta qué falta. El error sería presentar ese neto como cerrado cuando todavía no contiene el coste de la deuda.

La tarea que propone la propia página del capítulo lo dice sin rodeos: replicar desde cero el Excel de la clase **solo hasta el punto alcanzado hoy, es decir, toda la cuenta de resultados excepto el cargo de intereses**.

### 2. El procedimiento en Excel, paso a paso

La hoja de la clase trabaja con dos métodos distintos de proyectar un gasto. Aprender a elegir entre ellos es el corazón del capítulo.

- La **proyección por porcentaje de ventas** proyecta una partida aplicando un porcentaje supuesto de las ventas de cada año: gasto del año = ventas del año × porcentaje supuesto.
- La **proyección en cifra absoluta** proyecta una partida en dinero, año a año, con su propio crecimiento o recorte, sin ligarla a las ventas del año.

| Pregunta para cada partida | Si la respuesta es sí | Método natural |
|---|---|---|
| ¿El gasto acompaña a lo vendido, como el coste directo? | Varía cuando varían las ventas | Porcentaje de ventas |
| ¿Es una decisión de gasto en dinero —recortar, mantener, crecer a un ritmo propio—? | Lo decide quien gasta, no las ventas | Cifra absoluta |
| ¿Su peso histórico sobre las ventas es estable? | El porcentaje tiene historia que lo sostiene | Porcentaje de ventas |
| ¿El porcentaje histórico salta porque las ventas caen y el gasto no? | Atar el gasto a las ventas inventaría un recorte falso | Cifra absoluta |

El procedimiento ordenado, para replicar la hoja desde cero, es este:

1. **Parte de la hoja del capítulo 2.** No rehagas los ingresos: volumen y precio por segmento ya están escritos y cuadrados con el histórico.
2. **Crea un bloque de ratios debajo de la cuenta**, como hace la hoja de la clase. Cada fila divide una partida entre las ventas del mismo año. Como los gastos van en negativo, esos ratios salen también en negativo: anótalo una sola vez y no lo vuelvas a discutir.
3. **Escribe los supuestos proyectados de cada ratio**, año a año, en las columnas con letra E. La hoja de la clase ajusta el coste de los bienes vendidos en pasos pequeños de 0,25 puntos por año (sección 3). Esos pasos son la hipótesis: no un número pegado sin más.
4. **Proyecta el coste de los bienes vendidos con una fórmula** que multiplica las ventas de cada año por su ratio supuesto: `coste = ventas × ratio`. El beneficio bruto y el margen bruto siguen saliendo por suma y división, como en el histórico.
5. **Proyecta los gastos generales y administrativos en cifra absoluta.** La hoja aplica sobre el último año real un recorte del 5 % y después un aumento del 2 % en el primer año proyectado, y ritmos propios en los siguientes. El ratio de esta partida no se supone: se calcula después, leyendo el resultado.
6. **Proyecta investigación y desarrollo y la depreciación y amortización como porcentaje de las ventas.** En ambos casos la hoja mueve mucho el porcentaje el primer año, lo deja estable después y lo anota en el bloque de ratios.
7. **No rellenes la línea de marketing y ventas si la fuente no la separa.** En la hoja de la clase esa fila queda vacía: el gasto combinado de la fuente no se reparte a mano. Una fila vacía y anotada vale más que una cifra inventada (capítulo 2, sección 5).
8. **Proyecta el bloque de otros gastos partida a partida**, cada una con su método: las opciones sobre acciones como porcentaje de las ventas, la reestructuración en cifra absoluta y los deterioros y otros no recurrentes a cero (sección 4).
9. **Suma los gastos totales con una fórmula** y deja que el EBIT, el EBITDA y sus márgenes salgan de la escalera conocida. Calcula también las versiones ajustadas restando el bloque de otros gastos (sección 5).
10. **Cierra la cuenta sin intereses.** Escribe una fila de tipo impositivo estable, aplícala al beneficio antes de impuestos de cada año, resta la provisión, divide el neto entre el número de acciones y aplica el payout supuesto para obtener el dividendo por acción (sección 6).
11. **Pasa los chequeos de la sección 7 antes de dar la hoja por terminada.** Una cuenta que suma bien pero cuenta una historia imposible sigue siendo un mal modelo.

!!! example "Ejemplo"
    Una empresa ficticia de repuestos gasta 50 millones al año en administración cuando vende 100: es el 50 % de las ventas. Supón que ese gasto crece un 3 % en dinero, hasta 51,5, mientras las ventas caen un 10 %, hasta 90. El ratio sube solo al 57,2 %, sin que nadie haya decidido gastar más. Proyectar en cifra absoluta obliga a decir «el gasto sube un 3 %», y el ratio resultante cuenta el resto de la historia.

### 3. Coste de los bienes vendidos: el ratio se mueve en puntos porcentuales

El **coste de los bienes vendidos** ya lo conoces: es el coste directo de producir o comprar lo vendido en el periodo. En el capítulo 2 solo calculaste su peso histórico sobre las ventas. Hoy ese peso se convierte en hipótesis.

La hoja de la clase supone que el ratio mejora despacio: baja 0,25 puntos por año, del 26,0 % de 2025 al 25,8 % en 2026E y al 24,8 % en 2030E. Ahí aparece la palabra que hay que dominar:

El **punto porcentual** es la diferencia aritmética entre dos porcentajes. Pasar del 26 % al 25,75 % es bajar 0,25 puntos porcentuales. No es bajar un 0,25 %: eso sería multiplicar el 26 % por 0,9975 y quedarse en el 25,94 %. La diferencia parece pequeña en un año y es justo el tipo de error que, repetido en cinco años y en cuatro partidas, mueve el margen sin que nadie sepa por qué.

Con el ratio escrito, la fórmula es la de la sección 2 y el margen bruto se lee al revés: si el coste pesa el 25,8 % de las ventas, el margen bruto de ese año es el 74,2 %. En la hoja de la clase el margen bruto proyectado sube del 74,0 % real de 2025 al 74,2 % en 2026E y al 75,2 % en 2030E. Compara esa subida con el histórico (entre el 71,3 % y el 77,2 %) antes de creértela: la hoja supone recuperar solo una parte del margen perdido, no volver al máximo.

!!! example "Ejemplo"
    Una empresa ficticia vende 100 millones y su coste de lo vendido es el 26 %: gasta 26 y le quedan 74 de beneficio bruto. Al año siguiente vende 104 y el ratio baja 0,25 puntos, al 25,75 %. El coste es 104 × 0,2575 = 26,78 millones y el margen bruto sube al 74,25 %. Has movido el margen sin tocar ningún precio: solo has supuesto un coste algo más eficiente por cada unidad vendida.

### 4. Los gastos, uno a uno: método, supuesto y ratio resultante

Con el coste en su sitio, la hoja proyecta cada gasto con el método que su historia justifica. La lectura correcta de cada línea tiene tres datos que no pueden confundirse: el **método** elegido, la **cifra** que sale y el **ratio** resultante sobre las ventas.

**Gastos generales y administrativos (cifra absoluta).** Es la partida grande de la cuenta y la hoja no la ata a las ventas: aplica un recorte supuesto sobre 2025 y después crecimientos propios año a año. El resultado es un gasto que baja un 3,1 % en 2026E y luego crece despacio, mientras las ventas se recuperan. Por eso su ratio sobre las ventas baja del 55,9 % real de 2025 al 54,8 % en 2026E y al 51,5 % en 2030E. Si esas ventas no se recuperaran, el mismo gasto en dinero daría un ratio mucho peor: el supuesto fuerte de esta línea vive en el denominador, en la fila de ingresos del capítulo 2.

**Investigación y desarrollo (porcentaje de las ventas).** La hoja supone un peso algo mayor: el ratio sube del 2,2 % real de 2025 al 2,4 % en 2026E y al 2,5 % desde 2027E, donde queda estable. En dinero, la partida crece porque las ventas crecen, no porque el porcentaje se dispare.

**Depreciación y amortización (porcentaje de las ventas).** El ratio se queda cerca del 5,9 % de las ventas los cinco años proyectados. Es el gasto que representa el desgaste de los activos ya comprados; atarlo a las ventas es la simplificación de esta hoja, y conviene saber que lo es: una empresa que invierta mucho más en activos rompería ese porcentaje, y eso se verán en el capítulo 4 con el balance.

**El bloque de otros gastos (método por partida).** Aquí la hoja separa tres historias distintas y no conviene fundirlas:

- **Opciones sobre acciones:** se proyectan como porcentaje de las ventas, con el mismo peso del último año real, en torno al 2,1 % anual. Se esperan cada año, con importes crecientes si crecen las ventas.
- **Costes de reestructuración:** en cifra absoluta, con un importe alto el primer año proyectado y menor después.
- **Deterioros y otros no recurrentes:** a cero los cinco años. Esa es una hipótesis escrita —«no se repiten deterioros ni extraordinarios»— y se defiende o se revisa como cualquier otra fila, capítulo 2 mediante.

!!! example "Ejemplo"
    Una empresa ficticia registra reestructuraciones tres años seguidos y tu primer borrador las mete en el bloque de otros gastos y las proyecta a cero desde el primer año. La hoja está diciendo dos veces lo mismo: «esto no es habitual» y «nunca volverá a pasar». La segunda frase es la que hay que poder defender con la tesis en la mano; si no puedes, deja un importe de reestructuración en cifra absoluta y di por qué.

Separar no es perdonar, y esta sección deja además un aviso de clasificación que la hoja obedece: si la fuente presenta los gastos generales y de venta combinados, no se crea una segunda fila de marketing con una cifra, porque el mismo gasto entraría dos veces.

### 5. EBIT, EBITDA y EBIT ajustado: tres lecturas, no tres verdades

Terminada la escalera de gastos, la hoja calcula el EBIT —beneficio antes de intereses e impuestos, tras contar el desgaste de los activos— y el EBITDA sumándole la depreciación y amortización. Y construye una tercera línea:

El **EBIT ajustado** es el EBIT sin el bloque de otros gastos separados como no habituales. En la hoja es una resta de dos filas: EBIT menos otros gastos. Como los otros gastos van en negativo, el ajustado queda por encima del EBIT en la diferencia exacta del bloque.

Las tres líneas hay que leerlas juntas, porque cada una contesta a una pregunta distinta:

| Línea | Qué contesta | Qué esconde |
|---|---|---|
| EBIT | ¿Qué gana el negocio tras todos sus gastos, incluido el desgaste? | Nada: muestra también el ruido |
| EBITDA | ¿Qué gana antes del desgaste de los activos? | El coste de reponer lo que se desgasta |
| EBIT ajustado | ¿Qué gana sin las partidas separadas como no habituales? | Que esas partidas pueden repetirse |

El punto delicado está en la tercera fila. En la hoja de la clase, el bloque excluido incluye las opciones sobre acciones, que se proyectan todos los años como porcentaje de las ventas. Es decir: el EBIT ajustado excluye una partida que sí se espera cada año. Eso no lo invalida como lectura —sirve para comparar el motor recurrente entre años—, pero prohíbe usarlo como «el beneficio verdadero» y olvidar el EBIT de al lado. La pareja correcta de lectura es siempre esta: EBIT para lo que la cuenta declara, EBIT ajustado para ver el negocio sin ese bloque, y la diferencia entre ambos para vigilar cuánto ruido estás sacando cada año.

!!! example "Ejemplo"
    Una empresa ficticia presenta un EBIT de 80 millones y un bloque de otros gastos de 30: reestructuración, 20, y opciones sobre acciones, 10. Su EBIT ajustado es 110. Si las opciones se repiten cada año, esos 10 no son ruido: son parte del coste de pagar a su gente. El ajustado sirve para comparar motores; el EBIT sirve para no perder de vista lo que la empresa declara haber ganado.

En márgenes, la hoja de la clase deja una recuperación parcial: el margen operativo pasa del −5,5 % real de 2025 al 5,6 % en 2026E y al 12,4 % en 2030E, y el margen operativo ajustado, del 11,1 % al 15,4 % en los mismos años. Incluso en 2030E ambos quedan por debajo de los niveles de 2019. Ese contraste con el histórico es un chequeo más, no una foto para el olvido.

### 6. Debajo del EBIT: impuestos, neto, BPA y dividendo

Sin intereses proyectados, el beneficio antes de impuestos (EBT) de cada año proyectado es el propio EBIT. Sobre él, la hoja aplica el impuesto con un tipo estable:

La **tasa impositiva normalizada** es el tipo estable aplicado al beneficio antes de impuestos en lugar del tipo raro de un año concreto. La hoja la fija en el 22 % para todos los años proyectados. Fíjate en por qué hace falta normalizar: el tipo efectivo histórico de la empresa de la lección saltó del 13,7 % al 47,0 % y hasta cambió de signo cuando el EBT fue negativo. Aplicar el 47 % de un año hundido a un año recuperado no sería prudencia: sería copiar un accidente. El 22 % es una hipótesis —escrita, discutible y comparable con la tasa que la empresa declara en sus notas— y la provisión de cada año es simplemente `−22 % × EBT` con el criterio de signos de la hoja.

Del EBT menos la provisión sale el beneficio neto, y de ahí la hoja baja a la acción con dos supuestos que hay que ver para creerlos:

- **Número de acciones plano.** La hoja mantiene constantes las acciones diluidas del último año real. No supone recompras ni emisiones: el BPA crece solo porque crece el neto.
- **Payout decreciente.** La hoja supone que la empresa reparte un porcentaje cada vez menor de su beneficio —del 46 % al 35 % en cinco años— y aun así el dividendo por acción sube, porque el beneficio crece más rápido de lo que baja el reparto.

El BPA ajustado se construye igual que el neto ajustado: parte del EBIT ajustado, aplica la misma tasa normalizada y divide entre las mismas acciones. Sirve para leer el dividendo con la versión ajustada del beneficio, y exige la misma cautela de la sección 5: si excluyes partidas que se repiten, el BPA ajustado y el dividendo que soporta salen embellecidos.

!!! example "Ejemplo"
    Una empresa ficticia llega a un EBT provisional de 1.000 millones porque todavía no tiene intereses proyectados. Con una tasa normalizada del 22 %, la provisión es 220 y el neto, 780. Si mañana se añaden unos intereses de 100 con la deuda del balance, el EBT baja a 900, la provisión a 198 y el neto a 702. Por eso este neto se presenta como provisional: le falta una fila entera de la cuenta.

### 7. Chequeos al cerrar la cuenta

Antes de pasar a los capítulos 4 y 5, la hoja pasa siete controles. Todos se hacen leyendo la hoja y con lápiz, sin estadística:

1. **Coste más margen, cien.** En cada año, el ratio del coste de los bienes vendidos más el margen bruto da el 100 %. Si no da, una de las dos filas está mal calculada.
2. **Cada gasto cuadra con su método declarado.** Si la línea se proyectó como porcentaje de las ventas, gasto entre ventas debe reproducir el porcentaje supuesto. Si se proyectó en cifra absoluta, la variación del gasto en dinero debe ser la supuesta. Método y fórmula tienen que contar la misma historia.
3. **El puente del margen operativo.** Margen bruto menos la suma de ratios de gasto —generales, investigación, depreciación y otros gastos— debe igualar el margen operativo del año. Es la escalera de la cuenta, leída en porcentajes.
4. **La diferencia ajustada es el bloque.** EBIT ajustado menos EBIT debe igualar, al céntimo, el importe del bloque de otros gastos excluido. Y EBITDA menos EBIT debe igualar la depreciación y amortización. Dos restas que vigilan dos filas enteras.
5. **El impuesto es el tipo escrito.** Provisión entre EBT debe dar el 22 % en todos los años proyectados. Si un año da otra cosa, alguien ha tocado la fórmula de ese año.
6. **Acciones y payout visibles.** El número de acciones proyectado debe decir en voz alta que no hay recompras supuestas, y el dividendo por acción debe salir del payout supuesto, no de una cifra tecleada.
7. **La recuperación se compara con lo ya vivido.** Los márgenes de 2030E se leen contra los del histórico: la hoja de la clase recupera márgenes sin superar los niveles de 2019 ni el máximo de ventas de 2022. Si tu hoja supera todo lo histórico, la tesis debe explicar ese camino entero, no solo el destino.

!!! example "Ejemplo"
    Una empresa ficticia presenta en 2030E un margen bruto del 75 %, gastos generales del 52 % de las ventas, investigación del 2,5 %, depreciación del 5,9 % y otros gastos del 3,1 %. El puente da 75 − 52 − 2,5 − 5,9 − 3,1 = 11,5 % de margen operativo. Si la fila de EBIT de esa misma columna dice 13 %, el error está en la hoja y estos siete controles lo encuentran antes de que lo encuentre nadie más.

## El ejemplo del curso

!!! example "El caso de la lección"
    La lección cierra la cuenta de resultados de Estée Lauder sobre la hoja del capítulo anterior, en millones de dólares y con las ventas proyectadas ya hechas: unos 14.149 millones en 2026E y unos 17.137 en 2030E, todavía por debajo del máximo de 17.737 de 2022. El coste de los bienes vendidos se proyecta como porcentaje de las ventas, con el ratio bajando 0,25 puntos por año, del 26,0 % al 24,8 %, de modo que el margen bruto sube del 74,2 % al 75,2 %. Los gastos generales y administrativos se proyectan en cifra absoluta: un recorte supuesto sobre 2025 los deja en unos 7.759 millones en 2026E y crecen despacio hasta unos 8.824 en 2030E, con lo que su ratio cae del 54,8 % al 51,5 % de las ventas. La investigación y el desarrollo quedan cerca del 2,5 % de las ventas y la depreciación y amortización cerca del 5,9 %, ambos como porcentaje de las ventas. El bloque de otros gastos suma unos 780 millones negativos en 2026E y unos 514 en 2030E: las opciones sobre acciones se proyectan con el peso de 2025 sobre las ventas, la reestructuración baja de 480 a 150 millones constantes y los deterioros y otros no recurrentes se suponen a cero. Con esa escalera, el EBIT pasa de −785 millones en 2025 a 796 en 2026E y 2.132 en 2030E, con un margen operativo del 5,6 % al 12,4 %; el EBIT ajustado, que excluye el bloque de otros gastos, va de 1.577 a 2.646 millones y su margen del 11,1 % al 15,4 %, y el EBITDA llega a unos 3.124 millones en 2030E. Sin intereses todavía, el impuesto se aplica al EBIT con una tasa normalizada del 22 %: el beneficio neto va de 621 a 1.663 millones, el BPA de 1,72 a 4,62 dólares con el número de acciones mantenido plano, y el payout supuesto baja del 46 % al 35 % mientras el dividendo por acción sube de 1,21 a 1,78 dólares. La enseñanza no es memorizar la cuenta de una empresa concreta: es ver que cada partida se proyecta con el método que su historia justifica, que el margen se mueve por puntos porcentuales escritos, y que la versión ajustada del beneficio se lee siempre junto a la declarada, nunca en su lugar.

## Errores típicos de principiante

- **Proyectar todos los gastos como porcentaje de las ventas** → se comete porque una sola regla rellena la hoja entera → evítalo preguntando partida a partida si el gasto sigue a las ventas o es una decisión en dinero; cada método exige su propia defensa.
- **Confundir puntos porcentuales con porcentaje relativo** → se comete porque ambas palabras suenan a «subir un poco» → evítalo restando porcentajes para los puntos y multiplicando para los relativos; anota al lado de cada ajuste cuál de los dos es.
- **Mover un ratio sin escribir el ajuste** → se comete porque teclear el nuevo porcentaje parece suficiente → evítalo dejando el paso anotado (por ejemplo, −0,25 puntos por año) para que la fila se lea como la hipótesis que es.
- **Tomar el EBIT ajustado como el único verdadero** → se comete porque la línea más alta «se ve mejor» → evítalo leyendo siempre el EBIT declarado junto al ajustado y vigilando la diferencia: si el bloque excluido se repite cada año, no es ruido.
- **Proyectar deterioros y otros no recurrentes a cero sin decirlo** → se comete porque el cero embellece la cuenta → evítalo escribiendo la hipótesis completa: «no se repiten», con la evidencia que la sostiene y el dato que la refutaría.
- **Aplicar el tipo impositivo histórico de un año raro** → se comete porque el dato «está en la fuente» → evítalo con una tasa normalizada estable y discutida; un tipo del 47 % en un año hundido no describe un año recuperado.
- **Olvidar que el neto de esta hoja no tiene intereses** → se comete porque la cuenta «ya llega hasta el neto» → evítalo rotulando el EBT provisional como EBIT pendiente de intereses hasta que el balance los traiga en los capítulos 4 y 5.
- **Contar dos veces un gasto combinado en la fuente** → se comete porque la cuenta «debe» tener marketing separado → evítalo respetando la clasificación declarada: fila vacía y anotada antes que cifra inventada.

## Tarea práctica

La tarea que propone la propia lección en la página del capítulo es replicar desde cero el Excel enseñado en la clase, solo hasta el punto alcanzado hoy: toda la cuenta de resultados excepto el cargo de intereses. Esta es su versión ordenada, para hacerla mientras vuelves a ver la clase:

1. **Abre la hoja del capítulo 2** con los ingresos por segmento ya proyectados y cuadrados. No toques el histórico crudo.
2. **Crea el bloque de ratios** bajo la cuenta: cada partida entre las ventas del año, con el signo que les da el criterio de signos de la hoja.
3. **Escribe los supuestos de cada ratio** en las columnas E: cuánto se mueve y en qué unidad, puntos porcentuales o porcentaje relativo.
4. **Proyecta el coste de los bienes vendidos** multiplicando las ventas de cada año por su ratio supuesto, y comprueba que coste más margen suman el cien.
5. **Decide el método de cada gasto y anótalo al lado:** generales en cifra absoluta con sus ritmos escritos; investigación y depreciación como porcentaje de las ventas; marketing vacío si la fuente no lo separa.
6. **Proyecta el bloque de otros gastos por partida:** opciones sobre acciones con su peso, reestructuración en cifra absoluta y deterioros a cero solo con la hipótesis escrita al lado.
7. **Calcula EBIT, EBITDA y EBIT ajustado con fórmulas**, y verifica que la diferencia entre EBIT y ajustado es el bloque excluido.
8. **Cierra sin intereses:** tasa normalizada estable sobre el EBT provisional, neto, acciones sin suponer recompras, BPA, payout decreciente o plano según tu tesis y dividendo por acción resultante.
9. **Pasa los siete chequeos de la sección 7** y anota cualquier año que falle y por qué.

El entregable no es una cuenta bonita. Es una cuenta en la que cada gasto puede leerse en voz alta: con qué método se proyectó, con qué supuesto, y qué dato futuro obligaría a rehacerlo.

## Autoevaluación

1. Una empresa vende 10.000 millones y su coste de lo vendido pesa el 26 %. Supones que el ratio baja 0,25 puntos al año siguiente y que las ventas suben a 10.400. ¿Cuánto es el coste y cuánto el beneficio bruto?

??? respuesta "Respuesta"
    El ratio nuevo es el 25,75 %. El coste es 10.400 × 0,2575 = 2.678 millones y el beneficio bruto, 10.400 − 2.678 = 7.722 millones, con un margen del 74,25 %.

2. Los gastos generales se proyectan en cifra absoluta y crecen un 3 % mientras las ventas caen un 10 %. ¿Qué pasa con su ratio sobre las ventas y por qué no es un error de la hoja?

??? respuesta "Respuesta"
    El ratio sube sin que el gasto haga nada raro, porque el numerador crece en dinero y el denominador cae. No es un error: es la lectura correcta de un gasto que no sigue a las ventas, y justo por eso se proyectó en cifra absoluta.

3. El EBIT de un año es 796 millones y el bloque de otros gastos, −780. ¿Cuál es el EBIT ajustado y qué cautela exige esa cifra en la hoja de la lección?

??? respuesta "Respuesta"
    El EBIT ajustado es 796 − (−780) = 1.576 millones. La cautela es que el bloque excluido incluye opciones sobre acciones que se proyectan todos los años: el ajustado es una lectura útil del motor recurrente, pero no sustituye al EBIT declarado.

4. ¿Por qué el beneficio antes de impuestos proyectado es todavía el EBIT, y qué le falta al neto resultante?

??? respuesta "Respuesta"
    Porque esta hoja no proyecta el cargo de intereses, que llegará con la deuda del balance en los capítulos 4 y 5. Al neto provisional le falta ese gasto financiero —y su efecto en el impuesto—, así que se presenta como cierre provisional, no como neto cerrado.

5. El tipo efectivo histórico saltó hasta el 47 % en un año de beneficios hundidos. La hoja proyecta con el 22 %. ¿Qué hipótesis estás escribiendo al hacer eso?

??? respuesta "Respuesta"
    Estás escribiendo que el impuesto futuro seguirá un tipo estable y normalizado, parecido al tipo habitual de la empresa, en lugar del accidente de un año concreto. Es una hipótesis discutible y comparable con las notas de la empresa, no un dato copiado.

## Glosario de este capítulo

| Término | Definición simple | Ejemplo |
|---|---|---|
| Punto porcentual | Diferencia aritmética entre dos porcentajes: pasar del 26 % al 25,75 % son −0,25 puntos. | El ratio del coste baja 0,25 puntos por año en la hoja. |
| Proyección por porcentaje de ventas | Método que proyecta una partida aplicando un porcentaje supuesto de las ventas de cada año. | Investigación y desarrollo cerca del 2,5 % de las ventas. |
| Proyección en cifra absoluta | Método que proyecta una partida en dinero año a año, con su crecimiento o recorte propios. | Gastos generales: recorte supuesto un año y ritmos propios después. |
| EBIT ajustado | EBIT sin el bloque de otros gastos separados como no habituales. | 1.577 millones en 2026E frente a un EBIT de 796. |
| Tasa impositiva normalizada | Tipo estable aplicado al beneficio antes de impuestos en lugar del tipo raro de un año concreto. | Un 22 % constante en los cinco años proyectados. |
| Desglose de ingresos por segmento | Separación de las ventas por líneas de negocio para proyectar cada línea con sus propias hipótesis. | Cuidado de la piel, maquillaje, fragancias, cabello y otros ingresos. |
| Crecimiento por volumen | Parte del cambio de ventas atribuida a vender más o menos unidades. | Volumen recuperándose desde el segundo año proyectado. |
| Crecimiento por precio | Parte del cambio de ventas atribuida a cobrar más o menos por unidad, incluida la mezcla si se declara. | Precio plano en 2026E y subidas después. |
| Ratio de gasto sobre ventas | Gasto de una partida dividido entre las ventas; mide su peso habitual y sirve de base para proyectarlo. | Gastos generales cerca del 55 % de las ventas en 2025. |
| Gasto no recurrente | Gasto que no se espera repetir cada año y que se separa del gasto habitual antes de proyectar. | Reestructuraciones y deterioros en su propio bloque. |
| Coste de los bienes vendidos | Coste directo de producir o comprar lo vendido en el periodo. | El 26,0 % de las ventas en 2025 en el caso de la lección. |
| Cuenta de resultados | Estado que muestra ventas, gastos y beneficio de un periodo, de arriba abajo. | De las ventas de cada línea al beneficio neto. |
| Beneficio bruto | Ventas menos el coste directo de lo vendido. | Unos 10.502 millones en 2026E en el caso de la lección. |
| Margen bruto | Beneficio bruto dividido entre las ventas, en porcentaje. | Del 74,2 % en 2026E al 75,2 % en 2030E. |
| EBIT | Beneficio antes de intereses e impuestos, tras contar el desgaste de los activos. | 796 millones en 2026E tras los gastos operativos. |
| EBITDA | EBIT más depreciación y amortización; antes de intereses e impuestos. | Unos 3.124 millones en 2030E en el caso de la lección. |
| Margen operativo | Beneficio operativo dividido entre las ventas, en porcentaje. | Del 5,6 % en 2026E al 12,4 % en 2030E. |
| Beneficio neto | Lo que queda tras intereses, impuestos y resultados extraordinarios. | Provisional en esta hoja, porque aún no tiene intereses. |
| Margen neto | Beneficio neto dividido entre las ventas, en porcentaje. | Del 4,4 % en 2026E al 9,7 % en 2030E. |
| Payout | Dividendos pagados divididos entre el beneficio neto. | Del 46 % al 35 % supuesto, con el dividendo por acción subiendo. |
| BPA ajustado | BPA oficial tras excluir partidas que la empresa considera no recurrentes; exige ver su conciliación. | De 3,41 a 5,73 dólares por acción en la proyección. |

## Conexiones con otros capítulos

- Viene de: [T3 cap. 2 — Modelización I](02-modelizacion-i.md) — reutilizas el desglose de ingresos por segmento con su volumen y su precio, los ratios de gasto sobre ventas ya calculados, el bloque de gasto no recurrente separado y el coste de los bienes vendidos listo para proyectar.
- Viene de: [T3 cap. 1 — Estructura de una tesis](01-estructura-de-una-tesis.md) — cada método y cada ratio supuesto de hoy son una hipótesis clave de la tesis convertida en fila.
- Viene de: [T1 cap. 3 — El lenguaje del beneficio](../temporada-1/03-el-lenguaje-del-beneficio.md) — reutilizas la escalera completa de la cuenta de resultados, del margen bruto al beneficio neto.
- Esto se usará en: [T3 cap. 4 — Modelización III](04-modelizacion-iii.md) — el balance aporta la deuda cuyos intereses completarán esta cuenta y conecta la inversión con estos gastos.
- Esto se usará en: [T3 cap. 5 — Modelización IV](05-modelizacion-iv.md) — el modelo de los tres estados se cierra uniendo esta cuenta con el balance y el flujo de efectivo.
- Esto se usará en: [T3 cap. 6 — Valoración por DFC](06-valoracion-por-dfc.md) — el descuento de flujos necesita este EBIT, este impuesto normalizado y estos márgenes ya cerrados y chequeados.

## Fuentes

- Página del capítulo: https://www.capitalfaktoryresearch.com/el-origen-del-inversor/t3-captulo-3-modelizacin-de-empresas-ii (comprobada el 2026-12-11, devuelve 200).
- Vídeo: https://www.youtube.com/watch?v=XquYT4LwAhY («T.3. CLASE 3 - "MODELIZACIÓN DE EMPRESAS II"», canal Capital Faktory Research - CFR; comprobado el 2026-12-11).
- Material descargable del curso:
  - Excel de la clase: https://docs.google.com/spreadsheets/d/1nSKla0CWpkfVr7JstzFyKlQh_M90hnLJtoyCSCBlP9c/export?format=xlsx (comprobado el 2026-12-11, devuelve 200 tras la redirección habitual de Google; es la hoja cuyas cifras resume el ejemplo de este capítulo).
  - Diapositivas: ninguna. La página del capítulo indica que esta clase no tiene diapositivas asignadas.
  - Ejercicios propuestos: replicar desde cero el Excel de la clase hasta el punto alcanzado hoy, es decir, toda la cuenta de resultados excepto el cargo de intereses, según la propia página del capítulo.
