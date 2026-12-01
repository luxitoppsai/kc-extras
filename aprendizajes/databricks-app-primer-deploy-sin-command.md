---
type: learning
proyecto: analytics-knowledge-center
fecha: 2026-11-30
tags: [databricks, apps, bundles, github-cli]
---

# El primer despliegue de una Databricks App falla con "No command to run"

**Síntoma:** al correr `databricks bundle run kc_app` sobre una App recién creada, el primer despliegue terminó en FAILED con "No command to run and no Python file found. Please add a 'command' field to your app.yml file". El comando estaba declarado en `config.command` del bundle, no en un `app.yaml`.

**Causa:** al arrancar el cómputo de una App nueva, Databricks hace un despliegue automático antes de que la configuración del bundle (`config.command`) quede aplicada. `bundle run` detecta el fallo y vuelve a desplegar; ese segundo intento sale bien y los siguientes también.

**Cómo actuar:** si el primer `bundle run` muestra el error pero termina en "App started successfully", no hay nada que arreglar. Revisarlo con `databricks apps list-deployments <app>`.

## Relacionado: `gh api` con 404

Con un 404, `gh api ... -q .path` escribe el cuerpo JSON del error en stdout. Si el script decide por la salida y no por el código de salida, cree que el archivo existe. En `tools/rollout.sh` se usa `gh api ... --silent && echo si`.

## Relacionado: `sync.include` del bundle con `src/**`

Un `include: [src/**]` en `sync` del bundle también captura carpetas `src/` anidadas, por ejemplo las de `frontend/node_modules/*/src`, aunque `node_modules/` esté en `.gitignore`. Se subieron 911 archivos de más. Lo versionado ya se sincroniza: en `include` solo va lo que está ignorado y hace falta (aquí `app/static/**`).

## Relacionado: Mermaid 12 recorta nombres largos

Mermaid calcula bien el ancho del `foreignObject` de la etiqueta, pero fija `max-width: 120px` en el `div` interno, y los nombres de tabla sin espacios se parten en líneas que no se ven. `flowchart.htmlLabels: false` no cambió nada. Se arregla con CSS: `.mermaid foreignObject > div { max-width: none; width: 100%; white-space: nowrap }`.
