---
type: adr
proyecto: analytics-knowledge-center
adr: ADR-002
estado: aceptado
fecha: 2026-11-29
tags: [adr]
---

# ADR-002: La App se construye con FastAPI + React, no con Streamlit

## Contexto
La guía proponía Streamlit con una capa de datos separada. La App es esencialmente un sitio de documentación: navegación entre dashboard, proyecto y modelo, URLs compartibles, markdown, Mermaid y búsqueda.

## Decisión
- Backend: FastAPI, que es la capa de datos (`/api/...`) y solo consulta Delta por el SQL warehouse (ver [[ADR-001-contenido-en-delta]]).
- Frontend: React, compilado en CI y servido como estáticos por el mismo FastAPI. Una sola Databricks App y un proceso, sin npm en runtime.

## Motivos
- Streamlit re-ejecuta el script en cada interacción. Se siente lento y poco maduro para un catálogo navegable.
- React resuelve de forma nativa el routing, Mermaid, el markdown saneado y el estado de UI.
- El banco tiene acceso a npm (confirmado por Luis el 2026-11-29).

## Consecuencias
- Hay dos lenguajes (Python y TypeScript) y un paso de build en CI.
- La API queda como contrato estable entre UI y datos, y se testea por separado.
- Las vistas del dashboard son una fila por proyecto, con un interruptor a la vista de una fila por modelo.

Aprobado por Luis el 2026-11-29.
