# LOADSTACK downloads

Windows installers for LOADSTACK apps. The apps' source code is not in this repository: it only holds the
installers, under [Releases](../../releases), and the instructions below for checking a download.

| App | What it is | More |
|---|---|---|
| **127xLabs** | A game that teaches web penetration testing. You break into a deliberately vulnerable shop that runs inside the game. | [loadstack.co.uk](https://loadstack.co.uk) |
| **TALK2TOME** | A private AI workspace that runs on your own computer, with your own OpenRouter key. | [loadstack.co.uk](https://loadstack.co.uk) |

Both are **betas**: expect rough edges, and expect updates.

## Installing

1. Open [Releases](../../releases) and download the `-Setup-<version>-beta.exe` for the app you want.
2. Run it. It installs for your Windows user only, without asking for administrator rights.
3. Windows SmartScreen will probably say "Windows protected your PC", because the installers are not
   code-signed yet. Check the download first (below), then choose **More info** and **Run anyway**.

Windows 10 or 11, 64-bit. Both apps need the Microsoft Edge WebView2 Runtime, which Windows 11 includes; the
installer offers to open its download page if it is missing.

## Checking a download

Each release has three files: the installer, `SHA256SUMS.txt` (the installer's SHA-256 fingerprint) and
`SHA256SUMS.sig` (LOADSTACK's signature over that file). Download all three into one folder.

**1. The fingerprint matches.** In PowerShell, in that folder:

```powershell
Get-FileHash .\*-beta.exe -Algorithm SHA256
Get-Content .\SHA256SUMS.txt
```

The two hashes must be the same (letter case doesn't matter).

**2. The fingerprint file is LOADSTACK's.** This needs [PowerShell 7](https://aka.ms/powershell) (`pwsh`), not
the older Windows PowerShell:

```powershell
$key = [Security.Cryptography.ECDsa]::Create()
$key.ImportSubjectPublicKeyInfo([Convert]::FromBase64String('MFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAEy1ph2OJtXTstrS5ib3EpvMFEWBvtXebHuIo2uZMI3DROl/MuT1jRaiWwII3D0PCzMB+GPXHzXA9nnMCgfe1XLw=='), [ref]0)
$sig = [Convert]::FromBase64String((Get-Content .\SHA256SUMS.sig)[1])
$key.VerifyData([IO.File]::ReadAllBytes("$PWD\SHA256SUMS.txt"), $sig, 'SHA256', 'IeeeP1363FixedFieldConcatenation')
```

It prints `True` when the file was signed with the LOADSTACK release key. If it prints `False`, or the hashes
in step 1 differ, do not run the installer.

The LOADSTACK release key's public half (ECDSA P-256, base64 SubjectPublicKeyInfo):

```
MFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAEy1ph2OJtXTstrS5ib3EpvMFEWBvtXebHuIo2uZMI3DROl/MuT1jRaiWwII3D0PCzMB+GPXHzXA9nnMCgfe1XLw==
```

## Uninstalling

Settings → Apps → Installed apps → the app → Uninstall. Your data is kept, so installing again picks up where you
left off: `%LOCALAPPDATA%\DNG.L` for 127xLabs and `%LOCALAPPDATA%\TALK2` for TALK2TOME. Delete those folders
to remove it.
