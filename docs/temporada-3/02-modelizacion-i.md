# T3 · Capítulo 2: Modelización de Empresas I

> Temporada 3 — La tesis de inversión · Fuente: [página del capítulo](https://www.capitalfaktoryresearch.com/el-origen-del-inversor/t3-captulo-2-modelizacin-de-empresas-i) · [Vídeo](https://www.youtube.com/watch?v=3llFu2QQtJE)

<div class="video-embed">
<iframe src="https://www.youtube.com/embed/3llFu2QQtJE" title="Vídeo de la lección en YouTube" loading="lazy" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
</div>

## Qué vas a aprender

- A construir desde cero, en Excel, las primeras proyecciones de la cuenta de resultados.
- A pasar de las hipótesis clave de la tesis a supuestos escritos por línea, sin celdas mudas.
- A proyectar los ingresos por segmento, separando crecimiento por volumen y crecimiento por precio.
- A preparar los gastos con su peso histórico sobre las ventas y separando lo que no se repite cada año.
- A comprobar con sentido común que el total cuadra y que ningún ritmo proyectado exige un negocio nunca visto.

## Antes de empezar

- Prerrequisito: [hipótesis clave de la tesis](01-estructura-de-una-tesis.md) — Supuesto futuro comprobable del que depende buena parte de la tesis y que luego se modeliza.
- Prerrequisito: [tesis de inversión](01-estructura-de-una-tesis.md) — Historia ordenada y comprobable que explica por qué una empresa merece capital, qué debe cumplirse y qué la invalidaría.
- Prerrequisito: [cuenta de resultados](../temporada-1/03-el-lenguaje-del-beneficio.md) — Estado que muestra ventas, gastos y beneficio de un periodo, de arriba abajo.
- Prerrequisito: [ventas](../temporada-1/02-empezar-a-ver.md) — Dinero que una empresa obtiene por vender sus productos o servicios en un periodo.
- Prerrequisito: [beneficio bruto](../temporada-1/03-el-lenguaje-del-beneficio.md) — Ventas menos el coste directo de lo vendido.
- Prerrequisito: [margen bruto](../temporada-1/03-el-lenguaje-del-beneficio.md) — Beneficio bruto dividido entre las ventas, en porcentaje.
- Prerrequisito: [EBIT](../temporada-1/03-el-lenguaje-del-beneficio.md) — Beneficio antes de intereses e impuestos, tras contar el desgaste de los activos.
- Prerrequisito: [EBITDA](../temporada-1/03-el-lenguaje-del-beneficio.md) — EBIT más depreciación y amortización; antes de intereses e impuestos.
- Prerrequisito: [consenso de analistas](../temporada-1/04-midiendo-las-estimaciones.md) — Conjunto de previsiones de varios analistas para ventas, beneficio y BPA de los próximos años.
- Prerrequisito: [modelo de negocio](../temporada-1/02-empezar-a-ver.md) — Forma en que una empresa consigue que alguien le pague: qué ofrece, a quién, cómo cobra y por qué le eligen a ella.
- Prerrequisito: [cuota de mercado](01-estructura-de-una-tesis.md) — Parte de las ventas de un sector que corresponde a una empresa.
- Prerrequisito: [CAGR](../temporada-1/03-el-lenguaje-del-beneficio.md) — Crecimiento anual medio compuesto de las ventas en un periodo.

Estos conceptos se explican aquí por primera vez:

- modelización de empresas
- proyección
- desglose de ingresos por segmento
- crecimiento por volumen
- crecimiento por precio
- ratio de gasto sobre ventas
- gasto no recurrente
- coste de los bienes vendidos

En el capítulo 1 dejaste por escrito qué tiene que cumplirse en el futuro para que la tesis se sostenga. En este capítulo esas frases empiezan a ser números. Todavía no es una valoración: nadie descuenta flujos ni pone un precio objetivo. Es el primer tramo de la hoja de cálculo, el que va de las ventas a los gastos de la cuenta de resultados, construido desde cero y con cada supuesto a la vista.

## Conceptos desde cero

### 1. Qué es modelizar y qué se construye hoy

La **modelización de empresas** es la traducción de las hipótesis de la tesis a cifras futuras de ingresos, gastos y beneficios en una hoja de cálculo.

Una **proyección** es una cifra futura estimada con hipótesis propias y explícitas. No es un dato histórico, porque el futuro no ha ocurrido. Tampoco es el consenso de analistas, porque ese es el resumen de previsiones ajenas que viste en la temporada 1. Puedes compararte con él, y debes hacerlo, pero la cifra de tu hoja tiene que responder a tu tesis, no a la media de terceros.

El modelo completo tendrá tres estados proyectados —cuenta de resultados, balance y flujos de efectivo—, y llegará a ese punto en los capítulos 3 a 5. Este capítulo construye solo el arranque:

1. Se crea la estructura de la cuenta de resultados con el histórico ya en su sitio.
2. Se proyectan los ingresos línea a línea, no de golpe.
3. Se dejan los gastos preparados: históricos ordenados, peso sobre las ventas calculado y partidas no recurrentes separadas.

!!! example "Ejemplo"
    Una empresa ficticia de velas declara en su tesis que los pedidos de tiendas se recuperarán porque el problema era un exceso temporal de stock en el canal. Modelizar no es escribir «las ventas subirán». Es convertir esa frase en volumen por línea para cada año, decir en qué ejercicio debería verse la recuperación y dejar anotado qué dato la refutaría.

La palabra clave del capítulo es *explícita*. Toda cifra futura del modelo debe poder leerse en voz alta como una frase: qué se supone, para qué línea, durante qué años y apoyado en qué evidencia. Si una celda no puede leerse así, todavía no es una hipótesis: es un número tecleado.

### 2. Preparar la hoja desde cero, paso a paso

La lección no reparte una plantilla cerrada para rellenar. La tarea es construir la hoja desde cero, y el procedimiento ordenado es este:

1. **Abre una hoja nueva para el modelo.** Deja una segunda hoja con los datos históricos tal cual salen de la fuente —el informe anual o la plataforma que uses—, sin retocarlos. Los datos crudos nunca se mezclan con las fórmulas del modelo.
2. **Pon los años en columnas.** Primero los ejercicios reales con histórico completo. Después, a continuación, los años proyectados marcados con la letra E, como 2026E o 2027E. Esa marca separa visualmente lo que pasó de lo que supones.
3. **Escribe la unidad en el título.** Por ejemplo, «cuenta de resultados, en millones de dólares». Un número sin unidad-columna es una discusión asegurada dentro de seis meses.
4. **Replica el orden de la temporada 1.** Ventas arriba; debajo, el coste directo; después el beneficio bruto; luego los gastos operativos; al final, EBIT y EBITDA. Nada de reordenar las líneas «por comodidad»: el orden es la escalera que ya sabes bajar.
5. **Fija un criterio de signo y no lo rompas.** Las ventas y los beneficios en positivo; los gastos y costes, en negativo. Así, el beneficio bruto es una suma, no una resta que mañana alguien invierte.
6. **Escribe los totales solo con fórmulas.** La suma de segmentos debe ser una fórmula que suma las líneas, nunca un número pegado. Si tecleas el total a mano, la próxima corrección creará dos verdades distintas en la misma hoja.
7. **Añade, bajo cada magnitud histórica, su fila de lectura.** Variación interanual de ventas: ventas de este año entre las del anterior, menos uno. Margen: beneficio entre ventas. Son las mismas lecturas del capítulo 3 de la temporada 1, ahora dentro de tu propia hoja.

!!! example "Ejemplo"
    Una empresa ficticia vende 100 millones un año y 108 al siguiente. La variación se calcula con la fórmula «108 entre 100, menos uno», y el resultado es el 8 %. Si mañana corriges el 108, la variación se recalcula sola. Si hubieras tecleado «8 %» a mano, la fila seguiría diciendo 8 % aunque la cifra corregida dijera otra cosa.

El primer trabajo de control llega antes de proyectar nada: **cuadrar el histórico**. La suma de las líneas de ingresos debe igualar el total de ventas de la fuente, año a año. Si aparece una diferencia pequeña, se investiga —redondeo, reclasificación, una línea «otros» que falta— y se anota. Lo que no se hace es forzar el total para que la hoja «cuadre» en silencio. Una diferencia sin explicar en el histórico se convierte después en una diferencia sin explicar en la proyección.

### 3. Ingresos por segmento: volumen por precio

Proyectar el total de ventas con un solo porcentaje esconde todo lo interesante. La **desglose de ingresos por segmento** —en la hoja, la separación de las ventas por líneas de negocio— es proyectar cada línea con sus propias hipótesis. En este curso las líneas son las que declara la propia empresa en su informe: cuidado de la piel, maquillaje, fragancias, cuidado del cabello y otros ingresos, en el caso de la lección.

Para cada línea la hoja guarda tres filas:

- **Total de ingresos** de la línea, con su histórico y su variación interanual calculada.
- **Crecimiento por volumen**: la parte del cambio atribuida a vender más o menos unidades.
- **Crecimiento por precio**: la parte atribuida a cobrar más o menos por unidad, incluida la mezcla de productos solo si se declara como tal.

Con esas dos filas de hipótesis, la proyección de cada línea se multiplica, no se suma:

> Ventas del año t = ventas del año t−1 × (1 + volumen) × (1 + precio)

Y el crecimiento total del año es `(1 + volumen) × (1 + precio) − 1`. Sumar volumen y precio «a ojo» comete un error pequeño cada año; en cinco años de proyección ese error ya se nota.

!!! example "Ejemplo"
    Una empresa ficticia vende 100 millones. Supones volumen un 10 % mayor y precio un 5 % menor. El cálculo correcto es 100 × 1,10 × 0,95 = 104,5 millones, un crecimiento del 4,5 %. Sumar los porcentajes daría un 5 % y 105 millones: medio millón inventado por una multiplicación no hecha.

Separar volumen y precio sirve para una cosa muy concreta: **obligarte a defender dos historias distintas**. El volumen se apoya en demanda, pedidos, canal y cuota de mercado. El precio se apoya en poder de precios, mezcla hacia productos más caros o subidas trasladadas al cliente. Una línea puede vender más unidades cobrando lo mismo, o vender las mismas cobrando más, y son futuros muy distintos aunque el total crezca igual.

El total de la empresa no se proyecta: se obtiene. Debajo del desglose, una fila de total de ingresos suma todas las líneas con una fórmula, y debajo de ella el crecimiento total se calcula igual que en el histórico. Si el total crece más que ninguna de sus líneas, hay un error de fórmula. Si crece menos que todas, también.

!!! example "Ejemplo"
    Una empresa ficticia tiene dos líneas: una de 90 millones que cae un 2 % y otra de 10 millones que crece un 20 %. La segunda suma 2 millones y la primera resta 1,8: el total crece solo un 0,2 %. Crecer mucho en una línea pequeña mueve poco el total; por eso el peso de cada línea en las ventas manda tanto como su ritmo.

### 4. De la hipótesis clave a la celda

Aquí vuelve el capítulo 1. La **hipótesis clave de la tesis** era el supuesto futuro comprobable del que depende la tesis. En la hoja, cada fila de volumen, de precio o de gasto es una de esas hipótesis convertida en porcentaje. La traducción se hace bien si cada supuesto guarda tres datos:

| Dato | Qué se anota |
|---|---|
| Evidencia | Qué parte de tu tesis lo sostiene: cronología, sector, equipo o voces. |
| Forma | El número concreto para cada año proyectado, sin «ya se verá». |
| Invalidación | Qué dato futuro obligaría a cambiarlo y rehacer la línea. |

!!! example "Ejemplo"
    Una empresa ficticia de repuestos no escribe «precios subiendo». Escribe: precio un 2 % anual desde el segundo año, porque el recambio obligatorio permite trasladar la inflación sin perder clientes; si la cuota baja dos puntos en un ejercicio, la fila de precio se revisa antes que ninguna otra.

El contraste con el consenso de analistas es el control externo de este paso. La temporada 1 te enseñó a leer el consenso como una brújula, no como una orden. Si tu proyección de ventas crece el doble que el consenso, la diferencia debe poder contarse con tu ángulo diferencial. Si no puedes contarla, lo probable es que el error esté en tu hoja, no en el trabajo de los demás. Y al revés: si tu cifra copia el consenso sin tocar una sola hipótesis, tu modelo no aporta nada.

### 5. Gastos: preparar el suelo antes de proyectar

Debajo de las ventas, la hoja replica la escalera conocida: el **coste de los bienes vendidos**, que es el coste directo de producir o comprar lo vendido en el periodo; el beneficio bruto; y los gastos operativos —generales y administrativos, investigación y desarrollo, marketing y ventas, depreciación y amortización—, hasta llegar al EBIT y al EBITDA.

En este primer capítulo los gastos se preparan, no se cierran. El trabajo es doble:

1. **Ordenar el histórico con el mismo criterio de signo** y comprobar que cada línea cuadra con la fuente.
2. **Calcular el peso de cada gasto sobre las ventas.** El **ratio de gasto sobre ventas** es el gasto de una partida dividido entre las ventas del mismo año; mide su peso habitual y sirve de base para proyectarlo en los capítulos siguientes.

Ese bloque de ratios es el mapa de la estructura de costes. Permite ver, por ejemplo, si el coste de los bienes vendidos se mueve en una banda estrecha —y entonces el margen bruto sería defendible— o si salta de un año a otro, y si los gastos generales comen una parte de las ventas que crece incluso cuando estas caen. Un ratio que empeora al caer las ventas está contando costes fijos: se quedan aunque venda menos.

!!! example "Ejemplo"
    Una empresa ficticia gasta cada año en administración cerca del 50 % de sus ventas. Si el año siguiente las ventas caen un 10 % y ese gasto se mantiene, el ratio sube solo, sin que nadie haya decidido gastar más. El ratio no es una foto del gasto: es gasto y ventas moviéndose a la vez, y por eso hay que leerlo siempre con las dos cifras al lado.

La segunda separación obligada es la de las partidas que no se repiten. Un **gasto no recurrente** es un gasto que no se espera repetir cada año y que se separa del gasto habitual antes de proyectar: reestructuraciones, deterioros de activos y partidas parecidas. En la hoja, esas partidas se agrupan en su propio bloque, debajo de los gastos habituales, y existe incluso un EBIT ajustado que las excluye para mostrar el negocio sin ese ruido.

Separar no es perdonar. Proyectar un «otros gastos» futuro a cero es una hipótesis muy fuerte —«nunca volverá a pasar nada»— y debe defenderse igual que cualquier otra fila. Si la empresa registra reestructuraciones tres años seguidos, llamarlas no recurrentes es una etiqueta, no un análisis.

!!! example "Ejemplo"
    Una empresa ficticia presenta tres ejercicios seguidos con costes de reestructuración. Meterlos en el bloque de no recurrentes y proyectar cero desde el primer año convierte una costumbre en una promesa. La lectura honesta es otra: la reestructuración es parte de su forma de operar hasta que demuestre lo contrario.

El último aviso de esta sección es de clasificación. Si la fuente ya presenta una línea combinada —por ejemplo, gastos generales y de venta juntos—, no se crea además una fila separada de marketing «por si acaso» y se le asigna una cifra: eso cuenta el mismo gasto dos veces. Cada euro de gasto entra una sola vez en la cuenta, en la línea que la empresa declara, y cualquier reclasificación se anota al lado.

### 6. Chequeos de sentido común

Antes de seguir a los capítulos siguientes, la hoja pasa cinco controles. Ninguno necesita estadística; todos necesitan leer la hoja como si fuera la de otra persona:

1. **El total es la suma de las líneas.** Se comprueba con una fórmula de control o sumando a mano dos años cualquiera. Total y suma deben coincidir al céntimo, también en los años proyectados.
2. **Ningún ritmo es de otro planeta.** Cada crecimiento anual se compara con el CAGR histórico de esa línea y con el crecimiento de su sector. Crecer mucho más que el sector exige quitar cuota a alguien, y eso debe estar en la tesis.
3. **El volumen y el precio cuentan la misma historia.** Precio subiendo y volumen desplomándose varios años, o volumen creciendo con precios cayendo sin explicar mezcla, son historias que hay que saber contar. Si no se pueden contar, se revisan las filas.
4. **El peso de cada línea manda.** Una línea que es la mitad de las ventas decide el total; una línea del 1 % puede crecer al ritmo que quieras sin mover la empresa. El esfuerzo de justificar se reparte según ese peso.
5. **Lo proyectado se compara con lo ya vivido.** Si la proyección lleva las ventas a una cifra que la empresa ya alcanzó y perdió, el modelo está diciendo que todo ese camino se desanda y se vuelve a subir. Puede ser cierto, pero esa es la frase que hay que poder defender.

!!! example "Ejemplo"
    Una empresa ficticia cayó desde un máximo de ventas de 100 millones hasta 80 y tu modelo la lleva a 102 en el quinto año. El chequeo no es «el modelo suma bien», que también importa. El chequeo es otro: estás suponiendo recuperar todo lo perdido y superar el máximo. Si tu tesis no explica el camino de vuelta, la hoja está contando una historia que nadie ha escrito.

## El ejemplo del curso

!!! example "El caso de la lección"
    La lección construye el modelo de Estée Lauder desde cero, con el histórico de 2019 a 2025 en una hoja de datos y la cuenta de resultados montada en otra, en millones de dólares. Las ventas llegaron a un máximo de 17.737 millones en 2022 y bajaron tres años seguidos hasta 14.326 millones en 2025, un 19 % por debajo de aquel máximo. El desglose proyecta cinco líneas: cuidado de la piel, la mitad de las ventas de 2025 con 6.962 millones; maquillaje, con 4.205; fragancias, con 2.491; cuidado del cabello, con 565; y otros ingresos, con 100. Para cada línea se escriben dos filas de hipótesis, aumento de volumen y aumento de precio. El primer año proyectado, 2026E, sigue cayendo en conjunto hasta unos 14.149 millones: el cuidado de la piel supone volumen un 3 % menor sin subida de precio, y el maquillaje, un 1 % menos de volumen. Después, la hoja supone una recuperación con volumen y precio creciendo cada año, hasta llegar a unos 17.137 millones en 2030E, todavía por debajo del máximo de 2022. En los gastos, la clase deja montada la estructura histórica y calcula el peso de cada partida sobre las ventas entre 2019 y 2025 —el coste de los bienes vendidos entre el 23 % y el 29 % de las ventas, los gastos generales y administrativos cerca del 48 % al 56 %, la investigación y desarrollo en torno al 1,4 % al 2,3 % y la depreciación y amortización entre el 3,7 % y el 5,8 %—, separando además un bloque de otros gastos con reestructuraciones, deterioros y opciones sobre acciones que no se tratan como gasto habitual. La enseñanza no es memorizar esas cifras: es ver que ninguna proyección de ingresos nace de un porcentaje global, sino de dos filas defendibles por línea, y que los gastos quedan preparados con sus ratios para proyectarlos con criterio en los capítulos siguientes.

## Errores típicos de principiante

- **Proyectar el total de ventas con un solo porcentaje** → se comete porque es la forma más rápida de rellenar la hoja → evítalo desglosando por línea y separando volumen y precio; el total debe salir de una suma, no de un tecleo.
- **Sumar volumen y precio en vez de multiplicarlos** → se comete porque los porcentajes pequeños «parecen» sumables → evítalo aplicando la fórmula año a año; en varios años el error compuesto deja de ser pequeño.
- **Teclear totales y porcentajes a mano** → se comete porque copiar el número parece más rápido que escribir la fórmula → evítalo dejando que toda cifra derivada sea una fórmula; si una celda se puede recalcular, no se teclea.
- **Mezclar datos y modelo en la misma hoja** → se comete porque así «se ahorra» una pestaña → evítalo guardando el histórico crudo separado y limpio; la hoja del modelo nunca se convierte en la única copia de la fuente.
- **Proyectar ritmos que la empresa nunca ha tenido** → se comete porque un crecimiento alto «se desea» en voz alta → evítalo comparando cada línea con su CAGR histórico y con el crecimiento del sector; lo nunca visto exige una causa escrita.
- **Tratar todo gasto como si se moviera con las ventas** → se comete porque aplicar un porcentaje fijo a cada línea es lo más cómodo → evítalo preguntando, partida a partida, si el gasto acompaña a las ventas, es fijo, depende de una inversión o es discrecional.
- **Proyectar los no recurrentes a cero sin decirlo** → se comete porque excluir el ruido «embellece» la cuenta → evítalo dejando la hipótesis escrita: si hay reestructuraciones repetidas, el cero inicial es una afirmación que hay que defender.
- **Contar dos veces un gasto ya combinado en la fuente** → se comete porque la cuenta «debe» tener una línea de marketing separada → evítalo respetando la clasificación declarada por la empresa y anotando cualquier reclasificación al lado.

## Tarea práctica

La tarea que propone la propia lección en la página del capítulo es replicar desde cero el Excel de valoración enseñado en la clase, solo hasta el punto alcanzado hoy, haciéndolo mientras se vuelve a ver la clase. Ese es el ejercicio del curso, y esta es su versión ordenada para que puedas comprobar que lo has hecho bien:

1. **Crea la hoja de datos.** Pega el histórico de la cuenta de resultados de tu empresa tal cual sale de la fuente, en una hoja separada y sin tocar una cifra.
2. **Monta la estructura.** En la hoja del modelo, pon los años en columnas —históricos y proyectados con la letra E—, la unidad en el título y las líneas en el orden de la temporada 1, con los gastos en negativo.
3. **Cuadra el histórico.** Comprueba, año a año, que la suma de las líneas de ingresos iguala el total de la fuente. Anota cualquier diferencia y su causa.
4. **Desglosa los ingresos.** Para cada línea de negocio de tu empresa, crea las filas de total, variación, volumen y precio. Proyecta con la multiplicación año a año y suma el total con una fórmula.
5. **Escribe la hipótesis de cada fila.** Al lado de volumen y precio, anota la evidencia de tu tesis que la sostiene y el dato que la invalidaría. Sin esa nota, la fila no está terminada.
6. **Prepara los gastos.** Ordena el histórico de gastos, calcula el ratio de cada partida sobre las ventas y separa en su propio bloque las partidas no recurrentes. Deja anotado, para los capítulos siguientes, qué tratamiento merece cada línea.

El entregable no es una hoja bonita. Es una hoja que otra persona pueda leer y responder, fila a fila: qué supones, por qué, y cuándo sabrás que te equivocaste.

## Autoevaluación

1. Una línea tiene volumen creciendo un 10 % y precio cayendo un 5 %. Si vende 100 millones hoy, ¿cuánto vende el año que viene y cuál es el error de sumar los porcentajes?

??? respuesta "Respuesta"
    Vende 104,5 millones: 100 × 1,10 × 0,95. Crece un 4,5 %, no un 5 %. Sumar da 105 millones, medio millón de más que se acumula si el error se repite cada año.

2. Tu hoja suma las líneas de ingresos a mano en los años proyectados y teclea el total. ¿Qué riesgo creas?

??? respuesta "Respuesta"
    Creas dos verdades en la misma hoja. Si corriges una línea, el total tecleado no se entera y la cuenta deja de cuadrar sin avisar. Todo total derivado debe ser una fórmula.

3. Estée Lauder proyecta en la hoja unos 17.137 millones en 2030E, por debajo de los 17.737 de 2022. ¿Qué chequeo de sentido común sale de ahí?

??? respuesta "Respuesta"
    Que el modelo no supone superar el máximo histórico: supone perderlo tres años, desandar la caída y quedarse todavía por debajo del pico. Esa es la historia que la tesis debe poder defender, año a año y línea a línea.

4. Una empresa registra costes de reestructuración tres años seguidos. Tu primer borrador los mete en «otros gastos» y los proyecta a cero. ¿Qué está mal?

??? respuesta "Respuesta"
    Que has convertido una costumbre en una promesa sin escribirla. Proyectar cero es una hipótesis fuerte que hay que defender; con tres años seguidos, lo honesto es tratar la reestructuración como parte de operar hasta que la evidencia diga lo contrario.

5. ¿En qué se diferencia tu proyección de ventas del consenso de analistas?

??? respuesta "Respuesta"
    En el dueño de las hipótesis. El consenso resume previsiones ajenas; tu cifra sale de tus filas de volumen y precio, cada una ligada a una hipótesis clave de tu tesis. Si copias el consenso sin tocar nada, tu modelo no aporta tu ángulo diferencial.

## Glosario de este capítulo

| Término | Definición simple | Ejemplo |
|---|---|---|
| Modelización de empresas | Traducción de las hipótesis de la tesis a cifras futuras de ingresos, gastos y beneficios en una hoja de cálculo. | Volumen y precio del cuidado de la piel convertidos en ventas año a año. |
| Proyección | Cifra futura estimada con hipótesis propias y explícitas, distinta del dato histórico y del consenso ajeno. | Unos 14.149 millones de ventas para 2026E. |
| Desglose de ingresos por segmento | Separación de las ventas por líneas de negocio para proyectar cada línea con sus propias hipótesis. | Cuidado de la piel, maquillaje, fragancias, cabello y otros ingresos. |
| Crecimiento por volumen | Parte del cambio de ventas atribuida a vender más o menos unidades. | Volumen un 3 % menor en el cuidado de la piel para 2026E. |
| Crecimiento por precio | Parte del cambio de ventas atribuida a cobrar más o menos por unidad, incluida la mezcla si se declara. | Precio plano en 2026E y subidas del 2 % al 2,5 % después. |
| Ratio de gasto sobre ventas | Gasto de una partida dividido entre las ventas; mide su peso habitual y sirve de base para proyectarlo. | Gastos generales cerca del 52 % de las ventas en un año típico. |
| Gasto no recurrente | Gasto que no se espera repetir cada año y que se separa del gasto habitual antes de proyectar. | Reestructuraciones y deterioros agrupados fuera del gasto habitual. |
| Coste de los bienes vendidos | Coste directo de producir o comprar lo vendido en el periodo. | Entre el 23 % y el 29 % de las ventas en el histórico de la lección. |
| Hipótesis clave de la tesis | Supuesto futuro comprobable del que depende buena parte de la tesis y que luego se modeliza. | Volumen recuperándose desde el segundo año si el problema era temporal. |
| Cuenta de resultados | Estado que muestra ventas, gastos y beneficio de un periodo, de arriba abajo. | De las ventas de cada línea al EBIT, escalón a escalón. |
| Ventas | Dinero que una empresa obtiene por vender sus productos o servicios en un periodo. | 14.326 millones de dólares en 2025 en el caso de la lección. |
| Beneficio bruto | Ventas menos el coste directo de lo vendido. | Ventas menos el coste de los bienes vendidos. |
| Margen bruto | Beneficio bruto dividido entre las ventas, en porcentaje. | Un 74 % en 2025 frente al 77,2 % de 2019 en el caso. |
| EBIT | Beneficio antes de intereses e impuestos, tras contar el desgaste de los activos. | El escalón al que se llega tras los gastos operativos. |
| EBITDA | EBIT más depreciación y amortización; antes de intereses e impuestos. | EBIT sin el desgaste de los activos, para comparar motores operativos. |
| Consenso de analistas | Conjunto de previsiones de varios analistas para ventas, beneficio y BPA de los próximos años. | La brújula externa contra la que se contrasta tu proyección propia. |
| Modelo de negocio | Forma en que una empresa consigue que alguien le pague: qué ofrece, a quién, cómo cobra y por qué le eligen a ella. | Vender marcas de belleza por canales y regiones concretas. |
| Cuota de mercado | Parte de las ventas de un sector que corresponde a una empresa. | El techo de sentido común para cualquier ritmo proyectado. |
| CAGR | Crecimiento anual medio compuesto de las ventas en un periodo. | Pasar de 14.326 a 17.137 millones en cinco años es cerca de un 3,7 % anual. |

## Conexiones con otros capítulos

- Viene de: [T3 cap. 1 — Estructura de una tesis](01-estructura-de-una-tesis.md) — las hipótesis clave de ventas y gastos se convierten aquí en las primeras filas de volumen, precio y gastos.
- Viene de: [T1 cap. 3 — El lenguaje del beneficio](../temporada-1/03-el-lenguaje-del-beneficio.md) — reutilizas la cuenta de resultados histórica y su escalera de márgenes para montar la estructura del modelo.
- Viene de: [T1 cap. 4 — Midiendo las estimaciones](../temporada-1/04-midiendo-las-estimaciones.md) — el consenso de analistas es el contraste externo de tus proyecciones propias, con su cobertura y su dispersión ya conocidas.
- Esto se usará en: [T3 cap. 3 — Modelización II](03-modelizacion-ii.md) — los ratios de gasto preparados aquí se convierten en gastos proyectados y se afina la cuenta de resultados.
- Esto se usará en: [T3 cap. 4 — Modelización III](04-modelizacion-iii.md) — la cuenta proyectada se conecta con inversión, capital de trabajo y balance.
- Esto se usará en: [T3 cap. 5 — Modelización IV](05-modelizacion-iv.md) — el modelo completo, hasta los tres estados, se construye sobre estas primeras proyecciones.
- Esto se usará en: [T3 cap. 6 — Valoración por DFC](06-valoracion-por-dfc.md) — el descuento de flujos necesita unos ingresos y unos gastos proyectados con hipótesis explícitas, no un total tecleado.

## Fuentes

- Página del capítulo: https://www.capitalfaktoryresearch.com/el-origen-del-inversor/t3-captulo-2-modelizacin-de-empresas-i (comprobada el 2026-12-11, devuelve 200).
- Vídeo: https://www.youtube.com/watch?v=3llFu2QQtJE (T.3. Clase 2: «Modelización de Empresas I», canal Capital Faktory Research - CFR).
- Material descargable del curso:
  - Excel de la clase: https://docs.google.com/spreadsheets/d/1tJ2ewomtkqd79tJgO5RlyZ_z0HpY6HI7LNcfBFWJ1mo/export?format=xlsx (comprobado el 2026-12-11, devuelve 200; es la hoja replicada en el ejemplo de este capítulo).
  - Diapositivas: ninguna. La página del capítulo indica que esta clase no tiene diapositivas asignadas.
  - Ejercicios propuestos: replicar desde cero el Excel de la clase hasta el punto alcanzado, según la propia página del capítulo.
