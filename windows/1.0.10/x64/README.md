# EasyShot 1.0.10 — Windows x64

- Installer: `EasyShot-Setup-1.0.10.exe`
- Size: 223177572 bytes (~213 MiB)
- SHA256: `f0556a8ce084d82c02412fa55bd5f1737cab364ace1ef9f3f1c30fd74bc593e8`
- Download: https://github.com/Knignt9/easyshot-releases/releases/download/v1.0.10/EasyShot-Setup-1.0.10.exe

## What's new in 1.0.10

No runtime changes: the interface, recording, recognition and export all behave
exactly as 1.0.9. This build exists because the `Window` picker finally has
Windows regression coverage, and the installer is re-cut so the published binary
and the tested tree are the same commit.

The Windows recording suite never touched the record toolbar, so the picker was
covered only by the macOS specs and was verified by hand on Windows. The new
`windows-record-window.spec.ts` runs in the Windows suite (27/27 passing) and
pins the four places that can break quietly:

- **Both window lists have to agree on the id.** The native helper reports
  decimal HWNDs and sends no title; Chromium reports `window:<hwnd>:<n>` with the
  real title. The panel only shows the intersection, so a window without a
  capturable source — or a source without a native entry — is dropped instead of
  promising a target the recorder would refuse.
- **The label comes from the capturable source.** A card reads the window's real
  title, not the native list's `process · id` string.
- **Icons ship at the size the card paints.** The app icon in a card is asserted
  to be 32x32, so the full-size 1024x1024 bitmap Windows returns cannot creep
  back into the list payload.
- **A stale list has to say why.** If the picked window has closed, clicking its
  old card reports that the window is gone and offers a refresh rather than
  handing the recorder an id it cannot resolve.

## Verify the download

```bat
certutil -hashfile EasyShot-Setup-1.0.10.exe SHA256
```

Compare the output with `SHA256SUMS.txt` in this directory.

## Install

This is an evaluation build and the installer is unsigned. Windows SmartScreen
will show a warning: choose **More info** then **Run anyway** only if you trust
where the file came from. Windows 10 or 11 on x64 is required.

## Upgrade from 1.0.9 or earlier

Nothing changed at runtime since 1.0.9, so upgrading is optional; install this
only to keep the version in step with the tag. Run the installer over the
existing installation: the previous version is replaced in place, and settings,
history and recording projects under `%APPDATA%\EasyShot` are kept.
