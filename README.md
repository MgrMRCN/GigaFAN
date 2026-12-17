<div align="center">

  <img src="assets/app_icon.png" alt="GigaFAN" width="112" height="112" />

  # GigaFAN

  **Free, lightweight hardware fan controller for Clevo / Insyde DCHU laptops on Windows.**

  [![Download v2.0.0](https://img.shields.io/badge/Download-v2.0.0-38bdf8?style=for-the-badge&logo=github)](https://github.com/MgrMRCN/GigaFAN/releases/latest)
  [![Platform](https://img.shields.io/badge/Windows-10%20%2F%2011%20x64-1e293b?style=for-the-badge&logo=windows)](https://github.com/MgrMRCN/GigaFAN/releases/latest)
  [![Buy me a coffee](https://img.shields.io/badge/Postaw%20kaw%C4%99-buycoffee.to-22c55e?style=for-the-badge)](https://buycoffee.to/mrcn)
  [![Gumroad](https://img.shields.io/badge/Gumroad-%240%2B-ff90e8?style=for-the-badge&logo=gumroad)](https://marcianek.gumroad.com/l/yaxxgc)
  [![AlternativeTo](https://img.shields.io/badge/AlternativeTo-GigaFAN-34d399?style=for-the-badge)](https://alternativeto.net/software/gigafan/about/)

</div>

---

<div align="center">
  <img src="assets/screenshot_main.png" alt="GigaFAN v2.0.0" width="860" />
</div>

---

## Overview

GigaFAN talks directly to the Embedded Controller (EC) on laptops using **Clevo / Insyde DCHU** (`InsydeDCHU.dll`) — including Gigabyte G5 / G7, Clevo NH5x / NP5x, Dream Machines, XMG, and similar platforms.

As of **v2.0.0**, GigaFAN is **100% free** with every feature unlocked — no license keys, no paywalls, and no bloated OEM background services.

## Features

- **5 built-in profiles + Turbo 100%**: `Ultra Quiet`, `Quiet`, `Balanced`, `Performance`, and `Factory` (restores OEM curve).
- **Interactive 4-point fan curve editor**: drag points directly on the chart or fine-tune with spinboxes for CPU and GPU independently.
- **Thermal safety built in**:
  - Enforced duty floor at high temperatures (`>=45%` from `75°C`, `>=70%` from `85°C`, `100%` at P4).
  - **ThermalGuard** 1 Hz watchdog with automatic escalation, fan-stall recovery, and failsafe Turbo.
  - SHA-256 verified backup of the original OEM EC table for clean restore.
- **Live telemetry**: CPU/GPU temperature, RPM, duty %, 60-second sparklines, and top active process indicator.
- **Native desktop integration**: Polish and English UI, system tray menu, optional Windows autostart, and CLI flags (`--minimized`, `--profile`, `--restore`, `--status`).

## Download & Install

1. Download **`GigaFAN_Setup.exe`** (installer) or **`GigaFAN.exe`** (portable) from [GitHub Releases](https://github.com/MgrMRCN/GigaFAN/releases/latest) or [Gumroad ($0+)](https://marcianek.gumroad.com/l/yaxxgc).
2. Run as Administrator (required for direct EC hardware access).
3. Pick a profile or drag your own fan curve and click **Apply**.

> **Requirements:** Windows 10 / 11 (64-bit) on a supported Clevo / Insyde DCHU laptop.

## Support the Project

GigaFAN is free to use. If it quieted down your laptop and saved you some frustration, you can buy me a coffee on [buycoffee.to](https://buycoffee.to/mrcn) (BLIK / PLN) or via [Gumroad (GigaFAN is free to use. If it quieted down your laptop and saved you some frustration, you can buy me a coffee on [Gumroad (pay what you want, $0+)](https://marcianek.gumroad.com/l/yaxxgc).+)](https://marcianek.gumroad.com/l/yaxxgc).

## Feedback

Found a bug or want to report laptop compatibility? Open an [Issue](https://github.com/MgrMRCN/GigaFAN/issues).
