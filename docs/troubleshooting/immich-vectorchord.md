# Incidente: Immich en crashloop — "No vector extension found"

## Síntoma
El contenedor `immich_server` entraba en crashloop. `curl` devolvía `connection refused` vía Tailscale. UFW ya había sido descartado como causa.

## Diagnóstico
El log mostraba el error real, enmascarado como problema de red:
```
Error: No vector extension found. Available extensions: vchord, vector
```
El contenedor fallaba antes de poder abrir el puerto 2283 — por eso cualquier intento de conexión parecía un problema de red, cuando en realidad era un fallo de arranque de la base de datos.

## Causa raíz
Immich v3.x requiere la extensión VectorChord activa en Postgres (reemplazó a `pgvecto.rs`). La imagen tenía la extensión disponible pero nunca fue creada — típico cuando el volumen de datos ya existía de un intento previo, ya que Postgres solo ejecuta su inicialización la primera vez que ve un volumen vacío.

## Resolución
1. Se recreó el proyecto con volúmenes limpios.
2. Se fijó explícitamente la imagen `ghcr.io/immich-app/postgres:14-vectorchord0.4.3-pgvectors0.2.0`.
3. Se verificó en logs la línea `Creating VectorChord extension` antes de que el servidor quedara disponible.

## Aprendizaje
Un error de conexión no siempre es de red — revisar el log completo del contenedor antes de tocar firewall/puertos ahorra tiempo de diagnóstico.
