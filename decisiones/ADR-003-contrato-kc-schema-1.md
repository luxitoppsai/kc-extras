---
type: adr
proyecto: analytics-knowledge-center
adr: ADR-003
estado: aceptado
fecha: 2026-11-29
tags: [adr, contrato]
---

# ADR-003: Contrato de documentación kc_schema 1

## Decisión
El contrato se adapta a cómo son hoy los repos coaa-*, en vez de forzarlos al de la guía:
- Cada subcarpeta de `docs/` con `metadata_model.json`, `lineage/` o `technical/` es un modelo; `model_id` = nombre de la carpeta tal cual.
- `metadata_model.json` es la ficha del modelo, con `project`, `battlefield` (5 valores), `model_name` y `status` como campos obligatorios. Esquema: `contract/metadata_model.schema.json`.
- `lineage/lineage.md` lleva un front matter `steps: [{phase, inputs, output}]` para dibujar el grafo de dependencias entre tablas. El formato heredado (sin front matter) se infiere del Mermaid con `confidence = inferido`.
- `kc_lineage_edges` reemplaza a `kc_table_usage` de la guía.

## Motivo
Pocos cambios en los ~60 repos existentes. El JSON es dato estructurado. El linaje por aristas permite el linaje del modelo, del proyecto, el global y el inverso, que Luis pidió tras ver la maqueta.

## Consecuencia
La skill de autodocumentación debe emitir `kc_schema: 1` en el JSON y el front matter `steps` en el linaje. Los repos antiguos siguen funcionando con menor confianza en el linaje.

Detalle: RFC-001 §5.4. Ver [[ADR-001-contenido-en-delta]], [[ADR-002-fastapi-react]].
