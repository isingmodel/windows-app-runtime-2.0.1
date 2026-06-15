# Windows App Runtime 2.0.1 (Windows App SDK 2.0.1) — x64, split archive

Mirror of the **official Microsoft** Windows App Runtime **2.0.1** standalone installer for **x64**,
committed directly into this repo so it can be downloaded on a machine that can only reach the
`github.com` domain (no access to Release-asset / `objects.githubusercontent.com` downloads).

MSIX package version: **2.0.1.0** (satisfies a `>= 2.0.1.0` dependency on the 2.0 runtime family).

> This is an unmodified copy of Microsoft's official `WindowsAppRuntimeInstall-x64.exe` from
> <https://aka.ms/windowsappsdk> (Windows App SDK 2.0.1, released 2026-04-29).
> Verify the SHA-256 hash below before installing.

The installer is **~102 MB**, which exceeds GitHub's 100 MB per-file limit, so it is committed as
three split binary parts. The `.exe` is already compressed, so the parts are not further
compressible — splitting is only to satisfy the size limit.

## Parts

| file | size |
|------|------|
| `WindowsAppRuntimeInstall-x64.exe.part-aa` | ~45 MB |
| `WindowsAppRuntimeInstall-x64.exe.part-ab` | ~45 MB |
| `WindowsAppRuntimeInstall-x64.exe.part-ac` | ~12 MB |

Download all three (use the **Download raw file** button on each file's GitHub page, or click
**Code → Download ZIP** to get the whole repo).

## Reassemble

**Windows (cmd):**

```bat
copy /b WindowsAppRuntimeInstall-x64.exe.part-aa + WindowsAppRuntimeInstall-x64.exe.part-ab + WindowsAppRuntimeInstall-x64.exe.part-ac WindowsAppRuntimeInstall-x64.exe
```

**Windows (PowerShell):**

```powershell
cmd /c copy /b WindowsAppRuntimeInstall-x64.exe.part-aa + WindowsAppRuntimeInstall-x64.exe.part-ab + WindowsAppRuntimeInstall-x64.exe.part-ac WindowsAppRuntimeInstall-x64.exe
```

**macOS / Linux:**

```sh
cat WindowsAppRuntimeInstall-x64.exe.part-* > WindowsAppRuntimeInstall-x64.exe
```

## Verify integrity (SHA-256)

The reassembled file must match this SHA-256:

```
8b3164dacac14650a45ce7b1990a8a43ca4427a5a4751abc5611978e75df2810
```

```powershell
Get-FileHash .\WindowsAppRuntimeInstall-x64.exe -Algorithm SHA256   # Windows
```

```sh
shasum -a 256 WindowsAppRuntimeInstall-x64.exe                      # macOS/Linux
```

## Install

1. Reassemble and verify the `.exe` as above.
2. Double-click it, or from an elevated terminal run:
   ```
   WindowsAppRuntimeInstall-x64.exe
   ```
   Add `--quiet` for a silent install.

> This installer is for **x64** PCs (the vast majority). On the target machine,
> `echo %PROCESSOR_ARCHITECTURE%` should print `AMD64`. For `x86` or `ARM64` machines, download the
> matching installer directly from Microsoft (link below).

## Source / license

Original downloads and documentation:
- Downloads: <https://learn.microsoft.com/en-us/windows/apps/windows-app-sdk/downloads>
- 2.0 release notes: <https://learn.microsoft.com/en-us/windows/apps/windows-app-sdk/release-notes/windows-app-sdk-2-0>

The Windows App Runtime is © Microsoft and redistributed under Microsoft's terms. This repo only
re-hosts the unmodified official x64 binary for convenience.
