# AEGIS Audit — Windows downloads

Public download mirror for **AEGIS Audit 0.1.0**. The source repository is private; these are the evaluation builds.

[Landing page](https://aegis-landing.onrender.com/) · [Admin demo](https://aegis-landing.onrender.com/admin.html)

| Download | File | Size | SHA-256 |
|---|---|---|---|
| **AEGIS Studio** (recommended) | [`AEGIS-Studio-Setup-0.1.0.exe`](https://github.com/MoetazDhahri/AEGIS-downloads/releases/download/v0.1.0/AEGIS-Studio-Setup-0.1.0.exe) | 49.2 MB | `4da49eea…` |
| **Command line** | [`aegis-0.1.0-windows-x64.exe`](https://github.com/MoetazDhahri/AEGIS-downloads/releases/download/v0.1.0/aegis-0.1.0-windows-x64.exe) | 26.7 MB | `ae915d54…` |
| **VS Code extension** | [`aegis-audit-0.1.0.vsix`](https://github.com/MoetazDhahri/AEGIS-downloads/releases/download/v0.1.0/aegis-audit-0.1.0.vsix) | 9 KB | `9f22ec8e…` |

Full hashes: [`checksums.txt`](https://github.com/MoetazDhahri/AEGIS-downloads/releases/download/v0.1.0/checksums.txt).

## Install

1. Run the Studio installer (per-user, no administrator rights), or put `aegis.exe` on `PATH`.
2. Install the editor extension: `code --install-extension aegis-audit-0.1.0.vsix`.
3. Check the setup: `aegis doctor` and **AEGIS: Check Setup**.

Verify a download before running it:

```powershell
Get-FileHash .\aegis-0.1.0-windows-x64.exe -Algorithm SHA256
```

The builds are **not code-signed**, so Windows SmartScreen may warn. Windows may also flag unsigned one-file PyInstaller executables; the SHA-256 is the verification path.

## What is inside

AEGIS finds dangerous routes in a tool-using AI agent, proves them with harmless attacks and a deterministic oracle, drafts a least-privilege policy, and re-tests the identical attacks. The demo agents, records and secrets are synthetic; attacks only run against locally registered loopback targets.

- CLI: `audit`, `prove`, `fix`, `retest`, `eval`, `report`, `studio`.
- Studio: local workbench on `127.0.0.1`.
- VS Code: static findings in the Problems panel, no model and no network.
- Admin: a company-hosted server, separate from the static admin demo.

## About

Built by **Moetaz Dhahri** ([@MoetazDhahri](https://github.com/MoetazDhahri)) for TuniHack 12.0, *Smart Auditing*.

License not decided yet. These binaries are unsigned evaluation builds, not a licensed product release. The source stays private; this repository exists only so the public landing page has downloadable, checksum-verified artifacts.
