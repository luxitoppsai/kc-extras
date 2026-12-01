# Laboratorio (Databricks Free Edition)

Entorno personal de pruebas, solo con repos mock. Free Edition es de uso no comercial.

## Recursos vivos

| Recurso | Valor |
| --- | --- |
| Perfil del CLI | `lab` (también es el perfil por defecto de `~/.databrickscfg`) |
| App | `kc-lsanchezph` · https://kc-lsanchezph-2340185841916778.aws.databricksapps.com (sin recursos de datos) |
| Bundle | `/Workspace/Users/<tu usuario>/.bundle/analytics-knowledge-center/dev` |
| Repos indexados | `luxitoppsai/coaa-mock-*` (prefijo `coaa-mock`) |

Restos de la arquitectura anterior (con Unity Catalog), que ya no usa nada y se pueden borrar:
schema `workspace.knowledge_center` (Volume `kc_raw` y tablas `kc_*`), el SP `kc-lab-publisher`
(id `74308702991933`) y los workflows `publish-docs.yml` de los mocks (apuntan a `kc-workflows@v1`).
El job `kc-indexer` ya se borró con el `bundle deploy` del 2026-12-01.

Límites de Free Edition: 3 Apps, que se apagan a las 24 h.

## Desplegar en el laboratorio

En tu copia local existe `.databricks/bundle/dev/variable-overrides.json` (no versionado) con
`{"app_name": "kc-lsanchezph"}`. Si clonas el repo de nuevo, copia `variable-overrides.dev.json`
de esta carpeta ahí. Luego, desde `analytics-knowledge-center/`:

```bash
tools/build_index.sh luxitoppsai coaa-mock   # usa tu gh local
tools/build_app.sh
databricks bundle deploy -t dev --profile lab
databricks bundle run kc_app -t dev --profile lab   # también enciende la App si se apagó
```

El workflow `kc-refresh` no corre en el repo público: no tiene la variable `DATABRICKS_HOST`. Para
probarlo en GitHub contra el laboratorio harían falta los secrets `KC_GITHUB_TOKEN` (lectura de los
mocks privados) y las credenciales de un SP de despliegue del laboratorio.

Si la App se duplicara, se enlaza con
`databricks bundle deployment bind kc_app kc-lsanchezph -t dev`.

## Historia

Hasta el 2026-12-01 el bundle tenía un target `lab` con estos valores fijos. Se migró a `dev`
(enlazando el job y la App existentes con `bundle deployment bind`) y se borró la carpeta
`.bundle/.../lab` del workspace.

El 2026-12-01 se cambió a la arquitectura sin Unity Catalog (RFC §6.6, ADR-004): la App ya no usa
el warehouse ni las tablas, y el job `kc-indexer` se eliminó.
