# Share a setup with ALB Check

ALB Check is a small, read-only Windows utility. It helps the project identify which wheels, bases, app builds, and firmware volunteers can test.

1. Download `ALB_Check_v1.0.2.exe` and `SHA256SUMS.txt` from the ALB **v1.0.3** release. Compute the executable's SHA-256 and compare it with its entry in `SHA256SUMS.txt`.
2. With the wheel and base connected, let RaceHub detect them. Open ALB Check and review the report. If the automatic entries are missing, you can optionally enter the firmware versions RaceHub displays.
3. Click inside the report, press **Ctrl+A**, then **Ctrl+C**. Paste it into the **ALB Check report** GitHub issue form. Paste text only. If your rim is listed as unmapped, add its model name as shown in RaceHub and how it attaches to the base.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\ALB_Check_v1.0.2.exe
```

The report includes the detected app versions, Windows build, Asetek model and shared USB product IDs, and, when available, the last firmware recorded by RaceHub. It omits serial numbers, raw logs, installation paths, and profiles. ALB Check uses your regular account, sends no hardware commands, and uploads nothing.

Public issues are visible to everyone. Review the report before posting and leave out personal details, raw RaceHub logs, attachments, and download links. For a report you'd prefer to keep private, arrange a private text channel with the maintainer. A report helps identify what to test. Support requires validation of the actual setup.
