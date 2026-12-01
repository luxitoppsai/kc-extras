# kc-extras

Material de apoyo del **Knowledge Center de Analytics** que **no** forma parte del entregable para
la empresa. El entregable son los repos `analytics-knowledge-center` (App, job, bundle, docs) y
`kc-workflows` (workflow de publicación). Aquí queda el resto: el diseño y las decisiones, la
maqueta, los aprendizajes y la configuración del laboratorio personal.

| Carpeta | Contenido |
| --- | --- |
| [`diseno/RFC.md`](diseno/RFC.md) | RFC-001: contrato, decisiones y resultados de cada fase (0 a 4), con las preguntas de gobierno G1–G4 |
| [`diseno/GUIA.md`](diseno/GUIA.md) | Especificación de origen ("Knowledge Center de Analytics: guía de implementación") |
| [`diseno/maqueta/`](diseno/maqueta/) | Maqueta clicable aprobada (tema claro). También publicada como artifact |
| [`decisiones/`](decisiones/) | ADR-001 contenido en Delta, ADR-002 FastAPI + React, ADR-003 contrato `kc_schema 1` |
| [`aprendizajes/`](aprendizajes/) | Problemas no obvios y su causa raíz (file arrival trigger, serverless sin `__file__`/`sys.exit`, primer deploy de Apps, `sync.include`, Mermaid) |
| [`laboratorio/`](laboratorio/) | Cómo está montado el laboratorio (Databricks Free Edition) y cómo desplegar ahí |
| [`PROJECT.md`](PROJECT.md) | Puente al vault de Obsidian |

## Repos relacionados

| Repo | Qué es | ¿Va a la empresa? |
| --- | --- | --- |
| `luxitoppsai/analytics-knowledge-center` | App, job, bundle, contrato, herramientas y documentación | Sí |
| `luxitoppsai/kc-workflows` | Workflow reutilizable `publish-docs` | Sí |
| `luxitoppsai/coaa-mock-completo` | Repo de ejemplo con contrato v1 completo | No (prueba) |
| `luxitoppsai/coaa-mock-multimodelo` | Repo de ejemplo con 4 modelos y linaje heredado (Mermaid) | No (prueba) |
| `luxitoppsai/coaa-mock-desordenado` | Repo de ejemplo con errores a propósito (JSON inválido, sin README, estados fuera de catálogo) | No (prueba) |
| `luxitoppsai/coaa-mock-sinworkflow` | Repo sin workflow, para probar `tools/rollout.sh` (tiene el PR #1 abierto) | No (prueba) |
| `luxitoppsai/kc-extras` | Este repo | No |

Los mocks se regeneran con `tests/gen_mocks.py` del repo principal
(`python3 tests/gen_mocks.py <destino>`).
