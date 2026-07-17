# Arquitectura

```mermaid
graph TD
    Internet["Internet (CGNAT, sin IP pública)"]
    TS["Tailscale — VPN mesh"]
    Internet -.->|Sin puertos abiertos| TS

    subgraph NAS["MX Linux (SysVinit, sin systemd)"]
        Navidrome["Navidrome :4533"]
        AdGuard["AdGuard Home :80 (bind Tailscale)"]
        Immich["Immich Server :2283"]
        PG[("Postgres + VectorChord")]
        Immich --> PG
    end

    TS --> NAS
    Symfonium["Symfonium (cliente Subsonic)"] --> TS
    Dispositivos["Dispositivos de la red"] -->|DNS| AdGuard
```

## Decisiones de diseño

- **SysVinit, sin systemd:** el daemon de Docker se registra vía `init.d`; cada contenedor usa `restart: unless-stopped` para recuperarse solo tras un reinicio.
- **Navidrome migrado de nativo a Docker** (ver ADR 0001).
- **AdGuard vía Tailscale, no expuesto directo:** evita depender del firewall del router, inviable de todas formas por CGNAT. Los puertos además están vinculados solo a la IP de Tailscale, no a todas las interfaces.
- **Un compose por servicio:** aísla fallos entre servicios.
- **Postgres + VectorChord:** requerido por Immich para búsqueda semántica de fotos por IA.
