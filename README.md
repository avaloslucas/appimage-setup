# appimage-setup

Utilidad CLI en Bash para **instalar, gestionar y desinstalar archivos `.AppImage`** en Linux de forma limpia y ordenada, integrándolos al menú del sistema sin depender de demonios en segundo plano.

## Novedades de la última versión

- **Instalación y actualización directa desde GitHub Releases (`--install-github` / `--update`):** descarga automáticamente el `.AppImage` compatible con la arquitectura del equipo (`x86_64`/`amd64` o `arm64`/`aarch64`) solo desde hosts HTTPS confiables de GitHub, valida cabecera ELF y realiza verificación criptográfica **SHA-256** (*fail-closed* si el release incluye `.sha256` o `SHA256SUMS`).
- **Limpieza automática de versiones anteriores:** al actualizar o reinstalar una app con nuevo nombre de versión (ej. `v1.4.0` → `v1.5.0`), elimina automáticamente el `.AppImage` previo en `~/AppImages/`.
- **Resolución de enlaces simbólicos (symlinks) en `.desktop`:** además de `.DirIcon`, resuelve recursivamente cadenas de symlinks en archivos `.desktop` internos usando `find -L`.

## Características principales

- Organiza tus aplicaciones en `~/AppImages/` (configurable mediante `APPIMAGE_DIR`).
- Extrae automáticamente el ícono oficial del `.AppImage` y lo guarda en `~/.local/share/icons/appimage-setup/`.
- Genera entradas `.desktop` limpias en `~/.local/share/applications/` con el nombre real de la aplicación.
- Permite listar los `.AppImage` instalados y **desinstalar limpiamente** (borrando el `.AppImage`, el `.desktop`, el ícono y ofreciendo limpieza opcional de configuración, caché y datos temporales).

## Instalación

```bash
curl -fL https://raw.githubusercontent.com/avaloslucas/appimage-setup/main/appimage-setup -o ~/.local/bin/appimage-setup
chmod +x ~/.local/bin/appimage-setup
```

*(Asegurate de tener `~/.local/bin` en tu `PATH`, o copialo en `/usr/local/bin/appimage-setup`).*

## Uso

```bash
# Instalar un .AppImage local (copiándolo a ~/AppImages/)
appimage-setup --install ./MiAplicacion.AppImage

# Instalar moviendo el archivo y definiendo un nombre personalizado en el menú
appimage-setup --install ~/Descargas/MiApp-1.2.0-x86_64.AppImage --move --name "Mi App"

# Instalar o actualizar directamente desde el último Release de GitHub (con verificación SHA-256)
appimage-setup --install-github avaloslucas/gnusync --name "GNUSync"
appimage-setup --update avaloslucas/popupclip --name "PopupClip"

# Listar los .AppImage instalados
appimage-setup --list

# Desinstalar por nombre o mediante menú interactivo
appimage-setup --uninstall MiApp
appimage-setup --uninstall

# Ver ayuda completa
appimage-setup --help
```

## Apoyar el proyecto

Si esta herramienta te ahorra tiempo en Linux y querés apoyar su desarrollo, podés hacer una contribución voluntaria:

[![Contribuir con PayPal](https://img.shields.io/badge/Contribuir-PayPal-00457C?style=for-the-badge&logo=paypal&logoColor=white)](https://paypal.me/lavalos84)

## Licencia

© 2026 Dr. Lucas Serafín Ávalos. **Todos los derechos reservados.** Ver el archivo [LICENSE](LICENSE) para más detalles.
