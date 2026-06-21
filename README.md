# WinCleaner Pro

![Dashboard](docs/screenshot_dashboard_win11.png)
![License](https://img.shields.io/badge/License-MIT-blue)
![.NET](https://img.shields.io/badge/.NET-8.0-512BD4)

Professional Windows maintenance suite built with **C# WPF (.NET 8)**. Cleans, debloats, backs up, and optimizes Windows 10/11 systems. Freemium model — free core features + Premium lifetime license.

## Features

| Module | Free | Premium |
|--------|------|---------|
| Dashboard (system info, WMI) | ✓ | ✓ |
| Disk Cleanup (Recycle Bin, Temp, Prefetch, etc.) | ✓ | ✓ |
| Debloat Appx (Xbox, Bing, Outlook, Extra Apps) | ✓ | ✓ |
| Debloat Advanced (Cortana, Telemetry, OneDrive, BitLocker, Search Ads) | ✓ | ✓ |
| System Restore & Backup | | ✓ |
| Debloat Premium (Copilot, Weather/Widgets, Recall) | | ✓ |
| System Optimization (SSD, RAM, PageFile, Explorer) | | ✓ |

## Screenshots

| Dashboard | Cleaning | Debloat |
|---|---|---|
| ![Dashboard](docs/screenshot_dashboard_win11.png) | ![Cleaning](docs/screenshot_cleaning.png) | ![Debloat](docs/screenshot_debloat.png) |

| Optimize | Restore | Settings |
|---|---|---|
| ![Optimize](docs/screenshot_optimize.png) | ![Restore](docs/screenshot_restore.png) | ![Settings](docs/screenshot_settings.png) |

## Download

Download the latest `WinCleaner.exe` from the [Releases](https://github.com/ruja71/WinCleaner_Pro/releases) page or the `WinCleaner_FD` folder.

> **Requirements:** .NET 8 Desktop Runtime (x64)
> **Admin rights required.** The app runs with administrator privileges.

## Usage

1. Launch WinCleaner.exe **as Administrator**
2. **Dashboard** — view system info (OS version, RAM, CPU, disk)
3. **Cleaning** — empty Recycle Bin, clean Temp files, Prefetch, SoftwareDistribution
4. **Debloat** — remove unwanted Windows components per category
5. **Backup & Restore** — create registry exports, Appx manifests, System Restore points (Premium)
6. **Optimize** — SSD TRIM, RAM, PageFile, Explorer restart (Premium)
7. **Settings** — activate Premium, start trial, purchase via PayPal

### License Types

- **Free** — Dashboard, Cleaning, Debloat (Apps, Cortana, Telemetry, OneDrive, BitLocker, Search Ads)
- **Trial** — 14 days or 10 Premium uses (whichever expires first)
- **Premium (Lifetime)** — email-based key via PayPal ($19.99) — full access: Backup, Optimize, Copilot/Weather/Recall

## Known Limitations

| Issue | Status |
|-------|--------|
| False positives from AV | Not a virus — packaging triggers heuristics |
| OneDrive uninstall on Win10 19045 | Works — recursive search finds `OneDriveSetup.exe` in versioned subfolders |
| Cortana removal on Win10 19045 | Confirmed working — removes Appx + provisioned package + registry |
| System Restore fails on some SKUs | Verify System Restore is enabled before using |

## License

MIT License — see [LICENSE](LICENSE).

## Disclaimer

**Use at your own risk.** WinCleaner Pro modifies the Windows registry, removes system applications, and alters system settings. Some changes may be irreversible. Always create a restore point before running cleanup operations. The authors are not responsible for any damage or data loss.
