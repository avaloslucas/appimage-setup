<div align="center">
  <img src="assets/banner.svg" alt="appimage-setup — Gestor simple de AppImages en Linux" width="100%" />

  <br/><br/>

  [![Español](https://img.shields.io/badge/🇪🇸_Español-Activo-059669?style=for-the-badge)](README.md)
  [![English](https://img.shields.io/badge/🇬🇧_English-Read_in_English-1e293b?style=for-the-badge)](README.en.md)

  <br/>
  <img src="https://img.shields.io/badge/Linux-Bash_CLI-334155?style=flat-square" alt="Bash CLI" />
  <img src="https://img.shields.io/badge/Verificación-SHA--256-059669?style=flat-square" alt="SHA-256" />
  <img src="https://img.shields.io/badge/Sin_demonios-100%25_Ligero-0284c7?style=flat-square" alt="Sin demonios" />
</div>

---

# appimage-setup

**Instalá, actualizá desde GitHub Releases y desinstalá aplicaciones `.AppImage` en Linux en un solo comando**, con su ícono limpio en el menú del sistema y sin ningún servicio corriendo en segundo plano.

## ✨ Novedades de la última versión

- **Limpieza automática de lanzadores `.desktop` duplicados/versionados y sincronización de autostart:** al reinstalar o actualizar una app, detecta y elimina lanzadores `.desktop` e íconos obsoletos de la misma aplicación (incluyendo variantes versionadas por nombre o `StartupWMClass`), actualiza el inicio automático y borra todos los `.AppImage` previos en `~/AppImages/`.
- **Más rápido y limpio en Bash nativo:** lectura de metadatos `.desktop` en una sola pasada de `awk` (`desktop_read_fields`), resolución unificada de binarios (`resolve_desktop_appimage`) y desinstalación directa por número (`--uninstall <número>`).
- **Instalación y actualización desde GitHub Releases (`--install-github` / `--update`):** descarga automática para tu arquitectura y verificación criptográfica **SHA-256** (*fail-closed*).

## ¿Qué resuelve?

- Guarda tus `.AppImage` ordenados en `~/AppImages/` (configurable con `APPIMAGE_DIR`).
- Extrae el ícono oficial y crea un acceso directo limpio en el menú de aplicaciones (`~/.local/share/applications/`).
- Permite **actualizar en un comando** desde GitHub Releases borrando el `.AppImage` viejo automáticamente.
- Permite **desinstalar sin dejar basura** (borra el `.AppImage`, el lanzador, el ícono y pregunta si deseás limpiar configuración y caché).

## Instalación en 2 líneas

```bash
curl -fL https://raw.githubusercontent.com/avaloslucas/appimage-setup/main/appimage-setup -o ~/.local/bin/appimage-setup
chmod +x ~/.local/bin/appimage-setup
```

*(Asegurate de tener `~/.local/bin` en tu `PATH`, o copialo a `/usr/local/bin/appimage-setup`).*

## Ejemplos rápidos de uso

```bash
# Instalar un .AppImage descargado localmente
appimage-setup --install ./MiAplicacion.AppImage

# Instalar moviendo el archivo y eligiendo nombre en el menú
appimage-setup --install ~/Descargas/MiApp-1.2.0-x86_64.AppImage --move --name "Mi App"

# Instalar o actualizar directo desde GitHub Releases (con verificación SHA-256)
appimage-setup --install-github avaloslucas/gnusync --name "GNUSync"
appimage-setup --update avaloslucas/popupclip --name "PopupClip"

# Ver qué AppImages tenés instalados
appimage-setup --list

# Desinstalar por nombre, número del listado o menú interactivo
appimage-setup --uninstall MiApp
appimage-setup --uninstall 2
appimage-setup --uninstall
```

## ❤️ Apoyar el proyecto

Si esta herramienta te ahorra tiempo en Linux y querés apoyar su desarrollo, podés hacer una contribución voluntaria:

[![Contribuir con PayPal](https://img.shields.io/badge/Contribuir_con_PayPal-00457C?style=for-the-badge&logo=paypal&logoColor=white)](https://paypal.me/lavalos84)

## Licencia

© 2026 Dr. Lucas Serafín Ávalos. **Todos los derechos reservados.** Ver el archivo [LICENSE](LICENSE) para más detalles.
