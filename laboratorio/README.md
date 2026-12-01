# Laboratorio (Databricks Free Edition)

Entorno personal de pruebas, solo con repos mock. Free Edition es de uso no comercial.

## Recursos vivos

| Recurso | Valor |
| --- | --- |
| Perfil del CLI | `lab` (también es el perfil por defecto de `~/.databrickscfg`) |
| Catálogo / schema | `workspace` / `knowledge_center` |
| Volume | `/Volumes/workspace/knowledge_center/kc_raw` |
| Tablas | `kc_repos`, `kc_models`, `kc_docs`, `kc_lineage_edges` |
| SQL warehouse | `Serverless Starter Warehouse` (`361823c4b210c280`) |
| Job | `kc-indexer` (id `625301802248232`), target `dev` del bundle |
| App | `kc-lsanchezph` · https://kc-lsanchezph-2340185841916778.aws.databricksapps.com |
| SP publicador | `kc-lab-publisher` (id `74308702991933`, application id `f6501b41-1e51-45a3-9719-9bb548eef63d`). Secretos OAuth de 90 días en los GitHub Secrets de los mocks |
| Bundle | `/Workspace/Users/<tu usuario>/.bundle/analytics-knowledge-center/dev` |

Límites de Free Edition: 3 Apps (se apagan a las 24 h), 5 tareas de job concurrentes, un warehouse 2X-Small.

## Desplegar en el laboratorio

El repo principal ya no trae valores del entorno. En tu copia local existe
`.databricks/bundle/dev/variable-overrides.json` (no versionado) con:

```json
{
  "catalog": "workspace",
  "warehouse_id": "361823c4b210c280",
  "app_name": "kc-lsanchezph"
}
```

Si clonas el repo de nuevo, copia `variable-overrides.dev.json` de esta carpeta a
`analytics-knowledge-center/.databricks/bundle/dev/variable-overrides.json`. Luego:

```bash
tools/build_app.sh
databricks bundle deploy -t dev
databricks bundle run kc_app -t dev      # también enciende la App si se apagó a las 24 h
tools/reindexar.sh                        # reindexado completo
tools/rollout.sh luxitoppsai              # estado de los mocks
```

En un clon nuevo, el estado del bundle no está en local pero sí en el workspace: `bundle deploy`
lo recupera de ahí, así que no duplica el job ni la App. Si alguna vez se duplicaran, se enlazan
con `databricks bundle deployment bind kc_indexer 625301802248232 -t dev` y
`databricks bundle deployment bind kc_app kc-lsanchezph -t dev`.

## Rotar el secreto del SP publicador (cada 90 días)

```bash
databricks service-principal-secrets-proxy create 74308702991933 --lifetime 7776000s -o json --profile lab \
  | jq -r .secret | gh secret set DATABRICKS_CLIENT_SECRET -R luxitoppsai/<mock>
```

Repetir para cada mock y borrar el secreto anterior con `service-principal-secrets-proxy delete`.

## Historia

Hasta el 2026-12-01 el bundle tenía un target `lab` con estos valores fijos. Se migró a `dev`
(enlazando el job y la App existentes con `bundle deployment bind`) y se borró la carpeta
`.bundle/.../lab` del workspace.
