# Homelab

![CI](https://github.com/gaboLP/homelab/actions/workflows/ci.yml/badge.svg)

Servidor casero autoalojado sobre **MX Linux (SysVinit, sin systemd)**. Empezó como un servidor de música y creció orgánicamente a un stack de 3 servicios, todo administrado por SSH con autenticación por llave.

## Cómo llegué aquí

1. **Navidrome** — biblioteca de música propia accesible desde cualquier lugar. Se instaló primero de forma nativa; luego se migró a Docker Compose para unificar el despliegue con el resto del stack (ver `docs/decisions/0001-navidrome-docker.md`). Cliente: [Symfonium](https://symfonium.app).
2. **AdGuard Home** — bloqueo de anuncios a nivel de red. La conexión está detrás de **CGNAT** (sin IP pública), así que en vez de exponer el DNS a internet se usó **Tailscale** como VPN mesh: acceso remoto sin abrir un solo puerto.
3. **Immich** — backup y gestión de fotos/video, alternativa self-hosted a Google Photos.

## Servicios

| Servicio | Descripción | Puerto | Acceso |
|---|---|---|---|
| [Navidrome](https://www.navidrome.org) | Streaming de música personal | 4533 | Symfonium |
| [AdGuard Home](https://adguard.com/adguard-home/overview.html) | DNS con bloqueo de anuncios | 53 / 80 | Tailscale |
| [Immich](https://immich.app) | Backup de fotos con búsqueda por IA | 2283 | Web / apps móviles |

## Red y seguridad

- Sin puertos expuestos a internet — todo pasa por [Tailscale](https://tailscale.com), lo que también resuelve el CGNAT del ISP.
- Los puertos de AdGuard Home están vinculados exclusivamente a la IP de Tailscale del NAS, no a todas las interfaces de red.
- SSH solo con llaves, login por contraseña deshabilitado.
- Secretos fuera del repo (solo Immich vía `.env`, ignorado por git). Ver `.gitignore` y `SECURITY.md`.

## Stack técnico
Docker Compose por servicio · Postgres + VectorChord · Tailscale · MX Linux (SysVinit)

## Documentación
- [`docs/architecture.md`](docs/architecture.md)
- [`docs/decisions/`](docs/decisions/) — decisiones técnicas (ADR)
- [`docs/troubleshooting/`](docs/troubleshooting/)
- [`SECURITY.md`](SECURITY.md)

## Uso
Cada carpeta tiene su `docker-compose.yml` (y `.env.example` si el servicio lo requiere):
```bash
docker compose up -d
```
