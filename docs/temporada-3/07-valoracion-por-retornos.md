# T3 · Capítulo 7: Valoración por retornos sobre el capital

> Temporada 3 — La tesis de inversión · Fuente: [página del capítulo](https://www.capitalfaktoryresearch.com/el-origen-del-inversor/t3-captulo-7-valoracin-por-retornos-sobre-el-capital) · [Vídeo](https://www.youtube.com/watch?v=ud28XkpEg9Y)

<div class="video-embed">
<iframe src="https://www.youtube.com/embed/ud28XkpEg9Y" title="Vídeo de la lección en YouTube" loading="lazy" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
</div>

## Qué vas a aprender

- A valorar una empresa sin proyectar diez años de flujos: desde el retorno que saca a su capital y el crecimiento que ese retorno sostiene.
- A deducir, paso a paso, por qué el precio sobre valor en libros vale (ROE − g) / (Ke − g) y qué empresas quedan por encima o por debajo de su valor en libros.
- A aplicar la combinación del autor —pata ROE sobre valor en libros y pata ROCE sobre capital empleado— con sus ponderaciones y sus descuentos de prudencia.
- A comprobar los supuestos que la fórmula esconde: ROE perpetuo, crecimiento constante, payout compatible y beneficio que llega a caja.
- A contrastar el resultado con el descuento de flujos del capítulo anterior sobre la misma empresa y el mismo modelo.

## Antes de empezar

- Prerrequisito: [ROE](../temporada-1/05-indicadores-de-calidad.md) — Beneficio neto dividido entre el patrimonio neto; rentabilidad sobre los fondos de los accionistas.
- Prerrequisito: [ROCE](../temporada-1/05-indicadores-de-calidad.md) — EBIT dividido entre el capital empleado; rentabilidad operativa sobre todo el capital disponible.
- Prerrequisito: [ROIC](../temporada-1/05-indicadores-de-calidad.md) — NOPAT dividido entre el capital invertido; rentabilidad operativa tras impuestos sobre ese capital.
- Prerrequisito: [tasa de reinversión](../temporada-1/05-indicadores-de-calidad.md) — Beneficio neto menos dividendos y recompras, dividido entre el beneficio neto.
- Prerrequisito: [crecimiento estructural](../temporada-1/05-indicadores-de-calidad.md) — Retorno sobre el capital multiplicado por su tasa de reinversión emparejada, como estimación base a largo plazo.
- Prerrequisito: [coste de capital](../temporada-1/05-indicadores-de-calidad.md) — Rentabilidad mínima —del patrimonio (Ke) o media de deuda y patrimonio (WACC)— para crear valor.
- Prerrequisito: [payout](../temporada-1/03-el-lenguaje-del-beneficio.md) — Dividendos pagados divididos entre el beneficio neto.
- Prerrequisito: [valor en libros por acción](05-modelizacion-iv.md) — Patrimonio neto atribuido dividido entre el número de acciones.
- Prerrequisito: [valoración por descuento de flujos de caja (DFC)](06-valoracion-por-dfc.md) — Suma de los flujos futuros traídos a hoy con una tasa de descuento, más su valor terminal traído a hoy.
- Prerrequisito: [coste del patrimonio neto (Ke)](06-valoracion-por-dfc.md) — Rentabilidad mínima que exige quien pone patrimonio para invertir en esa empresa frente a alternativas seguras.

Estos conceptos se explican aquí por primera vez:

- valoración por retornos sobre el capital
- precio sobre valor en libros (P/Bv)
- modelo de Gordon
- múltiplo ABYA
- conversión de beneficio neto a FCFE

El capítulo anterior valoró trayendo a hoy diez años de flujo y un terminal. Este capítulo hace el camino contrario: no necesita esa cadena de flujos porque resume todo el futuro en tres números —qué retorno saca la empresa a su capital, cuánto crece y cuánto exige quien pone el patrimonio—. Es el método que el autor declara su favorito en la clase, y la hoja lo aplica sobre el mismo modelo cerrado y la misma empresa del capítulo 6.

## Conceptos desde cero

### 1. La idea: el precio es un múltiplo del valor en libros

La **valoración por retornos sobre el capital** estima el precio como un múltiplo de una base contable por acción multiplicado por lo que esa base rinde. La versión pura usa dos bases: el valor en libros por acción con el ROE, y el capital empleado por acción con el ROCE. La hoja combina ambas patas; primero hay que entender la pura.

El **precio sobre valor en libros (P/Bv)** es el cociente entre el precio de la acción y su valor en libros por acción. Si vale 2, el mercado paga dos veces lo que la contabilidad dice que pertenece a cada acción. La fórmula de esta lección calcula ese cociente sin mirar el mercado:

`P/Bv = (ROE − g) / (Ke − g)`

Ahí g es el crecimiento constante del beneficio y del valor en libros, y Ke es el coste del patrimonio. La lectura es inmediata:

- Si el ROE supera al Ke, el cociente es mayor que 1: la empresa rinde más de lo que cuesta su patrimonio y merece cotizar por encima de libros.
- Si el ROE iguala al Ke, el cociente es exactamente 1, crezca lo que crezca: ganar justo lo exigido no crea valor extra, y la acción vale su valor en libros.
- Si el ROE queda por debajo del Ke, el cociente es menor que 1: rinde menos de lo exigido y vale menos que sus libros.

!!! example "Ejemplo"
    Una empresa ficticia tiene un valor en libros por acción de 10, un ROE del 20 %, un crecimiento g del 4 % y un Ke del 10 %. Su múltiplo es (20 − 4) / (10 − 4) = 16 / 6 = 2,67, y su valor por acción es 2,67 × 10 = 26,67. Si su ROE fuera el 10 %, igual que su Ke, el múltiplo sería (10 − 4) / (10 − 4) = 1,00 y valdría 10,00 aunque creciera al 4 %.

Fíjate en la segunda parte del ejemplo: crecer no basta. Con ROE igual a Ke, todo el crecimiento se queda en justo compensar lo exigido, y no hay prima sobre libros. Esa es la misma regla de creación de valor del capítulo 5 de la temporada 1, ahora convertida en precio.

### 2. De dónde sale la fórmula: Gordon, el PER y el ROE

La fórmula no cae del cielo. Es el **modelo de Gordon** —el descuento de dividendos que crecen a tasa constante— reescrito con ratios que ya conoces. El modelo de Gordon dice que el valor de hoy de una acción es el próximo dividendo dividido entre Ke menos g:

`Precio = Dividendo próximo / (Ke − g)`

Esa igualdad solo vale si el dividendo crece siempre a la misma tasa g y si g es menor que Ke. Sin crecimiento constante no hay forma cerrada: habría que descontar dividendo a dividendo, como hizo el capítulo anterior con los flujos.

De ahí se llega al precio sobre valor en libros en cuatro sustituciones, cada una con un ratio de capítulos anteriores:

1. **Del precio al PER.** Divide ambos lados entre el beneficio por acción. El dividendo entre el beneficio es el payout, así que queda: PER = payout / (Ke − g).
2. **Del payout al crecimiento.** El crecimiento estructural ya enseñó que g = ROE × tasa de reinversión, y la tasa de reinversión es 1 menos el payout efectivo. Despejando: payout = (ROE − g) / ROE.
3. **Del PER al precio sobre libros.** Multiplica el PER por el ROE: (precio / beneficio) × (beneficio / patrimonio) = precio / patrimonio. El beneficio se cancela y queda el precio sobre valor en libros.
4. **Sustituye y cancela.** PER × ROE = [(ROE − g) / ROE] / (Ke − g) × ROE = (ROE − g) / (Ke − g).

!!! example "Ejemplo"
    Una empresa ficticia rinde un ROE del 20 % y crece al 4 %. Su tasa de reinversión compatible es 4 % / 20 % = 20 %, así que su payout es el 80 %. Con un Ke del 10 %, su PER según Gordon es 0,80 / (10 % − 4 %) = 13,33 veces. Multiplicando por su ROE: 13,33 × 20 % = 2,67 veces sobre libros, el mismo múltiplo del ejemplo anterior por el otro camino.

El método es, por tanto, un resumen del descuento como prometía la clase: donde el capítulo 6 explicitaba flujos año a año, aquí el futuro entero queda comprimido en un ROE, un crecimiento y un payout constantes para siempre. Esa compresión es su comodidad y también su fragilidad, y conviene verla antes de usarla.

### 3. Los supuestos que la fórmula esconde

La clase da por sentadas cinco cosas. Escríbelas junto a cualquier valoración por este método, porque si una falla, el múltiplo falla con ella:

- **El valor en libros crece solo con lo retenido.** Se supone que el patrimonio de mañana es el de hoy más el beneficio retenido: sin emisiones de acciones, sin otro resultado integral, sin minoritarios que entran y salen y sin deterioros que saltan el beneficio. Es la llamada relación limpia entre patrimonio y cuenta. Si el valor en libros se mueve por otra vía, el crecimiento g ya no es ROE × reinversión.
- **El ROE es constante para siempre.** El ratio que entra en la fórmula es el de un año proyectado —en la hoja, el de 2030—, tratado como si durara en perpetuidad. Ni decae hacia el coste del patrimonio ni salta con el ciclo: se congela.
- **El crecimiento g es constante y menor que Ke.** El mismo g vale para el primer año y para el siglo siguiente. Si g se acerca a Ke, el denominador se hace minúsculo y el múltiplo se dispara; si g supera a Ke, la fórmula deja de tener sentido, no da un precio negativo aprovechable.
- **El payout es constante y cuadra con g y con el ROE.** No son tres números libres: dados ROE y g, el payout queda forzado a (ROE − g) / ROE. Elegir un crecimiento y un reparto que no cuadran entre sí rompe el modelo de Gordon del que sale la fórmula.
- **El beneficio llega a caja repartible.** Gordon descuenta dividendos: supone que el beneficio o se reparte o se reinvierte rindiendo ese mismo ROE. Si el beneficio neto nunca se convierte en flujo de caja libre para el accionista, la fórmula valora un beneficio de papel.

!!! example "Ejemplo"
    Una empresa ficticia tiene un valor en libros por acción de 10, retiene el 20 % de un beneficio con ROE del 20 % y no emite acciones: su valor en libros crecerá un 4 % al año, que es justo el g de la fórmula. Si además suma 1 por acción de otro resultado integral cada año sin pasar por el beneficio, sus libros crecerían cerca del 14 % el primer año, pero ese crecimiento no viene del ROE ni de la reinversión, y meter el 14 % como g en la fórmula mentiría sobre el motor del crecimiento.

!!! warning "Corrección sobre el curso"
    La clase presenta el payout académico como dividendo entre beneficio y lo simplifica así en la derivación, aunque avisa de que en realidad incluye también las recompras. Completa esa frase al usarla: el payout que cuadra con g = ROE × reinversión es el payout efectivo de la temporada 1 —dividendos más recompras, es decir, 1 menos la tasa de reinversión—, no solo el dividendo en efectivo. Si usas el payout de solo dividendos, el crecimiento que sale de ROE ×(1 − payout) no es el crecimiento de tus libros, porque las recompras también sacan dinero del patrimonio y encogen el denominador.

### 4. La segunda pata: ROCE y el múltiplo ABYA de la hoja

El autor no se queda en la pata pura. En su hoja llama **múltiplo ABYA** a su combinación práctica: calcula la misma forma de múltiplo dos veces —con ROE sobre valor en libros y con ROCE sobre capital empleado— y pondera los dos valores resultantes, con el 70 % para la pata ROE y el 30 % para la pata ROCE.

Cada pata pondera además dos hipótesis de crecimiento: un 30 % para una g1 mayor y un 70 % para una g2 terminal menor. Con esa mecánica, el múltiplo de cada pata es:

`Múltiplo de la pata = 0,30 × (retorno − g1) / (Ke − g1) + 0,70 × (retorno − g2) / (Ke − g2)`

Y cada valor por acción sale de multiplicar su múltiplo por su base de 2030: valor en libros por acción en la pata ROE, capital empleado por acción en la pata ROCE. Después la hoja calcula dos ajustes de prudencia en celdas separadas: un descuento del 15 % sobre los múltiplos para su rango bajo, y un descuento del 20 % —múltiplo por 0,80— para el caso de que la **conversión de beneficio neto a FCFE** quedara por debajo del 85 %, porque un beneficio que no llega a caja no debería valorarse igual.

!!! example "Ejemplo"
    Una empresa ficticia tiene un valor en libros por acción de 10, un capital empleado por acción de 20, un ROE del 18 %, un ROCE del 12 %, un Ke del 9 %, una g1 del 5 % y una g2 del 3 %. Su múltiplo ROE es 0,30 × (18 − 5) / (9 − 5) + 0,70 × (18 − 3) / (9 − 3) = 0,975 + 1,75 = 2,725, y su valor es 2,725 × 10 = 27,25. Su múltiplo ROCE es 0,30 × (12 − 5) / (9 − 5) + 0,70 × (12 − 3) / (9 − 3) = 0,525 + 1,05 = 1,575, y su valor es 1,575 × 20 = 31,50. Ponderando 70/30: 0,70 × 27,25 + 0,30 × 31,50 = 28,53 por acción.

!!! warning "Corrección sobre el curso"
    La pata ROCE de la hoja usa la misma Ke del patrimonio y no resta la deuda neta antes de ponderar, aunque su base —el capital empleado— sí incluye deuda. Esa combinación es un atajo práctico del autor, no la derivación de Gordon: en la forma completa, el retorno de toda la empresa se empareja con su coste medio (ROCE o ROIC tras impuestos contra WACC) para obtener el valor de la empresa, y de ahí se resta la deuda neta para llegar a la acción. Trata el resultado ABYA como un contraste rápido y declarado del autor frente al DFC, y no como un Gordon puro de dos patas simétricas.

### 5. El procedimiento en Excel, paso a paso

Para replicarlo sobre tu modelo cerrado de los capítulos 2 a 5, el orden de la clase es este:

1. **Toma las bases de 2030 del modelo.** Valor en libros por acción y capital empleado por acción del último año proyectado, ya enlazados desde el balance. En la hoja: 15,65 y 29,11.
2. **Toma los retornos de 2030.** El ROE ajustado y el ROCE ajustado de ese mismo año. En la hoja: 36,32 % y 17,76 %. Son los que la fórmula congela para siempre: míralos con sospecha antes de seguir.
3. **Comprueba la conversión a caja.** Divide el FCFE entre el beneficio neto de cada año proyectado y promedia. En la hoja: 1,21 veces la media de 2026E a 2030E. Si la media bajara del 85 %, la hoja activaría su múltiplo rebajado un 20 %.
4. **Escribe los supuestos en celdas de entrada.** Ke —en la hoja, el mismo 8 % plano del bloque DFC—, g1 del 5,5 % con peso del 30 % y g2 del 3 % con peso del 70 %. Son tres números elegidos, no calculados: ahí vive la mitad de la valoración.
5. **Calcula el múltiplo de cada pata.** Aplica la ponderación de crecimientos de la sección 4 a ROE y a ROCE por separado.
6. **Multiplica múltiplo por base.** Cada pata da un valor por acción a 2030. En la hoja: 130,87 por la vía ROE y 103,00 por la vía ROCE.
7. **Pondera las dos patas.** 70 % ROE y 30 % ROCE. En la hoja: 122,51 por acción, y ese es el precio objetivo a 2030 que la hoja vuelca en su bloque de múltiplos.
8. **Calcula el rango bajo.** Repite la ponderación con los múltiplos recortados un 15 %. En la hoja: 104,13 por acción a 2030.
9. **Traduce a rentabilidad.** Compara el objetivo con el precio actual de entrada de la hoja, reparte la diferencia en los años que faltan y suma el dividendo anualizado, igual que en el capítulo 6. En la hoja: un 25,48 % acumulado hasta 2030, un 4,64 % anual compuesto y una TIR del 5,92 % con dividendos.
10. **Contrasta con el DFC.** Pon el objetivo ABYA junto al valor de hoy y al valor a 2030 del capítulo anterior, y escribe qué supuesto explica la diferencia. Si no sabes explicarla, no has terminado.

Tres controles antes de dar el número por bueno:

1. **El payout implícito cuadra.** Con ROE del 36,32 % y g2 del 3 %, el payout perpetuo implícito es (36,32 − 3) / 36,32 ≈ 91,7 %: la fórmula supone que a la larga casi todo el beneficio sale de la empresa. Si tu tesis dice lo contrario, tu g o tu ROE están mal puestos.
2. **El denominador no está al límite.** Si Ke − g2 vale menos de 2 puntos, cualquier error en g2 mueve el múltiplo decenas de puntos. Anota la sensibilidad, como en el capítulo 6.
3. **Las bases son positivas y con sentido.** Con patrimonio mínimo o negativo por recompras, el ROE se dispara y el valor en libros por acción deja de medir capital aportado: la pata ROE pierde el suelo y solo queda la de capital empleado, que tampoco es una acción.

### 6. Cuándo fiarte de cada método

Los dos métodos de esta temporada son el mismo futuro contado de dos maneras, y cada uno se rompe por un sitio distinto:

- **El DFC se rompe en los años explícitos.** Si el modelo cerrado acierta el camino de ventas, márgenes y caja de los próximos cinco años, su suma es más rica que cualquier perpetuidad congelada. Si ese camino es inventado, el DFC solo esconde la invención con más celdas.
- **Los retornos se rompen en la perpetuidad.** Si el ROE y el ROCE de 2030 son un buen resumen de lo que la empresa hará siempre —negocio maduro, ventaja estable, libros limpios—, el múltiplo es un atajo honesto. Si el retorno va a caer hacia el coste del capital, congelarlo para siempre regala valor que nunca llegará.
- **La divergencia es información.** Cuando el objetivo ABYA queda por debajo del DFC, como en la hoja, pregunta en este orden: ¿estoy congelando un ROE que el modelo explícito deja caer después? ¿Estoy suponiendo un payout perpetuo que mi política de dividendos no cumple? ¿Llega el beneficio a caja en tu modelo? ¿Qué pasa si muevo Ke un punto?
- **Ninguno de los dos es el precio justo.** Ambos salen de la misma Ke plana del 8 % en esta hoja. El trabajo no es elegir un ganador, es dejar escrita la lista de supuestos que separa un número del otro.

## El ejemplo del curso

!!! example "El caso de la lección"
    La clase aplica el método sobre el mismo modelo cerrado de Estée Lauder del capítulo anterior, tomando como bases el año 2030: un valor en libros por acción de 15,65 con un ROE ajustado del 36,32 %, y un capital empleado por acción de 29,11 con un ROCE ajustado del 17,76 %. La conversión media de beneficio neto a FCFE de 2026E a 2030E es de 1,21 veces, por encima del umbral del 85 %, así que la rebaja del 20 % que la hoja calcula para ese caso no entra en el objetivo principal. Con un Ke del 8 %, una g1 del 5,5 % ponderada al 30 % y una g2 del 3 % ponderada al 70 %, el múltiplo de la pata ROE sale 8,36 veces y el de la pata ROCE 3,54 veces; multiplicados por sus bases dan 130,87 y 103,00 por acción a 2030. Ponderando 70/30, el objetivo combinado ABYA es 122,51 por acción en 2030, y su rango bajo —con los múltiplos recortados un 15 %— es 104,13. Frente al precio actual de entrada de la hoja, 97,63, el objetivo supone un 25,48 % acumulado en cinco años: un 4,64 % anual compuesto que, sumado al 1,27 % anualizado de dividendo, deja una TIR estimada del 5,92 %. La misma hoja traduce ese objetivo a unas 23,1 veces el beneficio por acción de 2030 y unas 17,9 veces su EBIT, por debajo de las medias históricas que la propia hoja lista, 32 y 23 veces. El contraste con el capítulo anterior es la enseñanza: el DFC de la misma hoja da 116,78 hoy y 146,00 a 2030, por encima del objetivo ABYA, porque el descuento explícito deja crecer el flujo con el modelo año a año mientras que las retornos congelan un ROE y un ROCE concretos para siempre. Son dos resúmenes distintos del mismo futuro, y la diferencia entre ambos es una lista de supuestos, no un error de tecleo.

## Errores típicos de principiante

- **Congelar el ROE de un año malo o de un año pico** → se comete porque la fórmula solo pide una celda → evítalo mirando la trayectoria de 5 a 10 años de la temporada 1: el retorno que entra es una promesa perpetua, no una foto.
- **Elegir g a ojo sin comprobar el payout implícito** → se comete porque g1 y g2 son celdas libres en la hoja → evítalo calculando (ROE − g) / ROE y preguntando si ese reparto perpetuo encaja con tu tesis de dividendos y recompras.
- **Poner g cerca de Ke o por encima** → se comete porque un crecimiento alto «sube el precio» → evítalo recordando que Ke − g es el denominador: si vale cero o negativo, la fórmula no existe, y si vale medio punto, el múltiplo es un accidente.
- **Leer el objetivo ABYA como valor de hoy** → se comete porque sale un precio por acción como cualquier otro → evítalo mirando la base: la hoja multiplica múltiplos por libros y capital de 2030, así que 122,51 es un valor a cinco años y su lectura honesta es la rentabilidad hasta esa fecha.
- **Sumar las patas en vez de ponderarlas** → se comete porque la idea suena a «sumar dos métodos» → evítalo con los pesos de la hoja: 70 % para la pata ROE y 30 % para la pata ROCE; sumar daría 233,87, un número sin dueño.
- **Creer que múltiplo mayor que 1 siempre es compra** → se comete porque pagar sobre libros suena a pagar de más → evítalo comparando el ROE con Ke: por encima de libros solo crea valor si el retorno supera lo exigido, y el precio ya puede estar por encima incluso de ese múltiplo justo.
- **Olvidar la conversión a caja** → se comete porque el beneficio neto «ya está» en la cuenta → evítalo dividiendo el FCFE entre el beneficio neto de tus años proyectados: si queda por debajo del 85 %, tu fórmula está valorando beneficio que no llega como caja repartible.
- **Fiarte de un ROE inflado por recompras** → se comete porque el porcentaje sale espectacular → evítalo mirando el patrimonio: con fondos propios encogidos por autocartera y deuda, el ROE sube sin que el negocio mejore, y la pata de libros se apoya en un denominador frágil.

## Tarea práctica

La tarea que propone la propia lección en la página del capítulo es **replicar desde cero la hoja de valoración enseñada en la clase, solo hasta el punto llegado hoy**. Sobre esa base, añade el contraste que cierra el encargo: aplicar los dos métodos a la misma empresa y explicar la diferencia. El orden es este:

1. **Parte de tu modelo cerrado del capítulo 5 y del bloque DFC del capítulo 6.** No rehagas el negocio: enlaza libros, capital empleado y retornos de 2030 ya calculados.
2. **Calcula la conversión beneficio a FCFE.** Media de los años proyectados; anota si supera el 85 % antes de mirar ningún precio objetivo.
3. **Escribe Ke, g1 y g2 como únicos supuestos.** En la clase: 8 %, 5,5 % y 3 %. Escribe junto a ellos el payout implícito que sale de cada pareja retorno–crecimiento.
4. **Calcula los dos múltiplos y las dos patas.** Pondera crecimientos dentro de cada pata y multiplica por su base de 2030.
5. **Pondera las patas 70/30 y calcula el rango bajo.** Repite con los múltiplos recortados un 15 % y, si tu conversión lo exige, con la rebaja del 20 %.
6. **Traduce a rentabilidad a 2030.** Recorrido desde el precio actual, crecimiento anual compuesto y TIR con el dividendo anualizado de tu modelo.
7. **Contrasta con tu DFC del capítulo 6.** Pon los dos objetivos de 2030 frente a frente y escribe en una línea qué supuesto —ROE congelado, crecimiento perpetuo, conversión o tasa— explica la distancia. Si la distancia no se explica, revisa los supuestos antes que las celdas.
8. **Haz una sensibilidad mínima.** Baja medio punto la g2 y sube un punto la Ke en una copia, y anota cuánto se mueve el objetivo combinado. Ese número, junto al resultado, es tu entrega honesta.

El entregable no es un precio objetivo. Es una hoja en la que puedes decir qué base multiplica cada múltiplo, qué payout perpetuo estás suponiendo sin escribirlo y por qué tu método favorito y tu DFC no dan lo mismo.

## Autoevaluación

1. Una empresa ficticia tiene un ROE del 12 % y un Ke del 12 %. ¿Qué múltiplo P/Bv da la fórmula, crezca al 2 % o al 8 %?

??? respuesta "Respuesta"
    El múltiplo es 1,00 en ambos casos: (12 − 2) / (12 − 2) = 1 y (12 − 8) / (12 − 8) = 1. Si el retorno iguala lo exigido, no hay prima sobre libros por mucho que crezca.

2. Una empresa ficticia rinde un ROE del 25 % constante. Si su crecimiento perpetuo es el 5 %, ¿qué payout efectivo supone el modelo de Gordon?

??? respuesta "Respuesta"
    El payout efectivo es (25 − 5) / 25 = 80 %. La tasa de reinversión compatible es el 20 % restante, contando dividendos y recompras como salida, no solo el dividendo.

3. Una empresa ficticia tiene un valor en libros por acción de 20, un ROE del 16 %, un crecimiento del 4 % y un Ke del 11 %. ¿Cuál es su múltiplo P/Bv y su valor por acción?

??? respuesta "Respuesta"
    El múltiplo es (16 − 4) / (11 − 4) = 12 / 7 ≈ 1,71 veces los libros. El valor por acción es 1,71 × 20 ≈ 34,29, siempre que el ROE y el crecimiento se mantengan para siempre y los libros crezcan solo con lo retenido.

4. En la hoja de Estée Lauder, la pata ROE da 130,87 por acción y la pata ROCE da 103,00, con pesos del 70 % y el 30 %. ¿Cuánto vale el objetivo combinado y por qué no es un valor de hoy?

??? respuesta "Respuesta"
    0,70 × 130,87 + 0,30 × 103,00 = 122,51 por acción. No es un valor de hoy porque las bases son el valor en libros y el capital empleado de 2030: es el precio objetivo a cinco años, y su lectura es la rentabilidad hasta esa fecha.

5. La g2 de una empresa ficticia es el 7,5 % y su Ke es el 8 %. ¿Qué le pasa al múltiplo si la g2 sube al 7,9 % sin tocar nada más?

??? respuesta "Respuesta"
    El denominador Ke − g2 pasa de 0,5 a 0,1 puntos, así que el cociente (retorno − g2) / (Ke − g2) se multiplica aproximadamente por cinco. Con el denominador tan pequeño, el múltiplo deja de medir el negocio y mide tu supuesto: hay que bajar g2 a un nivel defendible o abandonar la forma cerrada.

## Glosario de este capítulo

| Término | Definición simple | Ejemplo |
|---|---|---|
| Valoración por retornos sobre el capital | Método que estima el precio como múltiplo del valor en libros o del capital empleado calculado desde ROE o ROCE, crecimiento y coste del patrimonio. | Objetivo ABYA de 122,51 por acción a 2030 en Estée Lauder. |
| Precio sobre valor en libros (P/Bv) | Cociente entre precio y valor en libros por acción que, con crecimiento constante, vale (ROE − g) / (Ke − g). | 2,67 veces en el ejemplo ficticio con ROE del 20 %, g del 4 % y Ke del 10 %. |
| Modelo de Gordon | Valor de hoy igual al próximo dividendo dividido entre Ke menos g, con dividendos creciendo a tasa constante para siempre. | Dividendo próximo de 0,80 con Ke del 10 % y g del 4 %: 13,33 por acción. |
| Múltiplo ABYA | Combinación de la hoja que pondera el 70 % de la pata ROE sobre libros y el 30 % de la pata ROCE sobre capital empleado, cada una con dos crecimientos ponderados 30/70. | 0,70 × 130,87 + 0,30 × 103,00 = 122,51 en la hoja. |
| Conversión de beneficio neto a FCFE | FCFE dividido entre el beneficio neto del periodo; parte del beneficio que llega como caja libre para el accionista. | Media de 1,21 veces en 2026E–2030E en la hoja, por encima del umbral del 85 %. |
| ROE | Beneficio neto dividido entre el patrimonio neto; rentabilidad sobre los fondos de los accionistas. | 36,32 % ajustado en 2030 en la hoja de Estée Lauder. |
| ROCE | EBIT dividido entre el capital empleado; rentabilidad operativa sobre todo el capital disponible. | 17,76 % ajustado en 2030 en la hoja de Estée Lauder. |
| Tasa de reinversión | Beneficio neto menos dividendos y recompras, dividido entre el beneficio neto. | Con ROE del 20 % y g del 4 %, la compatible es el 20 %. |
| Payout | Dividendos pagados divididos entre el beneficio neto. | 80 % efectivo en el ejemplo ficticio con ROE del 25 % y g del 5 %. |
| Valor en libros por acción | Patrimonio neto atribuido dividido entre el número de acciones. | 15,65 en 2030 en la hoja de Estée Lauder. |
| Coste del patrimonio neto (Ke) | Rentabilidad mínima que exige quien pone patrimonio para invertir en esa empresa frente a alternativas seguras. | 8 % plano en la hoja, heredado del bloque DFC. |
| Valoración por descuento de flujos de caja (DFC) | Suma de los flujos futuros traídos a hoy con una tasa de descuento, más su valor terminal traído a hoy. | 116,78 por acción hoy y 146,00 a 2030 en la hoja, frente a los 122,51 ABYA. |

## Conexiones con otros capítulos

- Viene de: [T1 cap. 5 — Indicadores de calidad](../temporada-1/05-indicadores-de-calidad.md) — reutilizas el ROE, el ROIC y el ROCE con sus numeradores y denominadores emparejados, la tasa de reinversión contando dividendos y recompras, el crecimiento estructural como retorno por reinversión y el coste de capital como listón que separa crear valor de destruirlo.
- Viene de: [T1 cap. 3 — El lenguaje del beneficio](../temporada-1/03-el-lenguaje-del-beneficio.md) — reutilizas el payout como reparto del beneficio, la pieza que con el ROE fija el crecimiento compatible en el modelo de Gordon.
- Viene de: [T3 cap. 5 — Modelización IV](05-modelizacion-iv.md) — reutilizas el modelo cerrado y su valor en libros por acción proyectado, la base que hoy multiplica la pata ROE.
- Viene de: [T3 cap. 6 — Valoración por DFC](06-valoracion-por-dfc.md) — reutilizas el mismo modelo, la misma Ke y el mismo precio objetivo a 2030; este método es su resumen por retornos, y la hoja los pone uno junto al otro.
- Esto se usará en: práctica posterior del alumno — contrastar el DFC explícito y la valoración por retornos sobre la misma empresa y el mismo modelo, y dejar escrita la diferencia de supuestos que explica cada precio.

## Fuentes

- Página del capítulo: https://www.capitalfaktoryresearch.com/el-origen-del-inversor/t3-captulo-7-valoracin-por-retornos-sobre-el-capital (comprobada el 2026-12-11, devuelve 200).
- Vídeo: https://www.youtube.com/watch?v=ud28XkpEg9Y («CLASE 7 - "Valoración de empresas II: Valor en Libros" Mi método favorito», canal Capital Faktory Research - CFR; comprobado el 2026-12-11, devuelve 200).
- Material descargable del curso:
  - Apuntes en PDF: https://docs.google.com/document/d/1YN6YTlnXnKaR3WtJKP19n2sia4p0KYMfl8q5_cXjKcA/export?format=docx (comprobado el 2026-12-11, devuelve 200).
  - Excel de la clase: https://docs.google.com/spreadsheets/d/1qkPUTr6BFt50cmD6lkVzaxP7rbJ_QfTt/export?format=xlsx (comprobado el 2026-12-11, devuelve 200 tras la redirección habitual de Google; es la hoja cuyas cifras resume el ejemplo de este capítulo).
  - Diapositivas: https://drive.google.com/uc?export=download&id=1yqgyT2vRRdMaGaaomX2wAJyuDZM5vP7o (comprobado el 2026-12-11, devuelve 200).
  - Ejercicios propuestos: replicar desde cero el Excel de valoración enseñado en la clase, solo hasta el punto llegado hoy, según la propia página del capítulo.
