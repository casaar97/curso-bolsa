# Brief para subagentes — una lección por agente, en secuencial

Eres un subagente. Te asignan UNA lección. Escribes UN fichero. Nada más.

## Repo y reglas duras

- Trabajas en este repo (`curso-bolsa`). Escribe solo el fichero de tu lección.
- NO edites `docs/glosario.md`, `mkdocs.yml`, `docs/index.md` ni capítulos de otros.
- Lee primero `docs/glosario.md`: reutiliza los términos y definiciones que ya
  existen tal cual. Solo propones términos NUEVOS en tu respuesta final.
- Lee el capítulo anterior si ya existe en disco, solo para enlazar bien
  (qué conceptos vienen de antes). No lo edites.
- Correcciones sobre el curso: si el curso simplifica algo hasta inducir a
  error, NO reescribas su explicación. Deja el texto del curso y añade junto
  al pasaje un callout `!!! warning "Corrección sobre el curso"` (texto por
  mayúscula) que diga qué simplifica y cuál es la forma completa. Avísalo en
  tu respuesta final.
- Redacción original en español claro para un principiante absoluto.
  Explica los hechos y conceptos del curso con tus palabras. NO copies
  transcripciones, apuntes ni textos del curso ni de terceros.
- Nada de inventar: si no encuentras el vídeo o un dato, dilo en tu respuesta
  y deja la fuente como "no localizada". No pongas URLs inventadas.

## Fuentes de tu lección

1. La página del capítulo en la web del curso (URL en la tabla de abajo).
   Ahí están la descripción y los enlaces a PDF/Excel/diapositivas.
2. El vídeo en YouTube (canal "The Vanguard Research" / @vanguardeconomyresearch).
   Búscalo por el título exacto de la lección. Quédate con la idea y los ejemplos.

## Plantilla exacta del capítulo

```markdown
# T<N> · Capítulo <n>: <Título>

> Temporada <N> — <Nombre de la temporada> · Fuente: [página del capítulo](<url>) · [Vídeo](<url youtube o "no localizado">)

<div class="video-embed">
<iframe src="https://www.youtube.com/embed/<ID-del-video>" title="Vídeo de la lección en YouTube" loading="lazy" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
</div>

## Qué vas a aprender

- (3-5 viñetas, en lenguaje llano)

## Antes de empezar

- Prerrequisito: [concepto](../temporada-X/NN-fichero.md) — una línea de qué es.
(una viñeta por prerrequisito)

Estos conceptos se explican aquí por primera vez:

- Concepto nuevo 1
- Concepto nuevo 2

(La frase va UNA sola vez, seguida de la lista con una viñeta por concepto.
Nunca repitas la frase por concepto. Si no hay conceptos nuevos, omite ambos.)

## Conceptos desde cero

Explicación paso a paso. Cada concepto nuevo: nombre en negrita, qué es en
1-3 frases, y un ejemplo numérico diminuto e inventado si ayuda (empresa ficticia).
Todo ejemplo que sea un caso separado va en su propio callout, nunca mezclado
en el párrafo de explicación. El texto de cada callout empieza siempre por
mayúscula:

!!! example "Ejemplo"
    Ejemplo numérico inventado, en su propio bloque.

(Un caso de una sola frase puede quedarse dentro del párrafo. No abuses.)

## El ejemplo del curso

Qué empresa o caso usa la lección y qué se aprende de él, con palabras propias.
Todo el contenido de esta sección va dentro de un único callout, y su texto
empieza también por mayúscula:

!!! example "El caso de la lección"
    El caso, con palabras propias.

(Si la sección son tablas extensas, déjala fuera del callout: una tabla no se
envuelve. Si no hay caso, dilo en una línea y omite el callout.)

## Errores típicos de principiante

- (error → por qué se comete → cómo evitarlo)

## Tarea práctica

La tarea o ejercicio que propone la lección, si lo hay. Si no hay, un ejercicio
mínimo equivalente (calcular/filtrar algo a mano). Di cuál caso es.

## Autoevaluación

4-5 preguntas cortas. Respuestas dentro de bloques colapsables:

??? respuesta "Respuesta"
    ...

## Glosario de este capítulo

| Término | Definición simple | Ejemplo |
|---|---|---|

(Solo términos que esta lección enseña o usa de forma central.)

## Conexiones con otros capítulos

- Viene de: [T<x> cap. <n>](enlace) — qué reutilizas.
- Esto se usará en: [T<x> cap. <n>](enlace) — para qué.
- Si enlaza con un capítulo aún no escrito, enlaza igual con su ruta prevista.

## Fuentes

- Página del capítulo: <url>
- Vídeo: <url o "no localizado">
- Material descargable del curso: <enlaces si la página los trae, o "ninguno">
```

- Vídeo: tras la línea de cabecera va el reproductor embevido de la plantilla
  con el ID del vídeo localizado. Si no lo localizas, omite el bloque entero.
  Nunca inventes un ID.
- Enlaces internos: desde `temporada-1/`, un capítulo de la misma temporada es
  `NN-fichero.md`; de otra temporada es `../temporada-2/NN-fichero.md`.
- Todo el contenido de un callout va indentado 4 espacios, también si es una
  lista o una tabla. Una línea en blanco tras el título rompe el callout.
- Extensión orientativa: 250-450 líneas. Denso pero legible. Sin relleno.
- Al terminar responde SOLO con esto (máx. 200 palabras):
  1. Fichero escrito.
  2. Términos NUEVOS para el glosario general: `Término = definición de una línea`.
  3. Términos ya existentes que reutilizaste.
  4. Conexiones que indicaste (viene de / se usará en).
  5. Dudas o fuentes no localizadas.

## Índice canónico T1–T3 (fuente → destino)

### Temporada 1 — Fundamentos del analista

| # | Lección | Fuente (slug) | Destino |
|---|---|---|---|
| 1 | El origen del inversor | capitulo-1-el-origen-del-inversor-curso-avanzado-de-analisis-y-valoracion-de-empresas | docs/temporada-1/01-el-origen-del-inversor.md |
| 2 | Empezar a ver | capitulo2-empezar-a-ver | docs/temporada-1/02-empezar-a-ver.md |
| 3 | El lenguaje del beneficio | capitulo3-lenguaje-del-beneficio | docs/temporada-1/03-el-lenguaje-del-beneficio.md |
| 4 | Midiendo las estimaciones | capitulo-4-midiendo-las-estimaciones | docs/temporada-1/04-midiendo-las-estimaciones.md |
| 5 | Indicadores de calidad | capitulo-5-decodificando-los-indicadores-d-calidad | docs/temporada-1/05-indicadores-de-calidad.md |
| 6 | Exploradores del balance | captulo-6-el-mapa-del-tesoro-iv-exploradores-del-balance | docs/temporada-1/06-exploradores-del-balance.md |
| 7 | Flujos de efectivo | captulo-7-el-mapa-del-tesoro-v-los-estados-de-flujo-de-efectivo | docs/temporada-1/07-flujos-de-efectivo.md |
| 8 | La checklist de filtrado | captulo-8-el-mapa-del-tesoro-la-checklist-completa-de-evaluacin-preliminar | docs/temporada-1/08-la-checklist-de-filtrado.md |
| 9 | Ejercicios prácticos I | captulo-9-ejercicios-prcticos-i | docs/temporada-1/09-ejercicios-practicos-i.md |
| 10 | Ejercicios prácticos II | captulo-10-ejercicios-prcticos-ii-curso-avanzado-de-anlisis-y-valoracin-de-empresas-desde-cero | docs/temporada-1/10-ejercicios-practicos-ii.md |

### Temporada 2 — El arte del análisis

| # | Lección | Fuente (slug) | Destino |
|---|---|---|---|
| 1 | Trazar la historia | temporada-2-capitulo1-curso-avanzado-de-anlisis-y-valoracin-de-empresas-desde-cero | docs/temporada-2/01-trazar-la-historia.md |
| 2 | Anatomía de un informe anual I | t2-captulo-2-anatoma-de-un-informe-anual-i | docs/temporada-2/02-anatomia-informe-anual-i.md |
| 3 | Anatomía de un informe anual II | t2-captulo-3-anatoma-de-un-informe-anual-ii | docs/temporada-2/03-anatomia-informe-anual-ii.md |
| 4 | Anatomía de un informe anual III | t2-captulo-4-anatoma-de-un-informe-anual-iii | docs/temporada-2/04-anatomia-informe-anual-iii.md |
| 5 | Anatomía de un informe anual IV | t2-captulo5-anatoma-de-un-informe-anual-iv | docs/temporada-2/05-anatomia-informe-anual-iv.md |
| 6 | Las voces del poder I | t2-captulo-6-las-voces-del-poder-i | docs/temporada-2/06-las-voces-del-poder-i.md |
| 7 | Las voces del poder II | t2-captulo-7-las-voces-del-poder-ii | docs/temporada-2/07-las-voces-del-poder-ii.md |
| 8 | Las voces del poder III | t2-captulo-8-las-voces-del-poder-iii | docs/temporada-2/08-las-voces-del-poder-iii.md |
| 9 | Informe anual europeo | t2-captulo-8-las-voces-del-poder-iii-5legn | docs/temporada-2/09-informe-anual-europeo.md |

### Temporada 3 — La tesis de inversión

| # | Lección | Fuente (slug) | Destino |
|---|---|---|---|
| 1 | Estructura de una tesis | t3-captulo-1-estructura-de-una-tesis-de-inversin-detalles-previos-a-la-valoracin | docs/temporada-3/01-estructura-de-una-tesis.md |
| 2 | Modelización I | t3-captulo-2-modelizacin-de-empresas-i | docs/temporada-3/02-modelizacion-i.md |
| 3 | Modelización II | t3-captulo-3-modelizacin-de-empresas-ii | docs/temporada-3/03-modelizacion-ii.md |
| 4 | Modelización III | t3-captulo-4-modelizacin-de-empresas-iii | docs/temporada-3/04-modelizacion-iii.md |
| 5 | Modelización IV | t3-captulo-5-modelizacin-de-empresas-iv | docs/temporada-3/05-modelizacion-iv.md |
| 6 | Valoración por DFC | t3-captulo-6-valoracin-por-dfc | docs/temporada-3/06-valoracion-por-dfc.md |
| 7 | Valoración por retornos | t3-captulo-7-valoracin-por-retornos-sobre-el-capital | docs/temporada-3/07-valoracion-por-retornos.md |

Base de la fuente: `https://www.capitalfaktoryresearch.com/el-origen-del-inversor/<slug>`
