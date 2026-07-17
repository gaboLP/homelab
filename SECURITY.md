# Seguridad

## Postura de seguridad de este homelab

- **Sin puertos expuestos a internet.** Todos los servicios son accesibles únicamente vía [Tailscale](https://tailscale.com), lo que también resuelve la limitación de CGNAT del ISP sin necesidad de port forwarding.
- **Binding restringido:** los puertos de AdGuard Home están atados solo a la IP de Tailscale del NAS, no a `0.0.0.0`.
- **SSH solo con autenticación por llave**, login por contraseña deshabilitado.
- **Gestión de secretos:** cada servicio usa `.env` (nunca versionado) a partir de una plantilla `.env.example`. Ver `.gitignore`.
- **Escaneo automático de secretos** en cada push mediante Gitleaks (`.github/workflows/ci.yml`).
- **GitHub secret scanning + push protection** activos por ser repositorio público.

## Reportar un problema
Proyecto personal de portafolio, sin superficie de exposición pública real (todo detrás de VPN). Si detectas una mala práctica de configuración, abre un issue.
