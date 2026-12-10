# Titan Desktop

Desktop companion for [titan.tf](https://titan.tf), the Team Fortress 2 community servers.

- Pre-installs and updates Titan's custom content (materials, models, sounds, maps), so joining a Titan server needs no downloads.
- Manages your TF2 `custom` folder: enable, disable, back up and restore HUDs, hitsounds, skins and maps.
- Lists live Titan servers and launches TF2 or connects in one click.
- Updates itself in the background (every update is signature-checked).

## Download

**[Download the latest release](https://github.com/titantf/titan-desktop/releases/latest)** (Windows 10/11, x64):

- `Titan.Desktop_<version>_x64-setup.exe`: recommended installer (installs for your user, no admin rights needed).
- `Titan.Desktop_<version>_x64_en-US.msi`: MSI package for managed or per-machine installs.

The installers are not code-signed yet, so Windows SmartScreen may show "Windows protected your PC" on first run: choose **More info**, then **Run anyway**. You can check a download against `SHA256SUMS` in the release:

```powershell
Get-FileHash .\Titan.Desktop_0.1.0_x64-setup.exe -Algorithm SHA256
```

This repository hosts release downloads only; the app's source lives in Titan's main repository.
