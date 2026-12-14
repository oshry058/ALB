<p align="center">
  <img src="assets/alb-badge.png" alt="Advanced LED Bridge" width="650">
</p>

<h1 align="center">Advanced LED Bridge</h1>
<p align="center"><strong>Full LED control for Asetek wheels</strong></p>
<p align="center">Windows 11 · SimHub native LED editor · Closed-source freeware</p>

---

ALB brings individually addressable steering-wheel LEDs into SimHub while RaceHub stays in charge of the rig. Set your shift lights, flags, buttons, rotary segments, and rockers from the same **Devices** screen where you manage your other SimHub devices.

| Wheel | Individually addressable LEDs | SimHub device |
| --- | ---: | --- |
| Forte Formula, original model without a display | 49 | **ALB Forte Formula** |
| Forte GT Button Box | 45 | **ALB Forte GT Button Box** |

### What ALB does

- Uses SimHub's native **Telemetry LEDs**, **Buttons and rockers**, **Rotary LEDs**, and **Individual LEDs** editors.
- Saves separate LED profiles for each rim and reconnects when you switch between the supported wheels.
- Hands lighting back to RaceHub when SimHub stops supplying valid colors. RaceHub continues to manage steering, force feedback, pedals, and game profiles.
- Works with compatible ATSR-Hub EVO and TrackThirtyTwo profiles through SimHub. Some effects require the publisher's plugin or subscription.

### Get started

1. Match your wheel, base, firmware, and app builds against the [compatibility matrix](COMPATIBILITY.md).
2. In this repository's **Releases** section, open **v1.0.3** and download `ALB_Setup_v1.0.3.exe` and `SHA256SUMS.txt`. [Verify the download and install ALB](INSTALLATION.md).
3. Open **Devices → Add new device → ALB** in SimHub and select your wheel. Use the first-run bench check in the [installation guide](INSTALLATION.md).

Setup modifies RaceHub's LED integration files on your PC and keeps verified originals for restoration. It requires administrator approval. The normal launcher uses your regular account. Your firmware stays as installed.

### Help and updates

| If you need… | Start here |
| --- | --- |
| Set up, remove, or update ALB | [Installation and uninstallation](INSTALLATION.md) |
| Fix a connection, installation, or LED issue | [Troubleshooting](TROUBLESHOOTING.md) · [FAQ](FAQ.md) |
| Share your setup or volunteer a new wheel or base | [ALB Check](ALB-CHECK.md) |
| See what changed | [Release notes](RELEASE-NOTES.md) · [Changelog](CHANGELOG.md) |
| Report a security issue privately | [Security policy](SECURITY.md) |

ALB is an unofficial community project, independent of Asetek Racing, SimHub, ATSR-Hub EVO, and TrackThirtyTwo. [Freeware license draft](LICENSE.txt) · [Third-party notices](THIRD-PARTY-NOTICES.md)
