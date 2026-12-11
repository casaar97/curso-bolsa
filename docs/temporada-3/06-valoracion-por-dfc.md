# T3 · Capítulo 6: Valoración por DFC

> Temporada 3 — La tesis de inversión · Fuente: [página del capítulo](https://www.capitalfaktoryresearch.com/el-origen-del-inversor/t3-captulo-6-valoracin-por-dfc) · [Vídeo](https://www.youtube.com/watch?v=WCaBpT1pRIg)

<div class="video-embed">
<iframe src="https://www.youtube.com/embed/WCaBpT1pRIg" title="Vídeo de la lección en YouTube" loading="lazy" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
</div>

## Qué vas a aprender

- A responder cuánto vale hoy el dinero que una empresa generará en los próximos diez años.
- A emparejar cada flujo con su tasa: FCFF con WACC para toda la empresa, FCFE con Ke para el accionista.
- A construir el valor terminal con un crecimiento perpetuo prudente y traerlo a hoy sin olvidarlo.
- A aplicar el modelo cerrado de los capítulos 2 a 5 en una hoja de descuento de flujos de caja paso a paso.
- A leer el resultado sin creértelo a ciegas: peso del valor terminal, sensibilidad a la tasa y rentabilidad esperada.

## Antes de empezar

- Prerrequisito: [modelización de empresas](02-modelizacion-i.md) — Traducción de las hipótesis de la tesis a cifras futuras de ingresos, gastos y beneficios en una hoja de cálculo.
- Prerrequisito: [modelo de tres estados enlazados](05-modelizacion-iv.md) — Cuenta, balance y flujos proyectados con fórmulas que se alimentan entre sí, sin huecos en caja, deuda ni patrimonio.
- Prerrequisito: [flujo de caja libre para la empresa (FCFF)](../temporada-1/07-flujos-de-efectivo.md) — Efectivo disponible para todos los financiadores tras impuestos operativos, inversión en activos y capital de trabajo.
- Prerrequisito: [flujo de caja libre para el accionista (FCFE)](../temporada-1/07-flujos-de-efectivo.md) — Efectivo que queda para los accionistas tras inversión, intereses y movimientos netos de deuda.
- Prerrequisito: [valor de empresa (EV)](../temporada-1/04-midiendo-las-estimaciones.md) — Capitalización bursátil más la deuda neta de la empresa.
- Prerrequisito: [deuda neta](../temporada-1/05-indicadores-de-calidad.md) — Deuda financiera con coste menos la caja disponible.
- Prerrequisito: [coste de capital](../temporada-1/05-indicadores-de-calidad.md) — Rentabilidad mínima —del patrimonio (Ke) o media de deuda y patrimonio (WACC)— para crear valor.
- Prerrequisito: [ROE](../temporada-1/05-indicadores-de-calidad.md) — Beneficio neto dividido entre el patrimonio neto; rentabilidad sobre los fondos de los accionistas.
- Prerrequisito: [tasa de reinversión](../temporada-1/05-indicadores-de-calidad.md) — Beneficio neto menos dividendos y recompras, dividido entre el beneficio neto.
- Prerrequisito: [crecimiento estructural](../temporada-1/05-indicadores-de-calidad.md) — Retorno sobre el capital multiplicado por su tasa de reinversión emparejada, como estimación base a largo plazo.
- Prerrequisito: [valor en libros por acción](05-modelizacion-iv.md) — Patrimonio neto atribuido dividido entre el número de acciones.

Estos conceptos se explican aquí por primera vez:

- valoración por descuento de flujos de caja (DFC)
- valor presente
- tasa de descuento
- valor terminal
- tasa de crecimiento terminal (g2)
- tasa de crecimiento a medio plazo (g)
- coste medio ponderado del capital (WACC)
- coste del patrimonio neto (Ke)
- modelo CAPM
- valor para el accionista (Equity Value)

Los capítulos 2 a 5 construyeron la empresa en una hoja: ventas, cuenta hasta el beneficio neto final, circulante, caja, deuda, patrimonio y FCFE de 2026E a 2030E. Este capítulo no proyecta nada nuevo en el negocio. Toma esos flujos ya calculados, los trae a hoy y les suma todo lo que vendrá después del año 10.

## Conceptos desde cero

### 1. ¿Cuánto vale hoy el dinero de mañana?

Un euro hoy no vale lo mismo que un euro dentro de cinco años, porque el de hoy se puede poner a trabajar ya. Esa es toda la idea del **valor presente**: lo que vale hoy una cantidad que llegará en el futuro, después de descontarla durante los años que faltan.

El descuento se hace a la **tasa de descuento**: el porcentaje anual que refleja cuánto te cuesta esperar y cuánto riesgo tiene cobrar esa cantidad. A mayor tasa, menor valor hoy; a menor tasa, mayor valor hoy. Por eso la tasa no es un detalle técnico menor: es media valoración.

La **valoración por descuento de flujos de caja (DFC)** suma tres piezas: el valor presente de cada flujo de los años proyectados, el valor presente del valor terminal y, si el flujo es el de toda la empresa, el ajuste posterior hasta el accionista. No pregunta a cuánto cotiza la acción. Pregunta cuánto debería valer según la caja que genera.

!!! example "Ejemplo"
    Una empresa ficticia generará 100 millones dentro de 5 años. Descontados al 8 % anual, hoy valen 100 / 1,08^5 = 68,06 millones. Si la tasa fuera del 4 %, valdrían 82,19: el flujo es el mismo y solo ha cambiado la exigencia al esperar.

La fórmula de cada año es siempre la misma:

`Valor presente = Flujo del año t / (1 + tasa de descuento)^t`

El exponente es el número de año: 1 para el primer flujo, 2 para el segundo, y así hasta el último año proyectado. Poner 0 al primer año es un error clásico: ese flujo llega dentro de un año, no hoy.

### 2. Emparejar flujo y tasa: la decisión que manda en todo lo demás

Antes de descontar hay que responder a una pregunta: ¿quieres valorar toda la empresa o solo la parte de los accionistas? Hay dos parejas correctas y no se pueden cruzar.

| Flujo que descuentas | Tasa que aplicas | Lo que obtienes |
|---|---|---|
| FCFF, caja para todos los financiadores | WACC, coste medio de deuda y patrimonio | Valor de empresa (EV) |
| FCFE, caja ya para el accionista | Ke, coste del patrimonio | Valor para el accionista (Equity Value) |

Con FCFF obtienes el negocio entero. Para llegar a las acciones restas la deuda neta y divides entre las acciones. Con FCFE llegas directo al accionista: el valor ya es suyo, porque los intereses ya salieron del flujo.

!!! example "Ejemplo"
    Una empresa ficticia vale 1.000 millones como negocio completo y debe 250 de deuda neta. Su valor para el accionista es 1.000 − 250 = 750. Con 100 millones de acciones, son 7,50 por acción. Descontar su FCFF al Ke habría mezclado dos parejas y dado un número sin dueño claro.

La hoja de esta lección usa la segunda pareja: descuenta el FCFE que ya calculó el modelo cerrado, al Ke. La fila de la hoja escribe «WACC = Ke» porque, en la aplicación práctica, ambos quedan igualados al mismo 8 % por la simplificación que se explica en la sección 3.

### 3. La tasa de descuento por dentro: WACC y Ke

El **coste medio ponderado del capital (WACC)** es el coste medio de toda la financiación. Pondera cuánto pesa la deuda y cuánto pesa el patrimonio, y el coste de cada parte:

`WACC = [D / (D + E)] × Kd × (1 − t) + [E / (D + E)] × Ke`

Ahí D es la deuda, E el patrimonio, Kd el coste medio de la deuda, t la tasa impositiva y Ke el **coste del patrimonio neto**: la rentabilidad mínima que exige quien pone patrimonio, comparando con lo que podría ganar en una alternativa segura.

El coste de la deuda se promedia por tramos, ponderando cada préstamo o bono por su peso. Se multiplica por (1 − t) por el **escudo fiscal**: los intereses bajan el beneficio antes de impuestos y por tanto bajan los impuestos, de modo que la deuda cuesta menos después de impuestos de lo que sugiere su tipo nominal.

!!! example "Ejemplo"
    Una empresa ficticia se financia con un 60 % de deuda y un 40 % de patrimonio. Su deuda cuesta el 5 % antes de impuestos y paga el 25 % de impuestos, así que cuesta 5 % × (1 − 0,25) = 3,75 %. Si su Ke es el 9 %, el WACC es 0,60 × 3,75 % + 0,40 × 9 % = 5,85 %.

Para estimar Ke se usa el **modelo CAPM**:

`Ke = Rf + beta × (Rm − Rf)`

Rf es la rentabilidad libre de riesgo, normalmente el bono público a 10 años de la zona de referencia. Rm es la rentabilidad histórica media del mercado de referencia, y (Rm − Rf) es la prima que el mercado exige por pasar de lo seguro a la renta variable. La beta mide cuánto se mueve esa acción con el mercado: beta 1 es moverse como el mercado, beta 1,2 es moverse un 20 % más en la misma dirección.

!!! example "Ejemplo"
    Una empresa ficticia usa una Rf del 3 %, una beta de 1,2 y una Rm del 8 %. Su Ke es 3 % + 1,2 × (8 % − 3 %) = 9 %. El 6 % extra sobre la Rf es la compensación por moverse más que el mercado.

Con esto ya puedes seguir la teoría de la clase: la tasa sube cuando suben los tipos seguros, porque la alternativa sin riesgo paga más y el accionista exige más para cambiarse; y baja en el caso contrario. La clase lo enseña con un caso ficticio completo de WACC y CAPM antes de pasar a la empresa real, y en esa aplicación práctica simplifica fijando el Ke en el 8 % para cualquier empresa occidental —la hoja lo escribe como «WACC = Ke» plano—, como punto de partida del curso, con el límite de que esa tasa debería variar con el riesgo de cada empresa.

!!! warning "Corrección sobre el curso"
    Fijar el 8 % para cualquier empresa, igualando WACC y Ke en una sola cifra, es solo el ejercicio inicial de la clase. En tu modelo, cada pareja lleva su tasa: el FCFF se descuenta al WACC de esa empresa (su coste de deuda tras impuestos y su Ke por CAPM, ponderados por su estructura de financiación) y el FCFE al Ke de esa empresa, con su beta y su riesgo. Un 8 % plano trata igual a una empresa defensiva que a una cíclica apalancada y puede mover el valor un 20 % o más, como muestra la propia sensibilidad de esta sección. Úsalo para aprender la mecánica y acompáñalo siempre de una sensibilidad —por ejemplo, 7 %, 8 % y 9 %— antes de creerte el resultado.

### 4. El valor terminal: todo lo que pasa después del año 10

Ninguna proyección llega a perpetuidad año por año. Tras el último año proyectado se supone que la empresa sigue operando y creciendo a un ritmo constante y bajo. Ese crecimiento es la **tasa de crecimiento terminal (g2)**, y el valor de todos esos flujos posteriores, medido en el último año, es el **valor terminal**:

`Valor terminal = Flujo del último año × (1 + g2) / (tasa de descuento − g2)`

La clase enseña un rango de prudencia para g2 entre el 1,5 % y el 3,5 %: a perpetuidad, una empresa no puede crecer más que la economía entera, porque acabaría siendo más grande que ella. El 2 % es el estándar que más se ve en modelos ajenos; la hoja de esta lección usa el 3 %.

!!! example "Ejemplo"
    Una empresa ficticia termina el año 10 con un flujo de 100 millones, una tasa del 8 % y una g2 del 3 %. Su valor terminal en el año 10 es 100 × 1,03 / (8 % − 3 %) = 2.060. Traído a hoy son 2.060 / 1,08^10 = 954 millones. Si la tasa subiera al 9 %, ese mismo valor presente caería a unos 725 millones, un 24 % menos sin tocar ningún flujo.

Fíjate en la lección de ese ejemplo: como el valor terminal suele pesar entre el 60 % y el 80 % de la valoración total, mover la tasa o g2 cambia el resultado más que cambiar un año intermedio. Por eso la clase advierte de que un analista puede tocar solo esos dos números y mover el precio objetivo sin tocar las proyecciones del negocio: el DFC es un marco riguroso, no una certeza.

### 5. Los cinco pasos del DFC, con el método de esta hoja

El procedimiento completo, en orden, es este:

1. **Elige pareja flujo–tasa.** FCFF con WACC para toda la empresa, o FCFE con Ke para el accionista. En esta hoja: FCFE con Ke.
2. **Decide el horizonte.** La clase proyecta en detalle 5 años —los del modelo cerrado— y extiende hasta 10 sin rehacer el negocio.
3. **Extiende los años 6 a 10 con g.** La **tasa de crecimiento a medio plazo (g)** crece el último flujo modelado año a año hasta el año 10. Aquí no se inventa: sale del modelo como ROE ajustado medio multiplicado por la tasa de reinversión media en base al valor en libros, la misma pareja retorno × reinversión del crecimiento estructural.
4. **Descuenta cada flujo.** Cada año se divide entre (1 + tasa) elevado a su número de año. La suma es el valor presente del horizonte explícito.
5. **Valúa el terminal y suma.** Calculas el valor terminal desde el flujo del año 10, lo descuentas 10 años y lo sumas a la suma anterior. Si usaste FCFF, restas la deuda neta para llegar al accionista; si usaste FCFE, ya estás ahí. Divides entre las acciones y comparas con el precio actual.

!!! example "Ejemplo"
    Una empresa ficticia descuenta su primer flujo de 100 millones al 8 % a un año y obtiene 92,59 de valor presente. Su segundo flujo, de 110, descontado a dos años vale 94,31. La suma de ambos, 186,90, es solo su horizonte explícito: aún falta el valor terminal.

Esa es la teoría. Ahora toca bajarla a la hoja, que es donde la clase pasa la segunda mitad.

### 6. El procedimiento en Excel, paso a paso

Para replicarlo sobre tu modelo cerrado de los capítulos 2 a 5, el orden de la clase es este:

1. **Localiza el FCFE del modelo.** La hoja trae ya el flujo de caja libre para el accionista de 2026E a 2030E desde el capítulo 5. No recalcules el negocio: enlaza esas celdas.
2. **Crea el bloque DFC bajo el modelo.** Escribe una fila de años 1 a 10 y otra con el FCFE de cada año. Los años 1 a 5 enlazan al FCFE de 2026E a 2030E con fórmulas, nunca tecleados.
3. **Calcula el ROE ajustado medio.** Promedia el ROE ajustado de los cinco años modelados: en la hoja, 31,26 %.
4. **Calcula la tasa de reinversión media.** Promedia la tasa de reinversión en base al valor en libros de esos mismos cinco años: en la hoja, 22,54 %.
5. **Calcula g y extiende hasta el año 10.** g es el producto de ambos promedios: 31,26 % × 22,54 % = 7,05 %. Cada año del 6 al 10 es el anterior multiplicado por (1 + g). No uses el crecimiento de ventas: usas el crecimiento que el propio modelo espera de sus activos con ese retorno y esa reinversión.
6. **Escribe los dos supuestos de la fila de tasas.** La tasa de descuento plana —en la hoja, Ke igualado al WACC al 8 % todos los años— y g2, la tasa terminal —en la hoja, 3 %—. Son celdas de entrada: la sensibilidad posterior se hace tocando solo esas dos.
7. **Descuenta año a año.** Cada valor presente es `FCFE del año / (1 + tasa)^año`, con el año sacado de la fila de años que escribiste en el paso 2. Arrastra la fórmula del 1 al 10.
8. **Suma el horizonte explícito.** La suma de los diez valores presentes es una sola celda: en la hoja, 13.333 millones.
9. **Calcula el valor terminal y tráelo a hoy.** Primero el flujo terminal del año 10 creciendo a g2 y dividido entre (tasa − g2); después ese importe dividido entre (1 + tasa)^10. En la hoja: 61.701 y 28.580 millones, respectivamente.
10. **Suma y divide por acción.** Equity Value = suma del horizonte + valor terminal presente. El valor por acción divide ese total entre el número de acciones del primer año proyectado, 358,9 millones en la hoja: 116,78.
11. **Registra los pesos.** Peso del terminal = valor terminal presente / Equity Value; peso de los flujos = suma del horizonte / Equity Value. Los dos deben sumar el 100 %. En la hoja: 68,19 % y 31,81 %.
12. **Calcula el crecimiento anual esperado.** Es la media ponderada de g2 y de g con esos dos pesos: 68,19 % × 3 % + 31,81 % × 7,05 % = 4,29 %. Es el ritmo al que la hoja deja crecer el valor total en los años siguientes.
13. **Proyecta el valor a 5 años y su dividendo.** Valor estimado en 2030 = Equity Value × (1 + crecimiento anual esperado)^5, dividido entre las acciones esperadas de 2030, 354,1 millones: 146,00 por acción. Debajo, la rentabilidad por dividendo de cada año es su dividendo por acción proyectado dividido entre el precio actual de entrada de la hoja, 99; sumadas dan 6,28 % en cinco años y 1,26 % anualizado al dividir entre 5.
14. **Calcula la TIR por DFC.** Es la rentabilidad anual compuesta del precio actual al precio de 2030 —función RRI en la hoja: `RRI(5, 99, 146)` ≈ 8,08 %— más la rentabilidad por dividendo anualizada del paso anterior: 8,08 % + 1,26 % ≈ 9,33 %.

### 7. Leer el resultado sin engañarte

Del bloque DFC la hoja saca tres lecturas distintas, y conviene no mezclarlas:

- **Valor hoy frente a precio hoy.** 116,78 frente a los 99 de entrada es un +17,96 % de rentabilidad esperada inmediata. Es la foto de «¿está barata hoy según mi modelo?».
- **Precio objetivo a 5 años.** 146,00 en 2030 es un +47,48 % acumulado sobre los 99, sin contar dividendos. No es una promesa de que cotice ahí: es el valor que tu modelo asigna a esa fecha si el crecimiento esperado se cumple.
- **TIR anualizada con dividendos.** El 9,33 % reparte ese recorrido en cinco años y le suma el cobro anual por dividendo. Es la cifra comparable con tu rentabilidad mínima por año.

La clase añade una última lectura útil: dividir el precio objetivo entre el beneficio por acción proyectado convierte el DFC en un múltiplo implícito. Con 146,00 entre el BPA ajustado de 2030 de 5,30 salen unas 27,5 veces ese beneficio; contra el BPA de 2026, 2,49, salen unas 58,6 veces. El múltiplo no lo has elegido tú: lo ha decidido el descuento. Por eso la clase insiste en que la valoración por múltiplos es una aproximación simplificada al mismo descuento, y en que el método alternativo por retornos sobre el capital del capítulo siguiente hará ese trabajo de otra forma.

Tres controles antes de dar el número por bueno:

1. **Los pesos suman y el terminal avisa.** Si el valor terminal pesa más del 80 %, tu valoración depende casi solo de g2 y de la tasa: revísalos antes que ningún flujo.
2. **La tasa manda sola.** Sube la tasa 1 punto y baja g2 medio punto en una copia: si el valor por acción se mueve decenas de puntos, anota esa fragilidad junto al resultado en lugar de esconderla.
3. **Cada flujo está enlazado.** Cambia un supuesto del modelo cerrado y comprueba que el FCFE de los años 1 a 5 y el bloque DFC se mueven solos. Si no se mueven, has tecleado un número.

## El ejemplo del curso

!!! example "El caso de la lección"
    La clase abre con un caso ficticio redondo —flujos de 100 a 235 millones en diez años, una WACC hipotética calculada por tramos de deuda y un CAPM con beta 1,2 que da un Ke del 8,8 %— para enseñar la mecánica, y enseguida aclara su práctica: usa directamente un coste del patrimonio del 8 %, sin beta, y descuenta el FCFE. Con Estée Lauder, la hoja toma el FCFE ya modelado de 2026E a 2030E —de unos 1.218 a unos 2.131 millones—, calcula un ROE ajustado medio del 31,26 % y una tasa de reinversión media del 22,54 %, y de ahí una g a medio plazo del 7,05 % con la que extiende el flujo hasta el año 10, unos 2.995 millones; desconta los diez años al 8 % plano y suma 13.333 millones de valor presente. El valor terminal, con una g2 del 3 %, es un flujo de 61.701 millones en el año 10, que traído a hoy vale 28.580: el 68,19 % del Equity Value total de 41.913 millones, frente al 31,81 % de los flujos explícitos. Dividido entre 358,9 millones de acciones sale un valor de 116,78 por acción, un 17,96 % sobre el precio actual de entrada de 99 que usa la hoja. El crecimiento anual esperado, ponderado entre la g2 y la g, es el 4,29 %, y con él la hoja proyecta un valor de 146,00 por acción en 2030 —un 47,48 % acumulado sobre los 99— más un 6,28 % de dividendos cobrados en los cinco años (1,26 % anualizado), para una TIR por DFC estimada del 9,33 % anual. La enseñanza no es «comprar o no»: es que el precio de hoy, el objetivo a cinco años y la rentabilidad anual son tres lecturas del mismo descuento, y que más de dos tercios de esa valoración viven después del año 10.

!!! warning "Corrección sobre el curso"
    Ojo con las cifras de esta lección: el FCFE de 2026E es aquí de unos 1.218 millones, pero el capítulo 5 lo dejaba en unos 1.374 millones, y las dos versiones del modelo del curso no cuadran entre sí en este punto ni la clase lo concilia. No memorices ninguna de las dos: en tu propio modelo, calcula el FCFE con una sola definición cerrada —beneficio neto más depreciación, menos capex, menos aumento del capital de trabajo, más deuda emitida menos reembolsada— y comprueba que se reconcilia con el flujo de operaciones menos capex más movimiento neto de deuda de tu hoja. Si no cuadra, busca la partida que falta antes de valorar: hay un error en la hoja, no una opinión.

## Errores típicos de principiante

- **Cruzar las parejas flujo–tasa** → se comete porque WACC y Ke «parecen lo mismo» → evítalo con la tabla de la sección 2: FCFF con WACC hasta el EV, FCFE con Ke hasta el accionista, nunca al revés.
- **Teclear los flujos en el bloque DFC en vez de enlazarlos** → se comete porque copiar el número es rápido → evítalo enlazando cada año 1 a 5 a su celda del modelo cerrado, para que un cambio de supuesto mueva la valoración sola.
- **Olvidar descontar el valor terminal** → se comete porque el número «ya es grande» y parece de hoy → evítalo trayéndolo entre (1 + tasa)^10, igual que el flujo del año 10: en la hoja, 61.701 pasan a 28.580.
- **Descontar el primer año con exponente 0** → se comete porque la fila de años empieza en 1 y se arrastra mal → evítalo comprobando el año 1 a mano: 1.218 / 1,08 ≈ 1.128, no 1.218.
- **Poner una g2 alta porque la empresa crece rápido hoy** → se comete porque se confunde el crecimiento de los próximos años con el perpetuo → evítalo dejando el crecimiento fuerte en los años 1 a 10 y una g2 entre el 1,5 % y el 3,5 %: a perpetuidad nadie crece más que su economía.
- **Extender los años 6 a 10 con el crecimiento de ventas** → se comete porque la fila de ventas «ya está ahí» → evítalo con la g del modelo: ROE medio por reinversión media (7,05 % en la hoja), que es el ritmo que el propio negocio reinvierte.
- **Mover la tasa o la g2 hasta que salga el precio que querías** → se comete porque la hoja lo permite en dos celdas → evítalo escribiendo los supuestos antes de ver el resultado y anotando la sensibilidad junto a él: si un punto de tasa te cambia el valor un 24 %, el honesto es decirlo.
- **Leer el 116,78 como precio garantizado** → se comete porque el número sale con dos decimales → evítalo recordando a qué precio entra el modelo: 99 en la hoja, con un 8 % fijo y una g2 del 3 %; cambia esos supuestos y el «valor» cambia con ellos.

## Tarea práctica

La tarea que propone la propia lección en la página del capítulo es **replicar desde cero la hoja de valoración enseñada en la clase, solo hasta el punto llegado hoy**. Esta es su versión ordenada, para hacerla mientras vuelves a ver la clase:

1. **Parte de tu modelo cerrado del capítulo 5.** No rehagas ventas, cuenta ni flujos: enlaza el FCFE de 2026E a 2030E ya calculado.
2. **Crea el bloque DFC.** Años 1 a 10, flujos enlazados en los cinco primeros y extendidos con g en los cinco siguientes.
3. **Calcula g desde el modelo.** Media del ROE ajustado y media de la tasa de reinversión en base al valor en libros; multiplica.
4. **Escribe tasa y g2 como únicos supuestos.** En la clase: 8 % plano y 3 %.
5. **Descuenta, suma el horizonte y valúa el terminal.** Trae el terminal a hoy y suma ambas piezas.
6. **Divide por acción y registra los pesos.** Comprueba que terminal más flujos suman el 100 % y anota cuánto pesa cada pieza.
7. **Añade la lectura a 5 años.** Crecimiento anual esperado ponderado, valor en 2030 por acción, dividendos acumulados y TIR por DFC.
8. **Haz una sensibilidad mínima.** Copia la hoja, sube la tasa 1 punto y baja g2 medio punto, y anota cuánto se mueve el valor por acción. Ese número, junto al resultado, es tu entrega honesta.

El entregable no es un precio. Es una hoja en la que puedes decir qué flujo descuenta cada celda, qué tasa y qué crecimiento mandan en el resultado y cuánto se tambalea el valor si cambian.

## Autoevaluación

1. Una empresa ficticia recibirá 100 millones dentro de 3 años y la tasa de descuento es el 8 %. ¿Cuál es su valor presente?

??? respuesta "Respuesta"
    100 / 1,08^3 = 79,38 millones. El exponente es el año que falta, en este caso 3.

2. Una empresa ficticia tiene un FCFF perpetuo valorable en 1.250 millones como negocio completo, una deuda neta de 250 y 100 millones de acciones. ¿A qué tasa descuentas y cuánto vale cada acción?

??? respuesta "Respuesta"
    El FCFF se descuenta al WACC y da el valor de empresa. Al accionista llegan 1.250 − 250 = 1.000 millones, es decir, 10,00 por acción. Descontarlo con Ke habría cruzado las parejas.

3. El flujo del año 10 de una empresa ficticia es de 200 millones, la tasa es el 7,5 % y la g2 es el 2,5 %. ¿Cuánto vale su valor terminal en el año 10?

??? respuesta "Respuesta"
    200 × 1,025 / (7,5 % − 2,5 %) = 205 / 0,05 = 4.100 millones, medidos en el año 10. Para sumarlo a los flujos hay que descontarlo 10 años.

4. En la hoja de Estée Lauder, la suma de los valores presentes de los años 1 a 10 es de 13.333 millones y el valor terminal presente es de 28.580. ¿Cuál es el Equity Value y qué parte pesa el terminal?

??? respuesta "Respuesta"
    13.333 + 28.580 = 41.913 millones. El terminal pesa 28.580 / 41.913 = 68,19 %: más de dos tercios de la valoración viven después del año 10.

5. La hoja pasa de un precio actual de 99 a un valor de 146,00 en 5 años y suma un 1,26 % anualizado de dividendos, con una TIR resultante del 9,33 %. ¿Por qué la TIR no es el 17,96 % de rentabilidad esperada que sale al comparar 116,78 con 99?

??? respuesta "Respuesta"
    Son lecturas distintas. El 17,96 % es la distancia inmediata entre el valor de hoy según el modelo y el precio de entrada; la TIR reparte en 5 años el recorrido hasta el valor de 2030, con capitalización compuesta vía RRI, y le suma el dividendo cobrado cada año.

## Glosario de este capítulo

| Término | Definición simple | Ejemplo |
|---|---|---|
| Valoración por descuento de flujos de caja (DFC) | Suma de los flujos futuros traídos a hoy con una tasa de descuento, más su valor terminal traído a hoy. | 13.333 de flujos de los años 1 a 10 más 28.580 terminales: 41.913 millones. |
| Valor presente | Valor hoy de un flujo futuro después de descontarlo a la tasa elegida durante los años que faltan. | 100 dentro de 5 años al 8 % hoy valen 68,06. |
| Tasa de descuento | Porcentaje anual que convierte flujos futuros en valor de hoy y refleja riesgo y coste de oportunidad. | 8 % plano en la hoja de Estée Lauder. |
| Valor terminal | Valor, en el último año proyectado, de todos los flujos posteriores calculados con un crecimiento constante. | 61.701 millones en el año 10, antes de traerlo a hoy. |
| Tasa de crecimiento terminal (g2) | Crecimiento perpetuo supuesto a partir del último año proyectado para calcular el valor terminal. | 3 % en la hoja, dentro del rango enseñado del 1,5 % al 3,5 %. |
| Tasa de crecimiento a medio plazo (g) | Crecimiento anual aplicado a los años 6 a 10, calculado aquí como ROE medio por tasa de reinversión media. | 31,26 % × 22,54 % = 7,05 % en Estée Lauder. |
| Coste medio ponderado del capital (WACC) | Coste medio de toda la financiación: peso de deuda por coste tras impuestos más peso de patrimonio por Ke. | Una ficticia al 60 % de deuda: 0,60 × 3,75 % + 0,40 × 9 % = 5,85 %. |
| Coste del patrimonio neto (Ke) | Rentabilidad mínima que exige quien pone patrimonio para invertir en esa empresa frente a alternativas seguras. | 8 % fijo en la aplicación práctica; 9 % en el ejemplo CAPM ficticio. |
| Modelo CAPM | Fórmula Ke = Rf + beta × (Rm − Rf) para estimar Ke desde riesgo libre, sensibilidad y mercado. | 3 % + 1,2 × (8 % − 3 %) = 9 % en el ejemplo ficticio. |
| Valor para el accionista (Equity Value) | Valor presente total de la parte de los accionistas, antes de dividirlo entre acciones. | 41.913 millones en total; 116,78 por acción. |
| Flujo de caja libre para la empresa (FCFF) | Efectivo disponible para todos los financiadores tras impuestos operativos, inversión en activos y capital de trabajo. | Se descuenta al WACC y da el valor de empresa antes de restar deuda neta. |
| Flujo de caja libre para el accionista (FCFE) | Efectivo que queda para los accionistas tras inversión, intereses y movimientos netos de deuda. | De unos 1.218 millones en 2026E a unos 2.131 en 2030E en la hoja. |
| Valor de empresa (EV) | Capitalización bursátil más la deuda neta de la empresa. | Es lo que se obtiene al descontar FCFF; al accionista se llega restando la deuda neta. |
| Deuda neta | Deuda financiera con coste menos la caja disponible. | Se resta del EV cuando el flujo descontado ha sido el FCFF. |

## Conexiones con otros capítulos

- Viene de: [T3 cap. 2 — Modelización I](02-modelizacion-i.md) — reutilizas las ventas proyectadas, denominador de casi todos los ratios que alimentan los flujos.
- Viene de: [T3 cap. 3 — Modelización II](03-modelizacion-ii.md) — reutilizas la cuenta hasta el beneficio neto, la tasa impositiva normalizada, el BPA ajustado y la política de payout que hoy paga el dividendo descontado en la lectura.
- Viene de: [T3 cap. 4 — Modelización III](04-modelizacion-iii.md) — reutilizas el circulante y el cambio de capital de trabajo ya dentro del flujo de operaciones.
- Viene de: [T3 cap. 5 — Modelización IV](05-modelizacion-iv.md) — reutilizas el modelo cerrado y, sobre todo, su FCFE de 2026E a 2030E, que es la serie que hoy se descuenta.
- Viene de: [T1 cap. 7 — Flujos de efectivo](../temporada-1/07-flujos-de-efectivo.md) — reutilizas las definiciones de FCFF y FCFE y la forma de leer el estado de flujos.
- Esto se usará en: [T3 cap. 7 — Valoración por retornos](07-valoracion-por-retornos.md) — el método alternativo por retornos sobre el capital que la clase anuncia como su valoración habitual, frente a este descuento.

## Fuentes

- Página del capítulo: https://www.capitalfaktoryresearch.com/el-origen-del-inversor/t3-captulo-6-valoracin-por-dfc (comprobada el 2026-12-11, devuelve 200).
- Vídeo: https://www.youtube.com/watch?v=WCaBpT1pRIg («T.3. CLASE 6 - "Valoración de empresas I: Descuento de Flujos de Caja (DFC)"», canal Capital Faktory Research - CFR; comprobado el 2026-12-11, devuelve 200).
- Material descargable del curso:
  - Apuntes en PDF: https://docs.google.com/document/d/1e2LzjHIgVzEEz0TcfGRDBX3aCyJnIaGtkOePNZie58E/export?format=docx (comprobado el 2026-12-11, devuelve 200).
  - Excel de la clase: https://docs.google.com/spreadsheets/d/1HbKSBOuqJeR6VlUaVTvnjUPneXBnh1RcCLMGH19Z2O4/export?format=xlsx (comprobado el 2026-12-11, devuelve 200 tras la redirección habitual de Google; es la hoja cuyas cifras resume el ejemplo de este capítulo).
  - Diapositivas: https://drive.google.com/uc?export=download&id=1eedT81BONsTKB6DIVmx2u4SK5sSvqWRU (comprobado el 2026-12-11, devuelve 200).
  - Ejercicios propuestos: replicar desde cero el Excel de valoración enseñado en la clase, solo hasta el punto llegado hoy, según la propia página del capítulo.
