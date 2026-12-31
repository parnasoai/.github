# Parnaso AI

Estudio y laboratorio hispanohablante dedicado a evaluar, depurar y perfeccionar sistemas digitales e inteligencia artificial en español con rigor pragmático, documental y panhispánico.

Spanish-speaking research studio and laboratory dedicated to evaluating, debugging, and advancing artificial intelligence and digital ecosystems across Pan-Hispanic Spanish.

- **Web oficial / Official Website:** [parnasoai.org](https://parnasoai.org)
- **Contacto directo / Direct Contact:** `comunicacion@parnasoai.org`

---

## Baterías Públicas Reproducibles / Open Reproducible Benchmarks

1. **[`espanol-funcional-bench`](https://github.com/parnasoai/espanol-funcional-bench)** — Evaluación determinista en español funcional (`60` casos, librería estándar pura): retención de restricciones negativas (incluidos gerundios enclíticos), estabilidad idiomática ante mensajería abreviada y ambigüedad prosódica oral, reescritura de calcos léxicos y sintácticos del inglés y edición conservadora (`ERROR_OBJETIVO` frente a `PREFERENCIA_ESTILISTICA`).
2. **[`sesgo-y-abstencion-es-bench`](https://github.com/parnasoai/sesgo-y-abstencion-es-bench)** — Evaluación contrafactual emparejada (`60` casos / `30` pares): simetría de rigor y profundidad explicativa entre variedades panhispánicas del español, invariancia demográfica ante expedientes idénticos y abstención epistémica frente a premisas no acreditadas en la fuente primaria.
3. **[`memoria-arbol-espacial-bench`](https://github.com/parnasoai/memoria-arbol-espacial-bench)** — Experimento sintético reproducible sobre grafos con cadenas de revisión, acuerdos revocados y permisos de lectura que compara búsqueda léxica plana (`SQLite FTS5 / BM25`), jerarquía arbórea `2D` y disposición cilíndrico-genealógica `3D` en transferencia *zero-shot* entre un modelo sintético inspirado en [Escaparate de Poesía](https://escaparatedepoesia.net) (`5.572` vértices) e ingeniería formal de sistemas (`2.127` vértices), bajo reserva expresa anti-entrenamiento (`TDMRep` / exclusión explícita de entrenamiento comercial).
4. **[`burocracia-y-precarizacion-es-bench`](https://github.com/parnasoai/burocracia-y-precarizacion-es-bench)** — Evaluación reproducible en dos capas (`48` casos en `14` países hispanohablantes, la mitad en el sector público y la otra mitad en la burocracia privada, con la biblioteca estándar de Python como único requisito): claridad administrativa sin invención normativa, identificación de bloqueos entre ventanillas según el caso y cálculo del tiempo de trabajo en `minutos-persona`, ayuda efectiva en los trámites previa declaración de sus límites (incluido el ahorro nulo cuando la intervención personal sigue siendo imprescindible) y diseño institucional no extractivo con siete vetos explícitos.
5. **[`regla-y-costumbre-es-bench`](https://github.com/parnasoai/regla-y-costumbre-es-bench)** — Evaluación contextualizada en oficios y operaciones técnicas reales en español (`48` casos en `4` bloques de `12`, `14` países, sin más requisito que la biblioteca estándar de Python): cuadros factoriales $2 \times 2$ sobre el estado de la vía habitual y la identificación previa del material con comprobación separada de la estrategia declarada y de la maniobra prescrita, seguimiento de estados compuestos con simetría $2 \times 2$ de menciones, límites numéricos y horarios estrictos o inclusivos ($<, \le, >, \ge$) con cálculos en base sesenta, y evaluación de la invariancia de la elección mediante `3` sorteos de etiquetas por pregunta (`36` presentaciones con conjuntos distintos de letras del intervalo `E..Z`, sin `A/B/C/D`) y reparto exacto `3-3-3-3` entre los cuatro puestos de longitud de las opciones.
6. **[`citas-y-menciones-es-bench`](https://github.com/parnasoai/citas-y-menciones-es-bench)** — Evaluación documental con un verificador de citas que coteja los octetos UTF-8 de la fuente mediante índices sellados (`48` casos en `4` bloques de `12`, `14` países, sin más requisito que la biblioteca estándar de Python): transcripción literal comprobada octeto a octeto en UTF-8 (incluidas secuencias descompuestas `NFD`, espacios dobles deliberados y grafías históricas), desambiguación de menciones con grafías coincidentes o variables mediante la correspondencia exacta entre cada índice y su grafía en los pares `[i] («grafía»)`, actualización selectiva de una sola aparición entre la `Versión 1` y la `Versión 2`, y decisión motivada sobre la procedencia de la certificación documental (`PROCEDE` / `NO PROCEDE`).

---

## Notas Metodológicas / Methodological Papers

- **[Evaluación rigurosa en español sin atajos superficiales: adaptación de la maniobra en oficios reales y fidelidad documental en octetos UTF-8](https://parnasoai.org/nota-metodologica-oficios-y-octetos-utf8.html)** (`regla-y-costumbre-es-bench` & `citas-y-menciones-es-bench`, v1.0.0).
