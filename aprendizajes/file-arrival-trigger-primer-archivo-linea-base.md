---
type: learning
proyecto: analytics-knowledge-center
fecha: 2026-11-30
tags: [databricks, jobs, file-arrival]
---

# El file arrival trigger ignora el primer archivo tras crear el job

**Síntoma:** se creó un job con file arrival trigger sobre `/Volumes/workspace/knowledge_center/kc_raw/_inbox/` y en seguida se subió una señal. Pasaron 10 minutos sin ninguna ejecución, sin error y con `trigger_state` en null.

**Causa:** la primera evaluación del trigger toma como línea base los archivos que ya existen. Un archivo que llega antes o durante esa evaluación no cuenta como "nuevo". Tampoco disparan los archivos que sobrescriben uno con el mismo nombre.

**Evidencia:** una segunda señal subida 11 minutos después disparó el job (`trigger: FILE_ARRIVAL`) en unos 2 minutos.

**Cómo aplicar:**
- Desplegar el job antes de la primera publicación.
- Usar nombres de señal únicos (`<repo>__<sha>.json`).
- Tener el modo `--full` para recuperar señales perdidas.

En Free Edition funciona sobre un Volume **administrado**, aunque en la comunidad se dice que solo funciona con volumes externos.
