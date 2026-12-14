# Installation and uninstallation

## Before installing

- Check your complete combination in the [compatibility matrix](COMPATIBILITY.md). Install RaceHub and SimHub separately from their publishers. [RaceHub](https://www.asetek.com/simsports/racehub/) · [SimHub](https://www.simhubdash.com/download-2/)
- Export the SimHub LED profiles and RaceHub profiles you want to keep. Keep the official vendor installers for your current app builds.
- From this project's **v1.0.3** release, download `ALB_Setup_v1.0.3.exe` and `SHA256SUMS.txt`. Setup is unsigned. Compare the full SHA-256 value below with the installer entry in the checksum file before running it. If the values differ or Windows blocks the file, stop and check the download source.

Open PowerShell in your download folder and run:

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\ALB_Setup_v1.0.3.exe
```

## Install

1. Exit **RaceHub** and **SimHub** from their system tray icons.
2. Run `ALB_Setup_v1.0.3.exe` and review the administrator prompt. Setup needs access to the existing application folders. It checks the files before making changes.
3. Confirm the RaceHub and SimHub folders. If Setup detects a private or unrecognized ALB build, restore that build with its original package first.
4. Open **Advanced LED Bridge → Launch RaceHub and SimHub** from the Start menu. In SimHub, open **Devices → Add new device → ALB** and select **ALB Forte Formula** or **ALB Forte GT Button Box**. If your ALB device already exists, open that entry to keep its saved profiles and selection.

## First-run check

Keep the game closed and engage the wheelbase's physical **Torque Off** control. Confirm that RaceHub detects the rim and that ALB shows **Connected** in SimHub. Preview a simple LED effect and check that steering, buttons, and pedals still register normally. Exit SimHub and confirm the rim returns to its RaceHub lighting. If you see unexpected control behavior, keep torque off, exit both apps, and restore stock before use.

## Uninstall

1. Exit both apps from the system tray.
2. In Windows **Settings → Apps → Installed apps**, select **Advanced LED Bridge → Uninstall**.
3. Reopen RaceHub and SimHub from their usual shortcuts. Uninstall restores the verified stock RaceHub files and removes the ALB components and setup-managed artwork. It keeps your saved LED profiles, settings, and calibration on disk.

## Update RaceHub, SimHub, or firmware

Uninstall ALB first to restore the stock files. Check ALB's compatibility matrix again after updating. If a vendor update has already replaced files and ALB refuses to restore them, repair the affected app with its official installer. Use an ALB release that accepts the new combination.
