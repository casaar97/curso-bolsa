# T3 · Capítulo 4: Modelización de Empresas III

> Temporada 3 — La tesis de inversión · Fuente: [página del capítulo](https://www.capitalfaktoryresearch.com/el-origen-del-inversor/t3-captulo-4-modelizacin-de-empresas-iii) · [Vídeo](https://www.youtube.com/watch?v=Y2Y_83RkXzE)

<div class="video-embed">
<iframe src="https://www.youtube.com/embed/Y2Y_83RkXzE" title="Vídeo de la lección en YouTube" loading="lazy" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
</div>

## Qué vas a aprender

- A proyectar las partidas operativas del balance como porcentaje de las ventas, con ajustes escritos en puntos porcentuales.
- A construir el capital de trabajo circulante neto sumando lo que la empresa espera cobrar y lo que tiene guardado, y restando lo que debe a corto plazo.
- A leer el cambio anual de ese circulante: si crece, consume caja; si baja, la libera.
- A montar el flujo de caja de operaciones por el método indirecto, enlazando el beneficio neto ya proyectado en el capítulo anterior.
- A distinguir lo que hoy queda en blanco a propósito —caja, deuda financiera, patrimonio e intereses— y a no leer esos huecos como ceros.

## Antes de empezar

- Prerrequisito: [proyección por porcentaje de ventas](03-modelizacion-ii.md) — Método que proyecta una partida aplicando un porcentaje supuesto de las ventas de cada año.
- Prerrequisito: [proyección en cifra absoluta](03-modelizacion-ii.md) — Método que proyecta una partida en dinero año a año, con su crecimiento o recorte propios.
- Prerrequisito: [punto porcentual](03-modelizacion-ii.md) — Diferencia aritmética entre dos porcentajes: pasar del 26 % al 25,75 % son −0,25 puntos.
- Prerrequisito: [EBIT ajustado](03-modelizacion-ii.md) — EBIT sin el bloque de otros gastos separados como no habituales.
- Prerrequisito: [tasa impositiva normalizada](03-modelizacion-ii.md) — Tipo estable aplicado al beneficio antes de impuestos en lugar del tipo raro de un año concreto.
- Prerrequisito: [balance de situación](../temporada-1/06-exploradores-del-balance.md) — Foto en una fecha de lo que la empresa tiene, debe y ha puesto de sus accionistas.
- Prerrequisito: [capital de trabajo](../temporada-1/06-exploradores-del-balance.md) — Activo corriente menos pasivo corriente.
- Prerrequisito: [pasivo por arrendamiento](../temporada-1/06-exploradores-del-balance.md) — Obligación de pagar cuotas futuras por usar un activo alquilado.
- Prerrequisito: [estado de flujos de efectivo](../temporada-1/07-flujos-de-efectivo.md) — Estado que muestra en un periodo el efectivo generado y gastado, separado en operaciones, inversión y financiación.
- Prerrequisito: [flujo de caja operativo](../temporada-1/07-flujos-de-efectivo.md) — Efectivo que genera o consume la actividad principal tras cobros y pagos del negocio.
- Prerrequisito: [método indirecto](../temporada-1/07-flujos-de-efectivo.md) — Forma de calcular el flujo operativo partiendo del beneficio neto y ajustando partidas sin caja y cambios del circulante.
- Prerrequisito: [depreciación y amortización](../temporada-1/03-el-lenguaje-del-beneficio.md) — Reparto contable del coste de activos físicos e intangibles a lo largo de su vida útil.

Estos conceptos se explican aquí por primera vez:

- cuentas por cobrar
- inventarios
- gastos pagados por anticipado
- cuentas por pagar
- gastos devengados e ingresos diferidos
- capital de trabajo circulante neto
- cambio en el capital de trabajo

El capítulo anterior cerró la cuenta de resultados excepto los intereses. Este capítulo baja un piso: proyecta el circulante del balance y el flujo de caja de operaciones, y deja rotulados como pendientes la caja, la deuda financiera y el patrimonio, que se cierran en el capítulo 5.

## Conceptos desde cero

### 1. Qué se proyecta hoy y qué queda pendiente

La hoja de la clase no cambia de sitio: sigue siendo la de los capítulos 2 y 3, con el histórico a la izquierda y los años con letra E a la derecha. Debajo de la cuenta de resultados aparecen ahora dos bloques nuevos:

1. **El balance operativo.** Cinco partidas del circulante —cuentas por cobrar, inventarios, gastos pagados por anticipado, cuentas por pagar y gastos devengados e ingresos diferidos— más los arrendamientos totales. Todas se proyectan como porcentaje de las ventas.
2. **El flujo de caja de operaciones.** Parte del beneficio neto ya proyectado y le suma o resta las partidas que lo separan de la caja real del negocio, empezando por el cambio del circulante.

Lo que **no** entra hoy: la caja y los equivalentes, la deuda financiera y el patrimonio neto proyectados. En el Excel de la clase esas filas quedan en blanco en los años E, y de ahí vienen dos señales que hay que saber leer: algunos ratios dan error de división por cero y la deuda total de los años E suma solo los arrendamientos. No son resultados: son huecos rotulados hasta el capítulo 5, que cierra los tres estados y trae por fin los intereses a la cuenta.

!!! example "Ejemplo"
    Una empresa ficticia enseña su balance proyectado con la caja y la deuda en blanco y una nota al lado: «pendiente, capítulo siguiente». Su ratio de deuda neta parece caer de golpe a casi cero, pero nadie lo presenta como desendeudamiento: es solo la fila vacía haciendo su trabajo de aviso.

La tarea que propone la propia página del capítulo lo dice así: replicar **desde cero** el Excel enseñado en la clase, solo hasta el punto alcanzado hoy, es decir, **toda la cuenta de pérdidas y ganancias (excepto el cargo de intereses) más balance y flujo de caja de operaciones**.

### 2. El procedimiento en Excel, paso a paso

La idea central es una sola: las partidas del circulante se proyectan igual que los gastos en el capítulo 3, como porcentaje de las ventas del mismo año. El procedimiento ordenado, para replicarlo desde cero, es este:

1. **Parte de la hoja del capítulo 3.** No rehagas la cuenta: las ventas por segmento y el beneficio neto provisional ya están escritos y chequeados.
2. **Carga el histórico del balance y del flujo** en pestañas separadas, como hace la hoja de la clase. Esos años reales son la única base que tienen tus ratios: sin ellos no hay porcentaje que proyectar.
3. **Crea un bloque de ratios del balance debajo del balance.** Cada fila divide una partida entre las ventas de su mismo año. Aquí los pasivos también salen con signo positivo en el ratio, porque el ratio mide peso sobre ventas, no la suma del circulante: anota el criterio una sola vez.
4. **Escribe los supuestos proyectados de cada ratio**, año a año, en las columnas con letra E, y anota al lado cuánto se mueve y en qué unidad: puntos porcentuales, como en el coste de los bienes vendidos del capítulo 3.
5. **Proyecta cada partida del circulante con una fórmula**: partida del año = ventas del año × ratio supuesto de ese año. Ni una cifra tecleada suelta: cada importe debe poder reconstruirse desde su ratio.
6. **Proyecta los arrendamientos con el mismo método**, como porcentaje de las ventas, en su fila aparte. En la hoja de la clase el ratio queda plano, así que la deuda por arrendamientos crece solo porque crecen las ventas.
7. **Suma el capital de trabajo circulante neto con una fórmula** (sección 4) y calcula su porcentaje sobre ventas y su cambio año a año debajo, en el mismo bloque.
8. **Deja en blanco, y rotula como pendiente, la caja, la deuda financiera y el patrimonio proyectados.** Un hueco anotado vale más que un cero inventado: el cero se suma en las fórmulas como si fuera verdad.
9. **Monta el flujo de caja de operaciones por el método indirecto** enlazando celdas, no copiando cifras: el beneficio neto desde la cuenta, la compensación en opciones desde el bloque de otros gastos, y el cambio del circulante desde el balance, con el signo cambiado (sección 6).
10. **Suma el flujo de caja de operaciones con una fórmula** y calcula también la línea «sin cambios en el circulante», que sirve para mirar el motor de caja sin ese ruido.
11. **Pasa los chequeos de la sección 7 antes de dar la hoja por terminada.** En esta hoja, varios chequeos consisten en confirmar que los huecos siguen siendo huecos.

!!! example "Ejemplo"
    Una empresa ficticia cobra a sus clientes el 11 % de sus ventas. Si el año que viene vende 110 millones, sus cuentas por cobrar proyectadas son 110 × 0,11 = 12,1 millones. Si después decides que cobrará más tarde y subes el ratio al 11,3 %, la partida pasa a 12,43 millones sin tocar ninguna otra fila: todo el supuesto vive en ese ratio escrito.

### 3. Las cinco partidas del circulante, una a una

El circulante es el dinero atrapado entre cobrar, guardar, pagar por adelantado y pagar después. Cada partida se proyecta con su ratio, pero cada ratio cuenta una historia distinta:

**Cuentas por cobrar.** Son el dinero que los clientes todavía deben a la empresa por ventas ya hechas. La hoja supone que pesan cada vez más sobre las ventas: el ratio sube 0,30 puntos por año, del 10,7 % de 2025 al 12,2 % en 2030E. Traducido: la empresa cobra más tarde o vende con más peso de clientes lentos, y parte de sus ventas no es caja todavía.

**Inventarios.** Son los productos y materiales que la empresa tiene pendientes de vender o de consumir. Aquí la hoja no supone nada: el ratio queda plano en el 14,5 % de las ventas los cinco años, así que el almacén crece en dinero solo porque crecen las ventas.

**Gastos pagados por anticipado.** Son pagos ya hechos por servicios que se recibirán más adelante. El ratio baja 0,25 puntos por año, del 3,8 % de 2025 al 2,5 % en 2030E: la partida incluso baja en dinero mientras las ventas suben, porque el supuesto de eficiencia manda sobre el crecimiento.

**Cuentas por pagar.** Es el dinero que la empresa debe a proveedores por compras ya recibidas. El ratio queda plano en el 10,4 % de las ventas: la empresa sigue financiándose con sus proveedores en la misma proporción.

**Gastos devengados e ingresos diferidos.** Agrupa dos cosas que la fuente presenta juntas: gastos ya incurridos y todavía pendientes de pago, e ingresos ya cobrados de clientes a cambio de productos o servicios aún por entregar. El ratio baja del 18,5 % de 2025 al 15,7 % en 2030E, con pasos de −0,45 puntos el primer año y de −0,60 después. En dinero la partida queda casi plana pese a que las ventas crecen en torno a un quinto: la empresa amortigua con menos pasivo devengado por cada euro vendido.

!!! example "Ejemplo"
    Una empresa ficticia vende 100 millones y debe 10 a sus proveedores: su ratio de cuentas por pagar es el 10 %. Si al año siguiente vende 120 y el ratio se mantiene, debe 12 millones. Si además sube el ratio dos puntos, hasta el 12 %, debe 14,4: esos 2,4 millones extra son financiación de proveedores que la hoja está suponiendo en voz alta, no un regalo escondido.

| Partida | Ratio sobre ventas, 2025 | Supuesto de la hoja | Ratio en 2030E |
|---|---|---|---|
| Cuentas por cobrar | 10,7 % | +0,30 puntos por año | 12,2 % |
| Inventarios | 14,5 % | Plano | 14,5 % |
| Gastos pagados por anticipado | 3,8 % | −0,25 puntos por año | 2,5 % |
| Cuentas por pagar | 10,4 % | Plano | 10,4 % |
| Gastos devengados e ingresos diferidos | 18,5 % | −0,45 y luego −0,60 puntos por año | 15,7 % |

### 4. Capital de trabajo circulante neto y su cambio

Con las cinco partidas en su sitio, la hoja construye su pieza central:

El **capital de trabajo circulante neto** es cuentas por cobrar más inventarios y gastos pagados por anticipado, menos cuentas por pagar y menos gastos devengados e ingresos diferidos. Es una versión estrecha del capital de trabajo de la temporada 1 —que era activo corriente menos pasivo corriente—: aquí quedan fuera la caja, la deuda financiera y todo lo no corriente, porque esas filas todavía no están proyectadas.

En la hoja de la clase el resultado empieza casi a cero en 2025, pasa a unos 68 millones en 2026E y llega a unos 528 en 2030E, del 0,0 % al 3,1 % de las ventas. La empresa necesita cada vez más dinero atrapado en su operativa diaria para sostener las mismas ventas.

La segunda pieza es la diferencia año a año:

El **cambio en el capital de trabajo** es el capital de trabajo circulante neto de este año menos el del año anterior. La hoja lo calcula fila a fila: unos +71 millones en 2026E y entre +99 y +132 en los años siguientes.

La regla de signo es la que manda en la sección siguiente: si el circulante crece, la empresa ha puesto más dinero del que ha recuperado, así que ese aumento **consume caja**. Si bajara, liberaría caja. Por eso en el flujo de operaciones la línea entra con el signo contrario al cambio.

!!! example "Ejemplo"
    Una empresa ficticia cierra el año con un circulante neto de 300 millones y el siguiente con 420. El cambio es +120: ha metido 120 millones más en cobrar tarde, almacén y pagos anticipados de lo que ha sacado pagando más tarde a proveedores. En su flujo de operaciones esa línea aparecerá como −120, porque ese dinero está en el balance y no en la cuenta corriente.

### 5. Arrendamientos y lo que no se proyecta todavía

Los **arrendamientos totales** se proyectan aparte y con el mismo método: el pasivo por arrendamiento —la obligación de pagar cuotas futuras por usar un activo alquilado— queda plano en el 15,0 % de las ventas, así que sube de unos 2.123 millones en 2026E a unos 2.572 en 2030E solo por el crecimiento de las ventas.

Lo demás, hoy, sigue en blanco, y conviene leer la hoja sabiendo qué fila es cada hueco:

- **Caja y equivalentes:** sin importe proyectado. Por tanto, cualquier deuda neta de los años E sale incompleta.
- **Deuda financiera total:** sin importe proyectado. La fila de deuda total suma entonces solo los arrendamientos, y el ratio de deuda neta sobre EBITDA de los años E —en torno a 0,9× bajando a 0,7×— no es un desapalancamiento: es el hueco disfrazado de ratio.
- **Patrimonio neto:** sin importe proyectado. Por eso el valor en libros por acción sale a cero y los retornos sobre el capital de los años E dan error de división por cero en la hoja de la clase.

La lectura correcta no es «la empresa se desendeuda y su patrimonio desaparece». Es: «estas tres filas se cierran en el capítulo 5, y hasta entonces ningún ratio que las use tiene valor en los años E».

!!! example "Ejemplo"
    Una empresa ficticia muestra en 2030E una deuda total de 2.572 millones que coincide al céntimo con sus arrendamientos. La igualdad exacta es la pista: la deuda financiera está en blanco y la suma solo recoge lo que sí está proyectado. Quien cite ese 2.572 como deuda total estará citando un hueco.

### 6. Flujo de caja de operaciones: el método indirecto, enlazado

El **estado de flujos de efectivo** ya lo conoces de la temporada 1. Hoy se proyecta solo su primer bloque, el flujo de caja operativo, y se proyecta por el **método indirecto**: partir del beneficio neto y ajustarlo hasta la caja. La hoja lo monta enlazando celdas, nunca copiando importes:

1. **Beneficio neto enlazado.** Sale de la cuenta del capítulo 3, todavía provisional porque no contiene intereses: unos 621 millones en 2026E y unos 1.663 en 2030E, con la tasa impositiva normalizada del 22 % ya aplicada.
2. **Compensación en opciones sobre acciones.** Es el mismo importe que la hoja ya proyectó como gasto en el bloque de otros gastos de la cuenta —unos 300 millones en 2026E y 364 en 2030E, con el peso del 2,1 % de las ventas—. Al no salir caja por esa fila, se suma de vuelta. Enlazarla, no teclearla, garantiza que cuenta y caja cuentan lo mismo.
3. **Otras actividades operativas.** Una fila residual del histórico, en negativo. La hoja arranca con el promedio de 2019-2025, unos −220 millones en 2026E, y la mantiene en importes parecidos y algo mayores después, hasta unos −259 en 2030E. Es proyección en cifra absoluta: nadie la ata a las ventas porque su historia no tiene un ratio estable que la sostenga.
4. **Cambios en el capital de trabajo.** Entran con el signo contrario al cambio calculado en el balance: −71 millones en 2026E y entre −99 y −132 después. El circulante crece cada año, así que cada año resta caja.

La suma de esas cuatro líneas da el flujo de caja de operaciones: unos 630 millones en 2026E y unos 1.636 en 2030E. La hoja calcula además el flujo de operaciones sin cambios en el circulante —unos 701 y 1.768 millones en los mismos años—, que sirve para ver el motor de caja antes de que el almacén y los cobros se queden su parte.

Y ahora la cautela que la propia hoja obliga a escribir: las filas de ajustes sin caja del histórico —la depreciación y amortización total entre ellas— llegan **sin importe proyectado** en los años E en el Excel descargado de esta clase. El total de operaciones de esos años suma, por tanto, solo las cuatro líneas de arriba: es un paso intermedio correcto como procedimiento, pero no un flujo cerrado. El capítulo 5 lo completa al cerrar los tres estados.

!!! example "Ejemplo"
    Una empresa ficticia declara un beneficio neto de 500 millones, suma 80 de compensación en opciones, resta 30 de otras actividades operativas y 120 por el crecimiento de su circulante. Su flujo de operaciones es 500 + 80 − 30 − 120 = 430 millones. Si además decides añadir una depreciación de 150 que la hoja todavía no tiene proyectada, el flujo pasaría a 580: la diferencia es justo el tamaño del hueco que queda por cerrar.

### 7. Chequeos al cerrar el balance y el flujo

Antes de pasar al capítulo 5, la hoja pasa ocho controles. Todos se hacen leyendo la hoja y con lápiz, sin estadística:

1. **Cada partida reproduce su ratio supuesto.** Partida entre ventas debe dar el porcentaje escrito en las columnas E, al céntimo. Si no da, alguien ha tecleado una cifra.
2. **El circulante suma con los signos correctos.** Cobrar, inventarios y anticipados suman; pagar y devengados restan. Un signo cambiado en una fila mueve el neto sin que ninguna otra fila proteste.
3. **El cambio cuadra con los dos años.** Cambio de este año menos cambio del anterior debe reconstruir la diferencia entre los dos niveles de circulante neto.
4. **El porcentaje sobre ventas cuadra.** Circulante neto entre ventas debe dar el mismo porcentaje que la fila de ratio del bloque.
5. **La línea de caja lleva el signo contrario.** Un aumento del circulante en el balance debe aparecer en negativo en el flujo de operaciones, y al revés.
6. **Las opciones coinciden en los dos estados.** El importe sumado en el flujo debe ser el mismo que el gasto proyectado en el bloque de otros gastos de la cuenta.
7. **El neto es el ya chequeado.** El beneficio neto que entra en el flujo debe salir de la cuenta del capítulo 3, con su tasa normalizada y sin intereses todavía. Si cambia, alguien ha tocado la cuenta anterior.
8. **Los huecos siguen siendo huecos.** Caja, deuda financiera y patrimonio en blanco y rotulados; ningún ratio de los años E que los use se cita como resultado, y ningún error de división por cero se «arregla» tecleando un cero.

!!! example "Ejemplo"
    Una empresa ficticia vende 200 millones, cobra con un ratio del 11 % y debe a proveedores el 10 %. Sus cuentas por cobrar son 22 millones y las de pagar, 20. Si su fila de circulante neto no recoge esa resta de 2 millones entre ambas, el control 2 lo encuentra antes de que el error llegue al flujo de caja.

## El ejemplo del curso

!!! example "El caso de la lección"
    La lección continúa la hoja de Estée Lauder de los capítulos 2 y 3, en millones de dólares, y le añade dos pestañas de partida con el balance y el flujo históricos de donde salen los ratios. Con las ventas ya proyectadas —unos 14.149 millones en 2026E y unos 17.137 en 2030E—, las cuentas por cobrar se proyectan subiendo 0,30 puntos por año, del 10,7 % al 12,2 % de las ventas, de unos 1.554 a unos 2.087 millones; los inventarios quedan planos en el 14,5 %, de unos 2.048 a unos 2.481, y las cuentas por pagar planas en el 10,4 %, de unos 1.479 a unos 1.791. Los gastos pagados por anticipado bajan 0,25 puntos por año, del 3,8 % al 2,5 %, y caen en dinero de unos 544 millones en 2025 a unos 437 en 2030E pese al crecimiento de las ventas, mientras los gastos devengados e ingresos diferidos bajan del 18,5 % al 15,7 % con pasos de −0,45 y luego −0,60 puntos y quedan casi planos, de unos 2.558 a unos 2.686 millones. Con esa escalera, el capital de trabajo circulante neto pasa de −3 millones en 2025 a unos 68 en 2026E y unos 528 en 2030E, y su cambio anual consume entre unos 71 y unos 132 millones de caja cada año. Los arrendamientos totales quedan planos en el 15,0 % de las ventas, de unos 2.123 a unos 2.572 millones, mientras la caja, la deuda financiera y el patrimonio siguen en blanco en los años E, con sus ratios en hueco o en error de división. En el flujo de operaciones por el método indirecto, el beneficio neto provisional de la cuenta —de unos 621 a unos 1.663 millones— se enlaza con la compensación en opciones sumada de vuelta, de unos 300 a unos 364, otras actividades operativas en negativo, de unos −220 a unos −259, y el cambio del circulante restando: el resultado es un flujo de caja de operaciones de unos 630 millones en 2026E y unos 1.636 en 2030E, todavía sin los ajustes sin caja proyectados, que el capítulo 5 completará. La enseñanza no es la cifra de una empresa concreta: es que cada partida del balance se proyecta con un ratio escrito y defendible, que el crecimiento del circulante se paga con caja aunque haya beneficio, y que un hueco rotulado vale más que un cero disfrazado de proyección.

## Errores típicos de principiante

- **Leer las filas en blanco como cero** → se comete porque la fórmula suma igual y la celda «parece» un cero → evítalo rotulando cada hueco como pendiente y no citando ningún ratio de los años E que lo use.
- **Sumar también las cuentas por pagar en el circulante** → se comete porque las cinco partidas «parecen» una lista de sumas → evítalo escribiendo la fórmula con sus signos: lo que la empresa espera cobrar suma y lo que debe resta.
- **Poner el cambio del circulante con el signo del balance** → se comete porque el número «ya está calculado» y se copia tal cual → evítalo recordando la regla: si el circulante crece, la caja baja, y la línea del flujo entra restando.
- **Confundir el circulante neto con el capital de trabajo de la temporada 1** → se comete porque los nombres se parecen → evítalo anotando qué deja fuera esta versión estrecha: caja, deuda financiera y todo lo no corriente.
- **Mover un ratio sin escribir el ajuste** → se comete porque teclear el nuevo porcentaje parece suficiente → evítalo dejando el paso anotado en puntos porcentuales, como los +0,30 anuales de las cuentas por cobrar.
- **Presentar el flujo de operaciones de los años E como cerrado** → se comete porque la suma «ya llega hasta el total» → evítalo comprobando qué filas del bloque tienen importe proyectado; sin los ajustes sin caja, el total es un paso intermedio.
- **Citar la caída de la deuda neta de los años E** → se comete porque el ratio baja y «queda bien» → evítalo mirando sus dos componentes: con la deuda financiera y la caja en blanco, ese ratio solo mide los arrendamientos.
- **Teclear importes en el flujo en vez de enlazar celdas** → se comete porque copiar el número es más rápido → evítalo enlazando el neto, las opciones y el cambio del circulante, para que un cambio en un estado se vea en los otros.

## Tarea práctica

La tarea que propone la propia lección en la página del capítulo es replicarla desde cero: reproducir el Excel enseñado en la clase, solo hasta el punto alcanzado hoy, es decir, toda la cuenta de pérdidas y ganancias excepto el cargo de intereses, más el balance y el flujo de caja de operaciones. Esta es su versión ordenada, para hacerla mientras vuelves a ver la clase:

1. **Abre tu hoja del capítulo 3** con la cuenta cerrada excepto intereses. No toques el histórico crudo.
2. **Carga el histórico del balance y del flujo** en pestañas separadas y calcula los ratios de cada partida del circulante sobre las ventas.
3. **Escribe los supuestos de cada ratio** en las columnas E, con su ajuste en puntos anotado al lado: cuáles quedan planos, cuáles suben y cuáles bajan, y por qué.
4. **Proyecta las cinco partidas y los arrendamientos** multiplicando las ventas de cada año por su ratio supuesto, sin teclear importes sueltos.
5. **Suma el capital de trabajo circulante neto**, su porcentaje sobre ventas y su cambio año a año, y comprueba la regla de signo con un año a mano.
6. **Deja caja, deuda financiera y patrimonio en blanco y rotulados** como pendientes del capítulo 5.
7. **Monta el flujo de operaciones por el método indirecto**, enlazando el beneficio neto, las opciones, otras actividades operativas y el cambio del circulante con el signo contrario.
8. **Calcula el flujo sin cambios en el circulante** como lectura auxiliar, y anota qué ajustes sin caja quedan sin proyectar en tu hoja.
9. **Pasa los ocho chequeos de la sección 7** y anota cualquier ratio que dé error y por qué.

El entregable no es un balance bonito. Es un balance en el que cada partida puede leerse en voz alta: con qué ratio se proyectó, con qué supuesto, y qué dato futuro obligaría a rehacerlo.

## Autoevaluación

1. Una empresa tiene unas cuentas por cobrar de 1.554 millones, unos inventarios de 2.048 y unos gastos pagados por anticipado de 502. Debe 1.479 a proveedores y tiene 2.558 en gastos devengados e ingresos diferidos. ¿Cuál es su capital de trabajo circulante neto?

??? respuesta "Respuesta"
    1.554 + 2.048 + 502 − 1.479 − 2.558 = 67 millones, en línea con los unos 68 de la hoja de la lección para 2026E.

2. El circulante neto de una empresa pasa de 300 a 420 millones en un año. ¿Qué signo lleva su cambio en el flujo de operaciones y por qué?

??? respuesta "Respuesta"
    El cambio es +120 en el balance y entra como −120 en el flujo: la empresa ha atrapado 120 millones más en su operativa diaria, así que ese dinero ha salido de la caja aunque la cuenta declare beneficio.

3. Unas ventas de 14.149 millones se proyectan con un ratio de cuentas por cobrar del 11,0 %. ¿Cuánto es la partida, y cuánto sería si subes el ratio 0,30 puntos?

??? respuesta "Respuesta"
    Con el 11,0 % son 14.149 × 0,11 = 1.556 millones. Al subir 0,30 puntos, hasta el 11,3 %, son unos 1.599 millones: el supuesto completo vive en esos 0,30 puntos escritos.

4. En los años E, la deuda total de la hoja de la lección coincide con los arrendamientos y la deuda neta sobre EBITDA baja a unas 0,7×. ¿Por qué no debes citar esa mejora?

??? respuesta "Respuesta"
    Porque la deuda financiera y la caja están en blanco en los años E: la suma solo recoge los arrendamientos proyectados. El ratio no mide desapalancamiento, mide un hueco pendiente del capítulo 5.

5. El flujo de operaciones proyectado suma el beneficio neto, las opciones, otras actividades operativas y el cambio del circulante, pero las filas de ajustes sin caja no tienen importe en los años E. ¿Qué significa eso para tu lectura del total?

??? respuesta "Respuesta"
    Que el total es un paso intermedio del método indirecto, no un flujo cerrado: falta sumar los ajustes sin caja proyectados, empezando por la depreciación y amortización, que el capítulo 5 completará al cerrar los tres estados.

## Glosario de este capítulo

| Término | Definición simple | Ejemplo |
|---|---|---|
| Cuentas por cobrar | Dinero que los clientes todavía deben a la empresa por ventas ya hechas. | Unos 1.554 millones en 2026E, subiendo al 12,2 % de las ventas en 2030E. |
| Inventarios | Productos y materiales que la empresa tiene pendientes de vender o de consumir. | Planos en el 14,5 % de las ventas, de unos 2.048 a unos 2.481 millones. |
| Gastos pagados por anticipado | Pagos ya hechos por servicios que se recibirán más adelante. | Bajan de 544 millones en 2025 a unos 437 en 2030E pese a crecer las ventas. |
| Cuentas por pagar | Dinero que la empresa debe a proveedores por compras ya recibidas. | Planas en el 10,4 % de las ventas en la proyección. |
| Gastos devengados e ingresos diferidos | Gastos ya incurridos pendientes de pago e ingresos cobrados antes de entregar el producto o servicio. | Del 18,5 % al 15,7 % de las ventas, casi planos en dinero. |
| Capital de trabajo circulante neto | Cuentas por cobrar más inventarios y gastos pagados por anticipado menos cuentas por pagar y gastos devengados e ingresos diferidos. | De −3 millones en 2025 a unos 528 en 2030E. |
| Cambio en el capital de trabajo | Diferencia entre el capital de trabajo circulante neto de este año y el del año anterior. | Unos +71 millones en 2026E: consume caja en el flujo de operaciones. |
| Ventas | Dinero que una empresa obtiene por vender sus productos o servicios en un periodo. | El denominador de todos los ratios del balance en esta hoja. |
| Proyección por porcentaje de ventas | Método que proyecta una partida aplicando un porcentaje supuesto de las ventas de cada año. | Las cinco partidas del circulante y los arrendamientos. |
| Punto porcentual | Diferencia aritmética entre dos porcentajes: pasar del 26 % al 25,75 % son −0,25 puntos. | Las cuentas por cobrar suben 0,30 puntos por año. |
| Balance de situación | Foto en una fecha de lo que la empresa tiene, debe y ha puesto de sus accionistas. | Su bloque operativo se proyecta hoy; caja, deuda y patrimonio quedan pendientes. |
| Capital de trabajo | Activo corriente menos pasivo corriente. | La versión ancha de la temporada 1, distinta del circulante neto de esta hoja. |
| Pasivo por arrendamiento | Obligación de pagar cuotas futuras por usar un activo alquilado. | Plano en el 15,0 % de las ventas, de unos 2.123 a unos 2.572 millones. |
| Estado de flujos de efectivo | Estado que muestra en un periodo el efectivo generado y gastado, separado en operaciones, inversión y financiación. | Hoy se proyecta solo su bloque de operaciones. |
| Flujo de caja operativo | Efectivo que genera o consume la actividad principal tras cobros y pagos del negocio. | Unos 630 millones en 2026E y unos 1.636 en 2030E, paso intermedio. |
| Método indirecto | Forma de calcular el flujo operativo partiendo del beneficio neto y ajustando partidas sin caja y cambios del circulante. | Neto, más opciones, menos otras actividades y menos el crecimiento del circulante. |
| Depreciación y amortización | Reparto contable del coste de activos físicos e intangibles a lo largo de su vida útil. | Su ajuste en el flujo queda sin importe proyectado en los años E de esta hoja. |
| Beneficio neto | Lo que queda tras intereses, impuestos y resultados extraordinarios. | Provisional en esta hoja, porque la cuenta todavía no tiene intereses. |

## Conexiones con otros capítulos

- Viene de: [T3 cap. 2 — Modelización I](02-modelizacion-i.md) — reutilizas las ventas proyectadas por segmento, que son el denominador de todos los ratios del balance de hoy.
- Viene de: [T3 cap. 3 — Modelización II](03-modelizacion-ii.md) — reutilizas la cuenta ya cerrada excepto intereses: el beneficio neto que entra en el flujo, el EBIT ajustado, la tasa impositiva normalizada del 22 % y las opciones proyectadas como porcentaje de ventas.
- Viene de: [T1 cap. 6 — Exploradores del balance](../temporada-1/06-exploradores-del-balance.md) — reutilizas el balance histórico, el capital de trabajo y el pasivo por arrendamiento para construir sus versiones proyectadas.
- Viene de: [T1 cap. 7 — Flujos de efectivo](../temporada-1/07-flujos-de-efectivo.md) — reutilizas el estado de flujos de efectivo y el método indirecto para montar el bloque de operaciones.
- Esto se usará en: [T3 cap. 5 — Modelización IV](05-modelizacion-iv.md) — el modelo de los tres estados se cierra rellenando caja, deuda y patrimonio, trayendo los intereses y completando los ajustes del flujo.
- Esto se usará en: [T3 cap. 6 — Valoración por DFC](06-valoracion-por-dfc.md) — los flujos proyectados de este modelo cerrado son los que luego se descuentan para valorar la empresa.

## Fuentes

- Página del capítulo: https://www.capitalfaktoryresearch.com/el-origen-del-inversor/t3-captulo-4-modelizacin-de-empresas-iii (comprobada el 2026-12-11, devuelve 200).
- Vídeo: https://www.youtube.com/watch?v=Y2Y_83RkXzE («T.3. CLASE 4 - "MODELIZACIÓN DE EMPRESAS III"», canal Capital Faktory Research - CFR; comprobado el 2026-12-11).
- Material descargable del curso:
  - Excel de la clase: https://docs.google.com/spreadsheets/d/1bZ3HvzyarZGM2xcRdcy8wU_WAFnbZ9aXAHJHdaa8TpY/export?format=xlsx (comprobado el 2026-12-11, devuelve 200 tras la redirección habitual de Google; es la hoja cuyas cifras resume el ejemplo de este capítulo).
  - Diapositivas: ninguna. La página del capítulo indica que esta clase no tiene diapositivas asignadas.
  - Ejercicios propuestos: replicar desde cero el Excel de la clase solo hasta el punto alcanzado hoy, es decir, toda la cuenta de pérdidas y ganancias excepto el cargo de intereses más balance y flujo de caja de operaciones, según la propia página del capítulo.
