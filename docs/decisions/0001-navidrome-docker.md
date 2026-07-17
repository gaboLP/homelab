# ADR 0001: Contenedorizar Navidrome

**Estado:** Aceptado · **Fecha:** 2026-07-16

## Contexto
Navidrome fue el primer servicio del homelab, instalado de forma nativa en MX Linux con un script de arranque propio para SysVInit. Al sumar AdGuard Home e Immich sobre Docker Compose, el stack quedó con dos mecanismos de despliegue distintos.

## Decisión
Migrar Navidrome a Docker Compose, reutilizando la base de datos y biblioteca existentes como volúmenes en vez de reinstalar desde cero.

## Consecuencias
- Un solo mecanismo de despliegue (`docker compose up -d`) para los 3 servicios.
- Se elimina el script de arranque nativo; `restart: unless-stopped` maneja la recuperación tras reinicios.
- Symfonium sigue sincronizando sin cambios, mismo puerto (4533).
