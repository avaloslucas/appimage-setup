<div align="center">
  <img src="assets/banner.svg" alt="appimage-setup — Simple AppImage Manager for Linux" width="100%" />

  <br/><br/>

  [![Español](https://img.shields.io/badge/🇪🇸_Español-Leer_en_Español-1e293b?style=for-the-badge)](README.md)
  [![English](https://img.shields.io/badge/🇬🇧_English-Active-059669?style=for-the-badge)](README.en.md)

  <br/>
  <img src="https://img.shields.io/badge/Linux-Bash_CLI-334155?style=flat-square" alt="Bash CLI" />
  <img src="https://img.shields.io/badge/Verified-SHA--256-059669?style=flat-square" alt="SHA-256" />
  <img src="https://img.shields.io/badge/Zero_Daemons-Lightweight-0284c7?style=flat-square" alt="Zero Daemons" />
</div>

---

# appimage-setup

**Install, update from GitHub Releases, and cleanly uninstall Linux `.AppImage` apps in a single command** — with clean application menu icons and zero background daemons.

## ✨ What's New

- **Automatic cleanup of duplicate/versioned `.desktop` launchers & autostart sync:** when reinstalling or updating an app, automatically detects and removes stale/versioned `.desktop` launchers and outdated icons for the same app (by name or `StartupWMClass`), updates autostart entries, and removes older `.AppImage` files in `~/AppImages/`.
- **Faster native Bash core:** single-pass `awk` desktop metadata parser (`desktop_read_fields`), unified binary resolver (`resolve_desktop_appimage`), and direct uninstall by list number (`--uninstall <number>`).
- **Direct GitHub Releases install & update (`--install-github` / `--update`):** automatic architecture matching and fail-closed **SHA-256** verification.

## What It Does

- Keeps all your `.AppImage` files organized in `~/AppImages/` (customizable via `APPIMAGE_DIR`).
- Automatically extracts the official app icon and creates a clean desktop launcher (`~/.local/share/applications/`).
- Updates apps in **one command** from GitHub Releases while removing outdated `.AppImage` files.
- Uninstalls cleanly — removing the `.AppImage`, menu launcher, icon, and optionally offering to clean up app config and cache files.

## 2-Line Installation

```bash
curl -fL https://raw.githubusercontent.com/avaloslucas/appimage-setup/main/appimage-setup -o ~/.local/bin/appimage-setup
chmod +x ~/.local/bin/appimage-setup
```

*(Make sure `~/.local/bin` is in your `PATH`, or copy it to `/usr/local/bin/appimage-setup`).*

## Quick Examples

```bash
# Install a local .AppImage
appimage-setup --install ./MyApp.AppImage

# Move the file and set a custom menu name
appimage-setup --install ~/Downloads/MyApp-1.2.0-x86_64.AppImage --move --name "My App"

# Install or update directly from GitHub Releases (with SHA-256 verification)
appimage-setup --install-github avaloslucas/gnusync --name "GNUSync"
appimage-setup --update avaloslucas/popupclip --name "PopupClip"

# List installed AppImages
appimage-setup --list

# Uninstall by name, list number, or interactive menu
appimage-setup --uninstall MyApp
appimage-setup --uninstall 2
appimage-setup --uninstall
```

## ❤️ Support the Project

If `appimage-setup` saves you time on Linux and you'd like to support ongoing development, you can make a voluntary contribution:

[![Support via PayPal](https://img.shields.io/badge/Support_via_PayPal-00457C?style=for-the-badge&logo=paypal&logoColor=white)](https://paypal.me/lavalos84)

## License

© 2026 Dr. Lucas Serafín Ávalos. **All rights reserved.** See [LICENSE](LICENSE) for details.
