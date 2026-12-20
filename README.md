# azan

Azan — Prayer Companion desktop app: Windows installer releases for the in-app auto-updater (no source code).

Each GitHub Release contains:

- `Azan-Setup-<version>.exe` — the Windows installer
- `Azan-Setup-<version>.exe.blockmap` — differential download data
- `latest.yml` — update metadata read by the app (electron-updater)

Installed copies of Azan check the latest release here at startup and every few hours,
download new versions in the background, and install them on restart
(Settings → About → Software updates).
