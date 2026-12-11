# T3 · Capítulo 5: Modelización de Empresas IV

> Temporada 3 — La tesis de inversión · Fuente: [página del capítulo](https://www.capitalfaktoryresearch.com/el-origen-del-inversor/t3-captulo-5-modelizacin-de-empresas-iv) · [Vídeo](https://www.youtube.com/watch?v=0ubOk8cwS0o)

<div class="video-embed">
<iframe src="https://www.youtube.com/embed/0ubOk8cwS0o" title="Vídeo de la lección en YouTube" loading="lazy" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
</div>

## Qué vas a aprender

- A llevar los intereses a la cuenta de resultados, calculados desde la deuda financiera y desde la caja del año anterior.
- A cerrar el flujo de caja completo: operaciones, inversión y financiación, enlazando cada bloque con su estado de origen.
- A hacer de la caja final un saldo que sale de los flujos y vuelve al balance, y de la deuda y el patrimonio saldos que ruedan año a año.
- A calcular el flujo de caja libre para el accionista (FCFE) del modelo ya cerrado.
- A leer la asignación de capital supuesta en la financiación: reembolso de deuda, dividendos, recompras y caja que se acumula.

## Antes de empezar

- Prerrequisito: [cuenta de resultados](../temporada-1/03-el-lenguaje-del-beneficio.md) — Estado que muestra ventas, gastos y beneficio de un periodo, de arriba abajo.
- Prerrequisito: [balance de situación](../temporada-1/06-exploradores-del-balance.md) — Foto en una fecha de lo que la empresa tiene, debe y ha puesto de sus accionistas.
- Prerrequisito: [patrimonio neto](../temporada-1/05-indicadores-de-calidad.md) — Fondos propios de los accionistas; lo que queda tras pagar todas las deudas.
- Prerrequisito: [deuda neta](../temporada-1/05-indicadores-de-calidad.md) — Deuda financiera con coste menos la caja disponible.
- Prerrequisito: [estado de flujos de efectivo](../temporada-1/07-flujos-de-efectivo.md) — Estado que muestra en un periodo el efectivo generado y gastado, separado en operaciones, inversión y financiación.
- Prerrequisito: [flujo de caja operativo](../temporada-1/07-flujos-de-efectivo.md) — Efectivo que genera o consume la actividad principal tras cobros y pagos del negocio.
- Prerrequisito: [capex](../temporada-1/07-flujos-de-efectivo.md) — Dinero gastado en comprar, ampliar o mantener activos a largo plazo.
- Prerrequisito: [modelización de empresas](02-modelizacion-i.md) — Traducción de las hipótesis de la tesis a cifras futuras de ingresos, gastos y beneficios en una hoja de cálculo.
- Prerrequisito: [EBIT ajustado](03-modelizacion-ii.md) — EBIT sin el bloque de otros gastos separados como no habituales.
- Prerrequisito: [tasa impositiva normalizada](03-modelizacion-ii.md) — Tipo estable aplicado al beneficio antes de impuestos en lugar del tipo raro de un año concreto.
- Prerrequisito: [payout](03-modelizacion-ii.md) — Dividendos pagados divididos entre el beneficio neto.
- Prerrequisito: [capital de trabajo circulante neto](04-modelizacion-iii.md) — Cuentas por cobrar más inventarios y gastos pagados por anticipado menos cuentas por pagar y gastos devengados e ingresos diferidos.
- Prerrequisito: [cambio en el capital de trabajo](04-modelizacion-iii.md) — Diferencia entre el capital de trabajo circulante neto de este año y el del año anterior.
- Prerrequisito: [método indirecto](../temporada-1/07-flujos-de-efectivo.md) — Forma de calcular el flujo operativo partiendo del beneficio neto y ajustando partidas sin caja y cambios del circulante.

Estos conceptos se explican aquí por primera vez:

- modelo de tres estados enlazados
- asignación de capital
- coste real de la deuda
- movimiento neto de deuda financiera
- valor en libros por acción
- circularidad de intereses

Los capítulos 2 a 4 dejaron la cuenta sin intereses, el circulante proyectado y un flujo de operaciones provisional. Este capítulo rellena los tres huecos que quedaron rotulados —caja, deuda financiera y patrimonio— y trae los intereses a la cuenta, de modo que los tres estados se alimentan entre sí con fórmulas.

## Conceptos desde cero

### 1. El mapa completo: qué enlaza con qué

El **modelo de tres estados enlazados** es la cuenta de resultados, el balance y el estado de flujos de efectivo proyectados con fórmulas que se alimentan entre sí, sin huecos en caja, deuda ni patrimonio. «Enlazados» no es un adorno: significa que cambiar un supuesto en un estado mueve otro estado en la misma hoja, porque nadie ha copiado un número a mano entre bloques.

Las flechas que atan el modelo, en orden de lectura, son estas:

1. **Ventas → casi todo lo demás.** El circulante y los arrendamientos ya venían de las ventas (capítulo 4). Hoy se suman la depreciación total y el capex, también como porcentaje de las ventas.
2. **Deuda financiera → gasto por intereses → cuenta.** El saldo de deuda de cada año, multiplicado por su coste, entra en la cuenta y cambia el beneficio antes de impuestos.
3. **Caja del año anterior → ingreso por intereses → cuenta.** El rendimiento supuesto se aplica sobre la caja con la que empieza el año, no sobre la caja final que todavía no existe: así se evita la **circularidad de intereses**, el bucle en el que el interés depende de la caja, la caja depende del beneficio y el beneficio depende del interés.
4. **Beneficio neto final → flujo de operaciones y → patrimonio.** El mismo neto, ya con intereses e impuestos, es el punto de partida del método indirecto y la primera pieza del patrimonio del año siguiente.
5. **Cambios del balance → flujos.** El aumento del circulante resta caja en operaciones; el movimiento neto de deuda, los dividendos y las recompras van a financiación; el capex va a inversión.
6. **Flujos → caja del balance.** La variación neta de caja (operaciones más inversión más financiación) se suma a la caja inicial y ese saldo final es la caja del balance, y la caja inicial del año siguiente.
7. **Dividendos y acciones → financiación y → patrimonio.** El dividendo pagado sale por financiación y resta patrimonio en la misma hoja. Es el mismo dinero visto desde dos estados, no un gasto dos veces.

!!! warning "Corrección sobre el curso"
    Usar la caja del año anterior para el ingreso por intereses es la simplificación de la clase para romper el bucle sin cálculo circular. En un modelo completo, el interés se calcularía iterando sobre la caja del propio año (Excel lo permite con el cálculo circular activado) o sobre saldos medios de caja y deuda, y el resultado cambia un poco cuando la caja crece mucho dentro del año. Quédate con la idea del curso —el bucle existe y hay que romperlo de forma explícita—, pero no tomes la caja anterior como la única manera correcta de hacerlo.

!!! example "Ejemplo"
    Una empresa ficticia cambia en su hoja el supuesto de días de cobro. Suben las cuentas por cobrar en el balance, sube el cambio del circulante, baja el flujo de operaciones y baja la caja final del balance. Nadie ha tocado la caja a mano: ha llegado sola por la cadena de fórmulas.

Una precisión antes de seguir: «cerrar el balance» en esta lección significa cerrar los bloques que la hoja proyecta —caja, circulante, arrendamientos, deuda financiera y patrimonio—, no reconstruir cada partida no corriente del balance histórico. La hoja no proyecta, por ejemplo, un inmovilizado nuevo partida a partida: el capex entra como porcentaje de las ventas en el flujo de inversión.

### 2. Los intereses entran en la cuenta

Hasta hoy la cuenta llegaba al EBIT y el beneficio neto era provisional. Hoy aparecen dos filas nuevas, construidas desde el balance:

El **coste real de la deuda** es el gasto por intereses dividido entre la deuda financiera del periodo. Es un porcentaje histórico que la hoja calcula año a año y después supone para el futuro, igual que los demás ratios de los capítulos 3 y 4. En la hoja de la clase, el coste de 2025 anda por el 4,9 % de la deuda, y el supuesto baja dos pasos de 0,25 puntos hasta quedarse plano en torno al 4,1 %.

El gasto por intereses de cada año futuro es ese coste supuesto multiplicado por la deuda financiera de ese mismo año. Como la deuda proyectada baja (sección 4), el gasto baja aunque el porcentaje no se mueva: de unos 339 millones en 2026E a unos 197 en 2030E.

El ingreso por intereses se construye al revés: un rendimiento supuesto sobre la caja, aplicado a la caja del año anterior. El rendimiento histórico de 2025 es del 3,9 % sobre la caja, y el supuesto lo baja por pasos hasta el 3,2 %. Con una caja que se mantiene entre unos 2.921 y unos 3.745 millones, el ingreso queda entre unos 107 y unos 98 millones en los años proyectados.

!!! example "Ejemplo"
    Una empresa ficticia debe 1.000 millones al 5 % y guarda 200 millones al 3 %. Su gasto por intereses es 50 millones y su ingreso es 6, calculado sobre los 200 que ya tenía al empezar el año. Si la deuda baja a 800 millones con el mismo coste, el gasto pasa a 40 sin tocar el porcentaje.

Con intereses e impuestos, la cuenta queda por fin cerrada. La hoja aplica la tasa impositiva normalizada del 22 % sobre el beneficio antes de impuestos ya con intereses, y el beneficio neto deja de ser provisional: unos 440 millones en 2026E y unos 1.593 en 2030E, frente a los 621 y 1.663 provisionales del capítulo 4. La diferencia es, sobre todo, el gasto neto por intereses de cada año.

### 3. El flujo de caja de operaciones, completado

El método indirecto del capítulo 4 sumaba solo cuatro líneas porque los ajustes sin caja no tenían importe proyectado. Hoy se les suma la pieza principal:

- **Depreciación y amortización.** El reparto contable del coste de los activos a lo largo de su vida útil, ya proyectado como gasto en la cuenta. En el flujo se suma de vuelta, porque no sale caja por esa fila. La hoja lo proyecta como porcentaje de las ventas, plano en el ratio de 2025 (5,79 %): unos 819 millones en 2026E y unos 992 en 2030E.
- **Compensación en opciones sobre acciones.** El mismo gasto ya proyectado en la cuenta y enlazado desde allí, sumado de vuelta: unos 300 millones en 2026E.
- **Otras actividades operativas.** La fila en negativo que ya venía del capítulo 4, enlazada tal cual.
- **Cambios en el capital de trabajo.** El cambio del circulante neto con el signo contrario, enlazado desde el balance.

La suma da el flujo de caja de operaciones cerrado: unos 1.268 millones en 2026E y unos 2.558 en 2030E. La comparación con los 630 del capítulo 4 enseña la lección: el flujo provisional no estaba «mal», estaba incompleto; le faltaba sumar de vuelta un gasto sin caja y traer el beneficio neto ya con intereses.

!!! example "Ejemplo"
    Una empresa ficticia declara un beneficio neto de 440 millones, suma 819 de depreciación y 300 de opciones, resta 220 de otras actividades operativas y 71 por el crecimiento de su circulante. Su flujo de operaciones es 440 + 819 + 300 − 220 − 71 = 1.268 millones.

### 4. Inversión y financiación: la asignación de capital

El bloque de inversión se cierra con una sola línea proyectada: el capex como porcentaje de las ventas, plano en el ratio de 2025 (−4,20 %). Son unos −595 millones en 2026E y unos −720 en 2030E. Las demás filas de inversión históricas quedan sin importe en los años E: en esta hoja, inversión futura es capex, y nada más.

El bloque de financiación es donde la hoja escribe su **asignación de capital**: el reparto supuesto de la caja generada entre reembolsar deuda, pagar dividendos, recomprar acciones y acumular caja. Sus piezas son:

El **movimiento neto de deuda financiera** es la deuda emitida menos la deuda reembolsada en el año. La hoja no lo calcula desde un calendario de vencimientos visible: escribe el supuesto en cifra absoluta, año a año —0 en 2026E y reembolsos netos de 500, 700, 650 y 700 millones después—. Ese movimiento es la única llave del saldo de deuda: deuda de este año = deuda del año anterior más movimiento neto.

El dividendo pagado se enlaza desde la política de la cuenta: dividendo por acción (payout —bajando del 46 % supuesto en 2026E al 35 % en 2030E— aplicado sobre el beneficio ajustado por acción del año anterior, como hace la hoja) multiplicado por el número de acciones. En caja son unos −434 millones en 2026E y unos −607 en 2030E.

Las recompras son un supuesto en cifra absoluta (−300 millones al año, y −400 en los dos últimos), y la emisión de acciones se ata a la compensación en opciones: el 60 % supuesto de esa fila, unos +180 millones en 2026E. La fila neta de acciones (emisión más recompra) queda en unos −120 a unos −192 millones por año.

!!! example "Ejemplo"
    Una empresa ficticia debe 7.317 millones y supone un reembolso neto de 500. Su deuda pasa a 6.817 millones. Si además paga 434 de dividendos, recompra 300 y emite 180, su financiación neta es −500 − 434 − 300 + 180 = −554 millones: ese es el dinero que salió a los financiadores antes de mirar operaciones e inversión.

El flujo de financiación de la hoja va de unos −554 millones en 2026E a unos −1.488 en 2030E: cada año la empresa devuelve más a deuda y accionistas, y el crecimiento del flujo de operaciones es lo que permite pagarlo y aun así aumentar la caja.

### 5. La caja cierra el modelo y rueda el balance

Con los tres bloques en su sitio, la caja se calcula y no se supone:

1. **Variación neta de caja** = flujo de operaciones + flujo de inversión + flujo de financiación. En la hoja: unos +119 millones en 2026E y unos +349 en 2030E.
2. **Caja final** = caja inicial + variación. La caja inicial de 2026E es la caja real de 2025, y la de cada año siguiente es la caja final del anterior. El saldo final —unos 3.040 millones en 2026E y unos 3.745 en 2030E— se enlaza a la fila de efectivo del balance.
3. Esa caja final es también la base del ingreso por intereses del año siguiente (sección 2): el bucle queda abierto por arriba, sin círculo.

!!! example "Ejemplo"
    Una empresa ficticia empieza el año con 2.921 millones, genera 1.268 operando, gasta 595 en capex y devuelve 554 en financiación. Su variación es +119 y su caja final es 3.040. Al año siguiente, sus intereses se calculan sobre esos 3.040.

El resto del balance rueda con la misma lógica de saldos:

- **Deuda financiera total:** saldo anterior más movimiento neto del año. De 7.317 millones en 2025 a 4.767 en 2030E. Sumándole los arrendamientos del capítulo 4 sale la deuda total: de unos 9.440 a unos 7.339 millones.
- **Deuda neta:** deuda total menos caja. Incluidos los arrendamientos, baja de unos 6.400 millones en 2026E a unos 3.594 en 2030E, y su ratio sobre el EBITDA ajustado pasa de unas 2,66× a unas 0,99×. Ahora sí es desapalancamiento supuesto, no el hueco del capítulo 4, porque la deuda financiera y la caja ya tienen importe.
- **Patrimonio neto:** saldo anterior más beneficio neto para los accionistas, más dividendos pagados (que entran en negativo) más la fila neta de emisión y recompra de acciones. En 2026E: 3.865 + 440 − 434 − 120 = unos 3.751 millones; en 2030E llega a unos 6.066. El patrimonio cae el primer año porque el neto con intereses apenas cubre el dividendo y las recompras.

!!! example "Ejemplo"
    Una empresa ficticia cierra con un patrimonio de 1.000 millones, gana 200, paga 80 de dividendos y recompra, en neto, 40. Su patrimonio del año siguiente es 1.000 + 200 − 80 − 40 = 1.080. Cada sumando sale de otra hoja del mismo modelo: el neto de la cuenta y los 120 de financiación.

Dos ratios se vuelven legibles solo ahora, cuando el patrimonio ya no está en blanco. El **valor en libros por acción** es el patrimonio atribuido dividido entre el número de acciones: de unos 10,42 en 2026E a unos 16,85 en 2030E, con el número de acciones plano en la hoja. Y el capital empleado de la fila de la hoja —patrimonio más deuda financiera, sin restar caja— permite leer el ROCE ajustado (del 10,7 % al 18,1 %) y el ROE ajustado (del 27,5 % al 35,2 %) sobre capitales ya cerrados.

### 6. El FCFE sale del modelo cerrado

El **flujo de caja libre para el accionista (FCFE)** es el efectivo que queda para los accionistas tras inversión, intereses y movimientos netos de deuda. La hoja lo calcula por su vía directa, sin pasar por la caja: parte del EBIT ajustado, le suma el gasto y el ingreso por intereses y la provisión por impuestos ya proyectados, suma la depreciación y amortización, resta el capex y resta el aumento del circulante.

Así salen unos 1.374 millones en 2026E y unos 2.246 en 2030E. La hoja los compara con el beneficio neto ajustado: la conversión es del 131 % el primer año y baja al 113 %, porque la depreciación que se suma de vuelta supera con creces al capex y al circulante que restan.

Obsérvalo con cuidado: el FCFE de esta vía directa no tiene que cuadrar al céntimo con «flujo de operaciones menos capex más deuda neta» de la propia hoja, porque parte del EBIT ajustado y no del neto, y deja fuera filas como la compensación en opciones. Si en tu hoja ambas vías difieren, la diferencia debe poder explicarse fila a fila; si no puedes explicarla, tienes un error de enlace.

!!! example "Ejemplo"
    Una empresa ficticia parte de un EBIT ajustado de 1.577 millones, resta 339 de intereses y 124 de impuestos, suma 107 de ingreso financiero y 819 de depreciación, y resta 595 de capex y 71 de circulante. Su FCFE es 1.577 − 339 + 107 − 124 + 819 − 595 − 71 = 1.374 millones.

### 7. El procedimiento en Excel, paso a paso

Para replicarlo desde cero sobre tu hoja del capítulo 4, el orden que evita los nudos es este:

1. **Parte de la hoja del capítulo 4.** Cuenta sin intereses, circulante, arrendamientos y flujo de operaciones provisional ya están escritos y chequeados.
2. **Escribe primero el calendario de deuda.** Añade la fila de movimiento neto de deuda financiera en cifra absoluta, año a año, y el saldo de deuda como «saldo anterior más movimiento». Aunque lo expliques después, la fórmula del gasto por intereses necesita ese saldo, y al ser un supuesto independiente —no la caja— el modelo no entra en círculo.
3. **Calcula los tipos históricos.** Coste real de la deuda año a año (gasto entre deuda) e ingreso por intereses sobre la caja (ingreso entre caja del año). Son ratios como los de los capítulos anteriores.
4. **Escribe los supuestos de tipos** en las columnas E con el ajuste anotado en puntos: aquí, coste bajando 0,25 puntos dos años hasta el 4,1 %, y rendimiento de la caja bajando hasta el 3,2 %.
5. **Trae los intereses a la cuenta con fórmulas.** Gasto = deuda financiera del año × coste supuesto (con su signo). Ingreso = caja del año anterior × rendimiento supuesto. La caja anterior es la decisión que rompe la circularidad: escríbela así y anótalo.
6. **Cierra la cuenta.** Beneficio antes de impuestos ya con intereses, provisión con la tasa normalizada del 22 % y beneficio neto final. Ese neto sustituye al provisional en todo lo que sigue.
7. **Completa operaciones.** Enlaza el neto final, la depreciación total como porcentaje de ventas, la compensación en opciones desde la cuenta, las otras actividades operativas ya proyectadas y el cambio del circulante con el signo contrario. Suma el flujo de operaciones.
8. **Cierra inversión.** Capex como porcentaje plano de las ventas y flujo de inversión igual a esa fila en los años E, dejando el resto de filas históricas sin importe y rotuladas.
9. **Monta financiación desde la cuenta y el calendario.** Movimiento neto de deuda desde el paso 2; dividendo pagado = dividendo por acción × acciones, con el dividendo por acción saliendo del payout supuesto sobre el beneficio ajustado; emisión de acciones como porcentaje supuesto de la compensación en opciones; recompras en cifra absoluta. Suma el flujo de financiación.
10. **Cierra la caja.** Variación = operaciones + inversión + financiación. Caja final = caja inicial + variación. Enlaza la caja final a la fila de efectivo del balance y la caja inicial de cada año a la caja final del anterior.
11. **Rueda deuda y patrimonio.** Deuda total = deuda financiera + arrendamientos del capítulo 4; deuda neta = deuda total − caja. Patrimonio = patrimonio anterior + neto + dividendos pagados + emisión/recompra neta. Calcula valor en libros por acción y los retornos ajustados sobre los capitales ya cerrados.
12. **Calcula el FCFE por la vía directa** de la sección 6 y su conversión sobre el beneficio neto ajustado. Después pasa los chequeos de la sección 8.

### 8. Chequeos al cerrar el modelo

1. **La caja cuadra de punta a punta.** Caja final del flujo = efectivo del balance de ese año, y caja inicial del año siguiente = caja final del anterior. Tres sitios, un solo número.
2. **La deuda rueda con el flujo.** Saldo de este año menos saldo del anterior debe ser igual al movimiento neto que aparece en financiación, con el mismo signo.
3. **El patrimonio rueda con la cuenta y la financiación.** Patrimonio anterior más neto más dividendos y acciones netas (ambos ya con signo) debe dar el patrimonio del balance.
4. **El neto es el final, no el provisional.** El que entra en el flujo de operaciones y en el patrimonio es el de la cuenta ya con intereses; si vuelve el de 621 millones del capítulo 4, alguien ha enlazado la celda antigua.
5. **El ingreso por intereses usa la caja anterior.** Compruébalo en 2026E: 2.921 × 3,65 % ≈ 107. Si tu fórmula usa la caja final, tienes un círculo escondido.
6. **El gasto por intereses usa la deuda de su año.** 7.317 × 4,63 % ≈ 339 en 2026E. Cambiar el calendario de deuda debe mover el gasto sin tocar ninguna otra fila.
7. **Dividendos y recompras no se restan dos veces en el mismo estado.** Salen una vez por financiación y otra vez —el mismo importe— en el rodaje del patrimonio. Si tu patrimonio baja el doble, has mezclado los dos estados en una sola suma.
8. **Ningún ratio de los años E depende de un hueco.** Caja, deuda y patrimonio ya tienen importe; si algún retorno sigue dando división por cero, el hueco se ha movido a otra fila.

!!! example "Ejemplo"
    Una empresa ficticia revisa su hoja y encuentra que la caja final de 2026E es 3.040, pero su balance muestra 2.921. El control 1 lo caza en un minuto: la fila de efectivo del balance sigue enlazada a la caja inicial en vez de a la final. Sin ese control, el error se habría llevado también el ingreso por intereses de 2027E.

## El ejemplo del curso

!!! example "El caso de la lección"
    La lección cierra la hoja de Estée Lauder de los capítulos 2 a 4, en millones de dólares, con las ventas ya proyectadas —unos 14.149 en 2026E y unos 17.137 en 2030E— y rellena los tres huecos que el capítulo 4 dejó en blanco. El coste real de la deuda parte del 4,9 % histórico de 2025 y el supuesto lo baja hasta el 4,1 %, de modo que el gasto por intereses cae de unos 339 millones en 2026E a unos 197 en 2030E mientras la deuda financiera se reduce; el ingreso por intereses, al 3,2 % sobre la caja anterior, se mantiene cerca de los 100 millones. Con esos intereses dentro, el beneficio antes de impuestos de 2026E es de unos 564 millones, la tasa normalizada del 22 % deja un neto final de unos 440 —frente a los 621 provisionales del capítulo anterior— y el neto de 2030E llega a unos 1.593. En operaciones se suma por fin la depreciación total, plana en el 5,79 % de las ventas (de unos 819 a unos 992 millones), y el flujo de operaciones cerrado salta a unos 1.268 millones en 2026E y unos 2.558 en 2030E. La inversión es solo capex, plano en el −4,20 % de las ventas: de unos −595 a unos −720. La financiación escribe la asignación de capital: reembolso neto de deuda de 0 millones el primer año y de 500, 700, 650 y 700 los siguientes, dividendos pagados de unos −434 a unos −607 con el payout bajando del 46 % al 35 % del beneficio ajustado, recompras de −300 y luego −400, y emisión de acciones del 60 % de la compensación en opciones. La variación de caja resultante es de unos +119 millones en 2026E y la caja final sube de 2.921 millones en 2025 a unos 3.745 en 2030E, alimentando el balance y el ingreso por intereses del año siguiente. La deuda financiera rueda de 7.317 a 4.767 millones, la deuda neta con arrendamientos baja de unos 6.400 a unos 3.594 (de 2,66× a 0,99× el EBITDA ajustado), y el patrimonio, tras caer a unos 3.751 en 2026E porque el neto apenas cubre dividendo y recompra, se recupera hasta unos 6.066 en 2030E, con un valor en libros por acción de 10,42 a 16,85 y un ROE ajustado del 27,5 % al 35,2 %. El FCFE calculado por la vía directa va de unos 1.374 a unos 2.246 millones, con una conversión sobre el beneficio ajustado del 131 % al 113 %. La enseñanza no es la cifra de una empresa: es que un modelo solo está cerrado cuando la caja se calcula en vez de suponerse, la deuda y el patrimonio ruedan con fórmulas, y cada supuesto que mueve dinero está escrito en una fila con nombre.

## Errores típicos de principiante

- **Copiar el neto provisional del capítulo 4** → se comete porque la celda «ya estaba enlazada» → evítalo enlazando cuenta, flujo y patrimonio al neto final ya con intereses, y comprobando que el de 2026E es 440, no 621.
- **Calcular el ingreso por intereses sobre la caja final** → se comete porque la fila de caja «está ahí» en el mismo año → evítalo usando la caja del año anterior, que es la decisión que rompe la circularidad.
- **Hacer de la deuda un tapón de la caja** → se comete porque «la deuda es lo que falta» parece cerrar el balance → evítalo suponiendo el movimiento neto de deuda en cifra absoluta y dejando que la caja sea el saldo calculado; si la deuda fuera el tapón, los intereses entrarían en círculo.
- **Restar dividendos y recompras dos veces en el patrimonio** → se comete porque aparecen en financiación y parecen «otro gasto» → evítalo recordando que financiación y patrimonio son dos lecturas del mismo dinero: una en el flujo y otra en el rodaje del saldo.
- **Presentar el FCFE directo como si cuadrara con caja** → se comete porque se llama «flujo» a las dos vías → evítalo reconciliando fila a fila: la vía directa parte del EBIT ajustado y excluye filas que el flujo de operaciones incluye.
- **Leer la mejora del ROE como mérito del negocio sin mirar el patrimonio** → se comete porque el ratio sube «solo» → evítalo mirando el nivel del denominador: en 2026E el ROE ajustado sube en parte porque el patrimonio cae, no solo porque el beneficio crezca.
- **Teclear importes entre bloques en vez de enlazar celdas** → se comete porque copiar el número es rápido → evítalo con la regla de la casa: entre estados solo pasan fórmulas, nunca cifras escritas a mano.
- **Confundir el capital empleado de la hoja con deuda neta** → se comete porque las dos filas «van de deuda» → evítalo anotando qué suma cada una: la fila de capital empleado suma patrimonio más deuda financiera, sin restar caja.

## Tarea práctica

La tarea que propone la propia lección en la página del capítulo es **completar toda la modelización completa de Estée Lauder, desde cero**. Esta es su versión ordenada, para hacerla mientras vuelves a ver la clase:

1. **Abre tu hoja del capítulo 4** con la cuenta sin intereses y el flujo de operaciones provisional. No rehagas los capítulos anteriores.
2. **Escribe el calendario de movimiento neto de deuda** en cifra absoluta y la fórmula del saldo de deuda año a año.
3. **Calcula los tipos históricos** de coste de la deuda e ingreso por intereses, y escribe tus supuestos con el ajuste en puntos anotado.
4. **Trae los intereses a la cuenta** con fórmulas: gasto sobre la deuda del año, ingreso sobre la caja del año anterior. Cierra el beneficio neto final.
5. **Completa operaciones** enlazando el neto final, la depreciación como porcentaje de ventas, las opciones, otras actividades y el cambio del circulante.
6. **Cierra inversión** con el capex como porcentaje de ventas y rotula las filas sin importe.
7. **Monta financiación**: movimiento de deuda, dividendo desde el payout, emisión como porcentaje de las opciones y recompras en cifra absoluta.
8. **Calcula la caja** —variación, caja final, enlace al balance— y rueda deuda total, deuda neta y patrimonio.
9. **Añade el FCFE por la vía directa** y los retornos ajustados sobre capitales ya cerrados.
10. **Pasa los ocho chequeos** de la sección 8 y anota cualquier diferencia entre la vía directa del FCFE y el flujo de caja, explicándola fila a fila.

El entregable no es una hoja que «cuadra». Es una hoja en la que puedes decir, de cada cifra proyectada, de qué supuesto sale, en qué otro estado aparece y qué dato futuro obligaría a rehacerla.

## Autoevaluación

1. La deuda financiera proyectada de 2027E es de 6.817 millones y el coste supuesto es del 4,38 %. ¿Cuánto es el gasto por intereses de ese año?

??? respuesta "Respuesta"
    6.817 × 4,38 % ≈ 299 millones, que es el gasto de la hoja para 2027E. El supuesto completo vive en ese porcentaje aplicado a un saldo que sí está calculado.

2. Una empresa empieza 2026E con una caja de 2.921 millones, genera 1.268 en operaciones, gasta 595 en capex y devuelve 554 en financiación. ¿Cuál es su caja final y qué tres filas deben mostrar ese mismo número?

??? respuesta "Respuesta"
    La variación es 1.268 − 595 − 554 = +119, y la caja final es 2.921 + 119 = 3.040 millones. Ese número debe ser la caja final del flujo, el efectivo del balance de 2026E y la caja inicial de 2027E.

3. El patrimonio de 2025 es de 3.865 millones. El neto de 2026E es 440, los dividendos pagados, −434, y la emisión neta de acciones, −120. ¿Cuál es el patrimonio de 2026E y por qué baja pese a ganar dinero?

??? respuesta "Respuesta"
    3.865 + 440 − 434 − 120 = 3.751 millones. Baja porque el neto ya con intereses apenas cubre el dividendo, y las recompras netas suman otra salida del patrimonio.

4. ¿Por qué el ingreso por intereses se calcula sobre la caja del año anterior y no sobre la del mismo año?

??? respuesta "Respuesta"
    Porque la caja del mismo año todavía no existe cuando se cierra su cuenta: depende del beneficio, que depende del interés. Usar la caja anterior abre el bucle y elimina la circularidad de intereses sin iteraciones.

5. El FCFE de la hoja para 2026E es de unos 1.374 millones, pero «operaciones menos capex más movimiento neto de deuda» da una cifra mucho menor. ¿Qué haces antes de darlo por bueno?

??? respuesta "Respuesta"
    Reconciliarlo fila a fila. La vía directa de la hoja parte del EBIT ajustado, no del neto, y excluye filas como la compensación en opciones: la diferencia debe poder explicarse con esas filas, o hay un error de enlace.

## Glosario de este capítulo

| Término | Definición simple | Ejemplo |
|---|---|---|
| Modelo de tres estados enlazados | Cuenta, balance y flujos proyectados con fórmulas que se alimentan entre sí, sin huecos en caja, deuda ni patrimonio. | El neto pasa de la cuenta al flujo y al patrimonio; la caja final vuelve al balance. |
| Asignación de capital | Reparto supuesto de la caja generada entre activo, circulante, deuda, dividendo, recompra y caja acumulada. | Reembolso de deuda, dividendo de −434 y recompra de −300 en 2026E. |
| Coste real de la deuda | Gasto por intereses dividido entre la deuda financiera; porcentaje aplicado a la deuda proyectada. | Del 4,9 % histórico al 4,1 % supuesto; gasto de unos 339 a unos 197 millones. |
| Movimiento neto de deuda financiera | Deuda emitida menos deuda reembolsada en el año; mueve el saldo de deuda de un ejercicio al siguiente. | 0 en 2026E y reembolsos netos de 500 a 700 millones después. |
| Valor en libros por acción | Patrimonio neto atribuido dividido entre el número de acciones. | De unos 10,42 en 2026E a unos 16,85 en 2030E. |
| Circularidad de intereses | Bucle en el que los intereses dependen de caja o deuda y esas partidas dependen del beneficio tras intereses. | Se rompe calculando el ingreso sobre la caja del año anterior. |
| Cuenta de resultados | Estado que muestra ventas, gastos y beneficio de un periodo, de arriba abajo. | Hoy se cierra con intereses e impuestos: neto final de unos 440 millones en 2026E. |
| Beneficio neto | Lo que queda tras intereses, impuestos y resultados extraordinarios. | Deja de ser provisional: unos 440 millones en 2026E y unos 1.593 en 2030E. |
| Balance de situación | Foto en una fecha de lo que la empresa tiene, debe y ha puesto de sus accionistas. | Su caja, deuda y patrimonio quedan por fin con importe en los años E. |
| Patrimonio neto | Fondos propios de los accionistas; lo que queda tras pagar todas las deudas. | De 3.865 millones en 2025 a unos 6.066 en 2030E rodando año a año. |
| Deuda neta | Deuda financiera con coste menos la caja disponible. | Con arrendamientos, de unos 6.400 a unos 3.594 millones en la proyección. |
| Estado de flujos de efectivo | Estado que muestra en un periodo el efectivo generado y gastado, separado en operaciones, inversión y financiación. | Hoy se completan inversión y financiación, no solo operaciones. |
| Flujo de caja operativo | Efectivo que genera o consume la actividad principal tras cobros y pagos del negocio. | De unos 1.268 millones en 2026E a unos 2.558 en 2030E. |
| Capex | Dinero gastado en comprar, ampliar o mantener activos a largo plazo. | Plano en el −4,20 % de las ventas: de unos −595 a unos −720 millones. |
| Método indirecto | Forma de calcular el flujo operativo partiendo del beneficio neto y ajustando partidas sin caja y cambios del circulante. | Neto, más depreciación y opciones, menos el aumento del circulante. |
| Variación neta de caja | Suma de operaciones, inversión y financiación; diferencia entre la caja inicial y la final. | Unos +119 millones en 2026E: de 2.921 a 3.040 millones de caja. |
| Flujo de caja libre para el accionista (FCFE) | Efectivo que queda para los accionistas tras inversión, intereses y movimientos netos de deuda. | De unos 1.374 millones en 2026E a unos 2.246 en 2030E por la vía directa. |
| Depreciación y amortización | Reparto contable del coste de activos físicos e intangibles a lo largo de su vida útil. | Ajuste de operaciones plano en el 5,79 % de las ventas. |
| Payout | Dividendos pagados divididos entre el beneficio neto. | Supuesto del 46 % al 35 % sobre el beneficio ajustado por acción. |
| Recompra de acciones | Compra de acciones propias por la empresa, que reduce su número en circulación. | De unos −300 millones al año a unos −400 en los dos últimos. |
| Capital de trabajo circulante neto | Cuentas por cobrar más inventarios y gastos pagados por anticipado menos cuentas por pagar y gastos devengados e ingresos diferidos. | Su aumento resta caja en operaciones cada año proyectado. |
| Punto porcentual | Diferencia aritmética entre dos porcentajes: pasar del 26 % al 25,75 % son −0,25 puntos. | El coste de la deuda baja 0,25 puntos dos años seguidos. |

## Conexiones con otros capítulos

- Viene de: [T3 cap. 2 — Modelización I](02-modelizacion-i.md) — reutilizas las ventas proyectadas por segmento, denominador de casi todos los ratios que hoy se cierran.
- Viene de: [T3 cap. 3 — Modelización II](03-modelizacion-ii.md) — reutilizas la cuenta hasta el EBIT, la tasa impositiva normalizada del 22 %, el EBIT ajustado y la política de payout que hoy paga el dividendo.
- Viene de: [T3 cap. 4 — Modelización III](04-modelizacion-iii.md) — reutilizas el circulante y los arrendamientos proyectados, el cambio del capital de trabajo y el flujo de operaciones provisional que hoy se completa.
- Viene de: [T1 cap. 6 — Exploradores del balance](../temporada-1/06-exploradores-del-balance.md) — reutilizas el balance histórico, el patrimonio, los arrendamientos y la deuda neta para construir sus versiones proyectadas.
- Viene de: [T1 cap. 7 — Flujos de efectivo](../temporada-1/07-flujos-de-efectivo.md) — reutilizas el estado de flujos completo, el método indirecto, el capex y la definición del FCFE.
- Esto se usará en: [T3 cap. 6 — Valoración por DFC](06-valoracion-por-dfc.md) — los flujos del modelo ya cerrado son los que luego se descuentan para valorar la empresa.
- Esto se usará en: [T3 cap. 7 — Valoración por retornos](07-valoracion-por-retornos.md) — el valor en libros por acción, el patrimonio y los retornos ajustados de este modelo son la base de la valoración por retornos sobre el capital.

## Fuentes

- Página del capítulo: https://www.capitalfaktoryresearch.com/el-origen-del-inversor/t3-captulo-5-modelizacin-de-empresas-iv (comprobada el 2026-12-11, devuelve 200).
- Vídeo: https://www.youtube.com/watch?v=0ubOk8cwS0o («T.3. CLASE 5 - "MODELIZACIÓN DE EMPRESAS IV"», canal Capital Faktory Research - CFR; comprobado el 2026-12-11).
- Material descargable del curso:
  - Excel de la clase: https://docs.google.com/spreadsheets/d/1smJIGhpe_JOSBwG5zSCKLVrKIyaigOQtwmNdsrhIHAk/export?format=xlsx (comprobado el 2026-12-11, devuelve 200 tras la redirección habitual de Google; es la hoja cuyas cifras resume el ejemplo de este capítulo).
  - Diapositivas: ninguna. La página del capítulo indica que esta clase no tiene diapositivas asociadas.
  - Ejercicios propuestos: completar toda la modelización completa de Estée Lauder, desde cero, según la propia página del capítulo.
