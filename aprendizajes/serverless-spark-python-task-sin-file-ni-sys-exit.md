---
type: learning
proyecto: analytics-knowledge-center
fecha: 2026-11-30
tags: [databricks, serverless, jobs]
---

# spark_python_task en serverless: sin `__file__` y `sys.exit(0)` falla el job

**Síntomas, en el job `kc-indexer` del laboratorio (Free Edition):**
1. `NameError: name '__file__' is not defined` al calcular rutas relativas al script.
2. Con la lógica funcionando bien, el run termina en `INTERNAL_ERROR` con `SystemExit: 0`.

**Causa:** en cómputo serverless, `spark_python_task` ejecuta el archivo en un entorno tipo notebook (IPython). No define `__file__` y trata cualquier `SystemExit`, incluso con código 0, como un fallo de la tarea.

**Solución:**
- Pasar la raíz del bundle como parámetro (`--root ${workspace.file_path}`) en lugar de usar `__file__`.
- No llamar a `sys.exit`. Para marcar el job en rojo, lanzar una excepción explícita (`RuntimeError`) solo cuando hay errores.

**Extra:** el file arrival trigger exige `wait_after_last_change_seconds >= 60`. La guía original proponía 30, y el API lo rechaza.
