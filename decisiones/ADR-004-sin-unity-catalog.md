---
type: adr
proyecto: analytics-knowledge-center
adr: ADR-004
estado: aceptado
fecha: 2026-12-01
reemplaza: ADR-001
tags: [adr]
---

# ADR-004: Sin Unity Catalog; el repo central arma el índice y lo despliega dentro de la App

## Contexto
En el workspace del banco no se puede dar ningún permiso de Unity Catalog, ni al service
principal de la App ni a los de publicación o indexado. Por eso la App no lee las tablas `kc_*`
y nada puede escribir en el Volume `kc_raw`. La arquitectura de ADR-001 (Volume, job con file
arrival trigger, Delta y SQL Warehouse) depende de UC en sus tres tramos.

## Opciones evaluadas
- **A. Pedir los grants de UC:** descartada, porque no se puede de ningún modo.
- **B. La App consulta en nombre del usuario:** descartada, porque igual exige `SELECT` en UC.
- **C. Snapshot dentro de la App, armado por el job:** descartada, porque el job sigue
  dependiendo del Volume.
- **E. Índice en carpetas del workspace (`/Workspace/...`, con ACL de carpeta):** viable y sin
  redeploys. Queda como plan B.
- **D. El repo central arma el índice en GitHub Actions y lo despliega con la App:** elegida
  para probar.

## Decisión (D)
1. Un workflow del repo central `analytics-knowledge-center` (`kc-refresh`) hace todo:
   - Lista los repos del owner con el prefijo configurado (`coaa-`) y descarta los archivados.
   - Clona de cada uno solo `README.md` y `docs/` (clon parcial, sin blobs ajenos).
   - Corre el indexador existente (`build_records`) y escribe `app/data/index.json`.
   - Compila el frontend y despliega la App con el bundle (`bundle deploy` + `bundle run`).
2. Disparo: con un horario (red de seguridad), a mano (`workflow_dispatch`) y, si se quiere
   inmediatez, con un aviso opcional de cada repo `coaa-*` (`repository_dispatch`).
3. Si algún repo falla, no se escribe el índice ni se despliega: la App conserva el anterior.
4. La App carga `data/index.json` al arrancar y responde todo desde memoria, incluida la
   búsqueda. No usa SQL Warehouse ni recursos de UC.
5. `published_at` de un repo pasa a ser la fecha del último commit que tocó `README.md` o `docs/`.

## Consecuencias
- Desaparecen el Volume, las 4 tablas, `sql/ddl.sql`, el job `kc-indexer`, el file arrival
  trigger, el SQL Warehouse, el SP publicador por repo, los secrets en cada `coaa-*` y
  `tools/rollout.sh`. `kc-workflows` solo sobrevive si se usa el aviso opcional.
- Los repos `coaa-*` no necesitan ningún cambio para aparecer en el KC.
- Hace falta un token de GitHub con lectura de los repos `coaa-*`. Como no se permite una
  GitHub App (RFC §1), se usa un PAT de una cuenta de servicio o un token entregado por Vault.
  Es la nueva dependencia crítica.
- Cada actualización es un redeploy de la App (1–2 min). Con `concurrency` sin cancelar, dos
  disparos seguidos se encolan y el último gana.
- El índice ya no se puede consultar por SQL desde otras herramientas.
- La App tiene un límite de tamaño por archivo. Si `index.json` lo supera, se parte en un
  archivo por repo.
- Se pierde el botón «Actualizar ahora»: refrescar es correr el workflow. La App muestra la fecha
  del índice.

Aprobado por Luis el 2026-12-01 («vamos con la D para probar»). Ver RFC-001 §6.6.
