# Troubleshooting

| What you see | What to check |
| --- | --- |
| Setup cannot find an app | Select its installation folder. For RaceHub, use the folder containing `RaceHubElevater.exe` or its parent. |
| Setup says an app is running | Exit it from the system tray. Closing the main window can leave the app running. |
| Setup reports an unsupported build or unexpected file | Check the [compatibility matrix](COMPATIBILITY.md). ALB checks the files as well as the displayed version. Restore a previous ALB installation with its original package if required. |
| Setup cannot find the correct artwork | Repair SimHub with its official installer for the accepted build. Setup uses the verified wheel images already in SimHub to create the two picker pictures. |
| The ALB entry is missing in SimHub | Use **Advanced LED Bridge → Launch RaceHub and SimHub**. Check any compatibility message, then look under **Devices → Add new device → ALB**. |
| The device is still scanning | Keep RaceHub open and check that it detects the correct rim and base. Verify the firmware and the native quick-release connection. Select the ALB device for the rim currently attached. |
| SimHub shows Connected and the LEDs are dark | Check the selected profile, brightness, and whether the effect needs live game telemetry. An active effect can send an all-black frame. Verify with a visible effect while torque is off. |
| A profile looks missing | Open the existing ALB device and check the active profile and game context. Restore from your SimHub backup before recreating the device. |
| Uninstall refuses after a vendor update | Exit both apps. The refusal protects changed vendor files. Repair the affected app with its official installer before retrying or choosing a compatible ALB release. |
| The file is blocked or the checksum differs | Stop and obtain a fresh copy from the project's release page. Keep Windows security protections enabled. |

If you're still stuck, open a **Bug report** issue and paste the short error message and your [ALB Check report](ALB-CHECK.md). Setup logs can contain local paths and other private details. Share only the specific error text that you reviewed. For security concerns, use the [private reporting instructions](SECURITY.md).
