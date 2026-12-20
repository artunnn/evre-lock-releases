# Evre Lock Service Releases

This repository hosts official Windows service releases for [Evre Lock](https://github.com/artunnn/evre-lock-service). Download the service executable from the **Releases** section.

## Release assets

Each release includes:

- `EvreLockService.exe` — Windows background service
- `SHA256SUMS.txt` — SHA-256 checksum for verifying the executable

To verify the download in PowerShell:

```powershell
Get-FileHash .\EvreLockService.exe -Algorithm SHA256