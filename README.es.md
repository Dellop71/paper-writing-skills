# Skills de escritura académica

[English](README.md) · [中文](README.zh.md) · [Español](README.es.md)

Dos marcos de escritura para artículos empíricos, empaquetados como *agent skills* (`SKILL.md` + `manifest.yaml`). Cada skill se distribuye en inglés (`SKILL.md`) y en chino (`SKILL.zh.md`): `SKILL.md` es la entrada por defecto y cualquier agente que lea ese archivo puede usarlo. También funcionan como especificaciones de escritura, sin necesidad de herramientas.

| Skill | Qué resuelve | Origen |
|---|---|---|
| [`discussion-writing`](discussion-writing/SKILL.md) | Cómo escribir la discusión: reformulación de hallazgos → diálogo con la literatura (apoyo / conflicto) → implicaciones teóricas → implicaciones prácticas → limitaciones y trabajo futuro | Elaborado a partir de un marco de «resultados en diálogo con la literatura», con un registro de evidencia y reglas de citación |
| [`introduction-writing`](introduction-writing/SKILL.md) | Cómo escribir la introducción: seis párrafos argumentativos (antecedentes / revisión de literatura / objetivos, contenido y aportes / hallazgos / valor / organización) + 5 puntos de control + 6 fallos frecuentes | *Ocho lecciones sobre escritura de artículos empíricos*, lección 3, «Cómo escribir una introducción» (escaneo de 12 páginas, transcrito página por página) |

## Tres reglas comunes a ambos skills

1. Usar únicamente los resultados y la literatura que aporta el autor. Nada de material externo.
2. Toda afirmación debe remitir a una figura, tabla o estadístico del artículo, o a una fuente concreta proporcionada. Si no puede, se marca `[verify]`.
3. Nunca elevar la afirmación del autor: correlación no es causalidad, un sitio no es una población.

## Por qué el skill de discusión empieza con un registro de evidencia

La mayoría de las discusiones fallan por una sola razón: el artículo se compara con literatura que no ha leído de cerca y rellena los huecos con «estudios han demostrado». Por eso el skill exige una tabla de evidencia —resultado → fuente → relación → lectura en una línea— antes de escribir prosa. La columna `relación` admite exactamente cuatro valores: **apoyo / conflicto / complemento / sin contraparte**. Los resultados sin contraparte se describen; no se fuerzan a un diálogo.

La sección de conflicto es la de mayor riesgo, así que está pautada: enunciar la diferencia sin adornos, ofrecer dos o tres explicaciones candidatas de cuatro familias admisibles (muestra, medición, identificación, condición de frontera) y después comprometerse con una, o decir explícitamente que los datos no permiten separarlas.

## Por qué el skill de introducción se organiza en seis párrafos

La tesis central de la lección original es que una introducción es una argumentación, no una descripción. Cada párrafo cumple una función distinta y dos costuras deben encajar: la última frase de los antecedentes con la primera de la revisión, y la última de la revisión con la primera de los objetivos. El skill hace explícitas esas costuras para poder verificarlas.

## Instalación (opcional)

Cualquier agente que cargue `SKILL.md` los reconocerá. Para DeepSeek Harness:

```bash
cp -r discussion-writing introduction-writing ~/.dsh/skills/
```

También puede usarse sin instalar: entregue `SKILL.md` a un modelo como especificación, o utilice las listas de verificación manualmente.

## Uso

- Discusión: *«Usa el skill discussion-writing para redactar la sección 4. Aquí están mis tablas de resultados y las referencias».*
- Introducción: *«Reescribe mi introducción siguiendo la estructura de seis párrafos de introduction-writing».*
- Auditoría: pegue una sección existente y pida que recorra la lista de verificación punto por punto.

## Cargar la versión en chino por defecto

`SKILL.md` es el punto de entrada por defecto, así que los agentes cargan el texto en inglés. Para que el chino sea el predeterminado, intercambie los nombres dentro de la carpeta del skill:

```bash
cd ~/.dsh/skills/discussion-writing
mv SKILL.md SKILL.en.md      # conserva el inglés con otro nombre
mv SKILL.zh.md SKILL.md      # el chino pasa a ser la entrada por defecto
```

**El orden importa.** Si ejecuta `mv SKILL.zh.md SKILL.md` primero, sobrescribe el archivo en inglés y lo pierde. Para eliminarlo: `rm SKILL.md && mv SKILL.zh.md SKILL.md`.

`manifest.yaml` no cambia: declara nombre y descripción, no nombres de archivo. Repita el proceso en cada carpeta (`discussion-writing`, `introduction-writing`).

## Licencia

MIT
