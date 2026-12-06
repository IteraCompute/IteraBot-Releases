# Security Policy

## Supported Versions

Only the latest release of **IteraBot** receives security updates and automatic in-app update delivery.

| Version | Supported |
| --- | --- |
| Latest (`v0.2.x`) | :white_check_mark: Yes |
| Older versions | :x: Please upgrade via in-app updates or [Latest Release](https://github.com/IteraCompute/IteraBot-Releases/releases/latest) |

## Verifying Official Installers

Every official release published in `IteraCompute/IteraBot-Releases` includes:

- The Windows x64 installer (`Iterabot-<version>-windows-x64-setup.exe`)
- Blockmap metadata (`.blockmap`) and update manifest (`latest.yml`) with SHA-512 digests
- `SHA256SUMS.txt` and published SHA-256 checksums in the release notes

Verify your downloaded installer on Windows PowerShell before running it:

```powershell
Get-FileHash -Algorithm SHA256 .\Iterabot-0.2.23-windows-x64-setup.exe
```

## Reporting a Vulnerability

If you discover a security vulnerability in IteraBot or its distribution pipeline, **please do not open a public GitHub issue**.

Instead, report it privately to **support@iteracompute.com** with:

1. A description of the issue and affected IteraBot version / platform.
2. Steps to reproduce or a proof-of-concept.
3. Potential impact and any suggested remediation.

We acknowledge security reports promptly and coordinate disclosure once a fix is published.
