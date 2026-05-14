# pipemason-binaries

Public binary mirror for [pipemason](https://pipemason.com) CLI releases.
The source code lives in the private `CrashBytes/pipemason` repo; this
repo holds the **release artifacts only** so that public installers
(Homebrew, plain curl) can fetch them without authentication.

## What's here

Every release has the same five (OS, arch) binaries plus an SHA256
sums file, attached to a tag matching the upstream version:

```
pipemason-darwin-arm64
pipemason-darwin-x64
pipemason-linux-arm64
pipemason-linux-x64
pipemason-windows-x64.exe
SHA256SUMS.txt
```

All macOS binaries are code-signed by `Developer ID Application: Michael
Eakins (D2ZRVCG7B2)` and notarized through Apple's notary service.

## How updates happen

Pushed to by the `mirror-binaries` job in `CrashBytes/pipemason`'s
release workflow on every `v*` tag. Do not push to this repo by hand.

## Reporting issues

CLI bugs / behavior: see [pipemason.com](https://pipemason.com). This
repo is artifacts-only — the issue tracker is disabled.
