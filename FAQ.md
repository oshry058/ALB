# Frequently asked questions

### Can I close RaceHub while using ALB?

Keep RaceHub running. It maintains the wheel connection, handles steering and force feedback, and sends the LED output. SimHub supplies the colors.

### Will ALB flash my wheel or change its calibration?

ALB's role is LED control. Setup changes selected integration files on the PC. Firmware, force feedback, steering, pedal, and calibration settings remain under the vendor's controls.

### Which LED order will I see in SimHub?

The grouped editor starts with the left flags from bottom to top, then the 15 RPM LEDs from left to right, then the right flags from top to bottom. Buttons, rotary segments, and rockers follow. The legacy device entry from earlier builds retains its original mapping where it was already saved.

### Can I use ATSR-Hub EVO or TrackThirtyTwo?

Yes, with a compatible profile in SimHub. Some profiles depend on the publisher's plugin, game telemetry, or subscription. Start with a simple native SimHub effect if you need to isolate an issue.

### Can I use a different wheelbase or the Formula with a display?

Check the full [compatibility matrix](COMPATIBILITY.md). This release is for the original screenless Formula and Forte GT Button Box on the specified Forte base. You can help evaluate another setup by pasting an [ALB Check report](ALB-CHECK.md).

### Why is 9.13.11 listed separately?

The project owner updated SimHub to 9.13.11 without issues after the earlier ALB tests. The community installer accepts the exact builds listed in its compatibility matrix.

### Is ALB free? Is source available?

ALB is closed-source freeware for personal, noncommercial use under the [draft license](LICENSE.txt). RaceHub, SimHub, and third-party profiles are governed by their own terms.

### Why is the installer unsigned?

This build has no Windows code-signing signature. Use the project's release page and compare the file with the published SHA-256 checksum. [Download verification](INSTALLATION.md#before-installing)
