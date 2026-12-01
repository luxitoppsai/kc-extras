---
type: adr
proyecto: analytics-knowledge-center
adr: ADR-001
estado: aceptado
fecha: 2026-11-29
tags: [adr]
---

# ADR-001: El contenido de la documentación se guarda en Delta; la App no lee el Volume

## Contexto
La guía de implementación proponía guardar en Delta solo metadatos y que la App leyera los `.md` del UC Volume `kc_raw`. El workflow borraba la carpeta del repo (`fs rm -r`) antes de copiar.

## Decisión
- El workflow publica en `kc_raw/<repo>/<sha>/` (carpeta nueva por commit, sin borrar la anterior) y deja la señal en `_inbox/`.
- El indexador guarda metadatos **y contenido** (`kc_docs.content`) en Delta con `MERGE`, y limpia snapshots viejos del Volume.
- La App solo consulta Delta mediante el SQL warehouse.

## Motivos
1. Sin ventana vacía: el cambio es atómico (MERGE), la App nunca ve un repo a medio publicar.
2. La App necesita un solo recurso (warehouse) y menos permisos (no lee el Volume).
3. La búsqueda global (fase 4) sale con SQL sobre el contenido.
4. El volumen es chico (~60 repos × ~3 modelos × ~5 archivos ≈ 1.000 `.md` pequeños).

## Consecuencias
- El Volume pasa a ser solo una zona de aterrizaje. Si un repo falla al indexar, su versión anterior sigue visible.
- Hay que definir la retención de snapshots en el Volume (propuesta: conservar el último procesado).
- Las imágenes referenciadas en los `.md` no caben bien en Delta: se resuelven en la fase 3. Opciones: omitirlas con un aviso o servirlas desde el Volume.

Aprobado por Luis el 2026-11-29. Ver [[analytics-knowledge-center]], RFC-001 §4.
