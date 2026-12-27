# appimage-setup

Utilidad CLI en Bash para **instalar, gestionar y desinstalar archivos `.AppImage`** en Linux de forma limpia y ordenada, integrándolos al menú del sistema sin depender de demonios en segundo plano.

## Novedades de la última versión

- **Optimización y refactorización en Bash nativo:** nueva lectura de metadatos `.desktop` en una sola pasada de `awk` (`desktop_read_fields`), resolución unificada de binarios (`resolve_desktop_appimage`) y sustitución de subprocesos `tr`/`sed` por expansiones nativas (`${s,,}`, `trim_ws`, `strip_appimage_ext`) para acelerar `--list`, `--install` y `--uninstall`.
- **Desinstalación directa por número (`--uninstall <número>`):** desinstalación rápida indicando el número del listado de `appimage-setup --list` (ej. `appimage-setup --uninstall 2`), con desambiguación prioritaria y deduplicación automática entre `.desktop` y `.AppImage` sueltos.
- **Instalación y actualización desde GitHub Releases (`--install-github` / `--update`):** descarga automática compatible con la arquitectura del equipo, verificación criptográfica **SHA-256** (*fail-closed*) y limpieza automática de versiones anteriores.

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

# Desinstalar por nombre, número del listado o mediante menú interactivo
appimage-setup --uninstall MiApp
appimage-setup --uninstall 2
appimage-setup --uninstall

# Ver ayuda completa
appimage-setup --help
```

## Apoyar el proyecto

Si esta herramienta te ahorra tiempo en Linux y querés apoyar su desarrollo, podés hacer una contribución voluntaria:

[![Contribuir con PayPal](https://img.shields.io/badge/Contribuir-PayPal-00457C?style=for-the-badge&logo=paypal&logoColor=white)](https://paypal.me/lavalos84)

## Licencia

© 2026 Dr. Lucas Serafín Ávalos. **Todos los derechos reservados.** Ver el archivo [LICENSE](LICENSE) para más detalles.
