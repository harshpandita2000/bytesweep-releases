<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.png">
    <img src="assets/logo-light.png" alt="ByteSweep" width="460">
  </picture>
</p>

# ByteSweep downloads

**ByteSweep** is a fast, safe PC cleaner for Windows 10/11 and macOS (Apple Silicon and Intel). It finds junk, shows where your space went, and clears it only after you have seen a preview.

This repository only hosts the installers. There is no source code here.

Website: https://getbytesweep.vercel.app

## Download (latest)

| Platform | File |
| --- | --- |
| Windows 10/11 (x64) | [ByteSweep-win-x64-setup.exe](https://github.com/harshpandita2000/bytesweep-releases/releases/latest/download/ByteSweep-win-x64-setup.exe) |
| Mac (Apple Silicon and Intel) | [ByteSweep-mac.dmg](https://github.com/harshpandita2000/bytesweep-releases/releases/latest/download/ByteSweep-mac.dmg) |
| Windows portable (no install, does not self-update) | [ByteSweep-win-x64-portable.exe](https://github.com/harshpandita2000/bytesweep-releases/releases/latest/download/ByteSweep-win-x64-portable.exe) |

These links always give the newest version. SHA-256 checksums are attached to every release as `SHA256SUMS.txt`. Installed copies of ByteSweep find new versions here themselves (Settings → Updates).

## First launch (the builds are not code-signed yet)

**Windows:** SmartScreen may show "Windows protected your PC". Click **More info**, then **Run anyway**.

**macOS:** drag ByteSweep to Applications, then run this once in Terminal:

```bash
xattr -cr /Applications/ByteSweep.app
```

## Good to know

- Everything runs on your device. ByteSweep has no tracking and no accounts.
- Every clean starts with a preview. Caches are removed permanently (apps rebuild them); your own files always go to the system Trash.
- Clearing the Windows system temp folder needs ByteSweep to run as administrator; otherwise it skips those files and tells you.
