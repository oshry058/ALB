# Compatibility

ALB 1.0.3 accepts the combinations in this table. The installer verifies the exact app files, and ALB checks the detected hardware and firmware before taking over rim lighting.

| Component | Accepted combination |
| --- | --- |
| Operating system | Windows 11 x64 with .NET Framework 4.8 or later |
| RaceHub | **4.5.2**, internal build `4.5.2.20261027-145208` |
| SimHub | **9.13.7** or **9.13.9**, exact accepted builds |
| Wheelbase | **Asetek Forte 18 Nm**, firmware **1.21.233** |
| Connection | Native Asetek quick release on the supported wheelbase |
| Forte Formula | Original model without a display, USB product `2433:F201`, firmware **1.15.20**, 49 LEDs |
| Forte GT Button Box | USB product `2433:F207`, firmware **1.15.20**, 45 LEDs |

### Update to SimHub 9.13.11

After the earlier ALB tests, the project owner updated SimHub to **9.13.11** and reported no issues with the update. The community installer accepts **9.13.7** and **9.13.9**. ALB compatibility testing on 9.13.11 is a separate step. [SimHub 9.13.11 release notes](https://github.com/SHWotever/SimHub/releases/tag/9.13.11)

### Other combinations

Other rims, bases, connection methods, firmware, and app builds need their own compatibility checks. If you'd like to volunteer a setup, send the [ALB Check report](ALB-CHECK.md). The report identifies hardware and app versions for review. ALB support depends on the exact combination and its test results.

Compatible ATSR-Hub EVO and TrackThirtyTwo profiles run through SimHub's native LED editor. The third-party products, plugins, and subscriptions are obtained separately.
