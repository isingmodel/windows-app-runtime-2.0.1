# Windows App Runtime 2.0.1 (Windows App SDK 2.0.1)

Mirror of the **official Microsoft** Windows App Runtime **2.0.1** standalone installers and
redistributable, hosted here so they can be downloaded on a machine that can only reach GitHub.

MSIX package version: **2.0.1.0** (satisfies a `>= 2.0.1.0` dependency on the 2.0 runtime family).

> These files are unmodified copies of Microsoft's official downloads from
> <https://aka.ms/windowsappsdk> (Windows App SDK 2.0.1, released 2026-04-29).
> Verify the SHA-256 hashes below before installing.

## Downloads

Get them from the [**Releases**](../../releases/latest) page (they are too large to live in the repo itself).

| Architecture | File | What it is |
| --- | --- | --- |
| x64 (most PCs) | `WindowsAppRuntimeInstall-x64.exe` | Standalone installer |
| x86 (32-bit)   | `WindowsAppRuntimeInstall-x86.exe` | Standalone installer |
| ARM64 (Snapdragon / ARM PCs) | `WindowsAppRuntimeInstall-arm64.exe` | Standalone installer |
| all arches | `Microsoft.WindowsAppRuntime.Redist.2.0.zip` | ZIP of the raw `.msix` packages + license + installer |

If you're unsure of the architecture, pick **x64**. On the Windows machine, run:
`echo %PROCESSOR_ARCHITECTURE%` (AMD64 = x64, ARM64 = arm64, x86 = x86).

## Install

### Easiest — standalone installer
1. Download the `.exe` matching your architecture from Releases.
2. Verify the hash (see below).
3. Double-click it, or from an elevated terminal run:
   ```
   WindowsAppRuntimeInstall-x64.exe
   ```
   Add `--quiet` for a silent install.

### Raw MSIX packages (the ZIP)
1. Download and extract `Microsoft.WindowsAppRuntime.Redist.2.0.zip`.
2. Inside you'll find per-architecture folders with the `.msix` packages and a license file.
3. Either run the bundled `WindowsAppRuntimeInstall.exe`, or install the packages with PowerShell:
   ```powershell
   Add-AppxPackage -Path .\Microsoft.WindowsAppRuntime.2.0.msix
   ```
   (Sideloading must be enabled; provisioning the bundled license may also be required.)

## Verify integrity (SHA-256)

On Windows (PowerShell):
```powershell
Get-FileHash .\WindowsAppRuntimeInstall-x64.exe -Algorithm SHA256
```

| File | SHA-256 |
| --- | --- |
| `WindowsAppRuntimeInstall-x64.exe` | `8b3164dacac14650a45ce7b1990a8a43ca4427a5a4751abc5611978e75df2810` |
| `WindowsAppRuntimeInstall-x86.exe` | `aaae335b2c363a963b8570ab074ab124e4f96bac56c4f08485020b0c0c423e00` |
| `WindowsAppRuntimeInstall-arm64.exe` | `7eba97f3e5e256abc7c9aa8696ea3b2b4d25ffede1451e18194ca390846718f9` |
| `Microsoft.WindowsAppRuntime.Redist.2.0.zip` | `fdad383673b388762bfb4dfecd173e0f38531cdab1f14668953424082b743612` |

## Source / license

Original downloads and documentation:
- Downloads: <https://learn.microsoft.com/en-us/windows/apps/windows-app-sdk/downloads>
- 2.0 release notes: <https://learn.microsoft.com/en-us/windows/apps/windows-app-sdk/release-notes/windows-app-sdk-2-0>

The Windows App Runtime is © Microsoft and redistributed under Microsoft's terms. This repo only
re-hosts the unmodified official binaries for convenience.
