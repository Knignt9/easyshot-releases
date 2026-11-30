# EasyShot 1.0.11 — Windows x64

- Installer: `EasyShot-Setup-1.0.11.exe`
- Size: 226458535 bytes (~216 MiB)
- SHA256: `93bd922c15880c387ac337f1f7eeb06b1cf48d3c6ffa6a7adab817cdcf50bd11`
- Download: https://github.com/Knignt9/easyshot-releases/releases/download/v1.0.11/EasyShot-Setup-1.0.11.exe

## What's new in 1.0.11

This is the first Windows build with the AI-agent control surface (MCP). The
11-21 merge of the macOS branch predated that feature; this build pulls the
branch forward so both platforms are on 1.0.11.

### MCP for AI agents

- **Dormant by default.** Without `EASYSHOT_API_TOKEN` nothing listens and every
  normal capture or recording behaves as before.
- **Loopback only.** With a token set the server binds 127.0.0.1 (port 4319 by
  default, `EASYSHOT_API_PORT` to change it) and requires
  `Authorization: Bearer <token>`; unauthenticated requests get 401.
- **Standard MCP endpoint.** `POST http://127.0.0.1:4319/mcp` over Streamable
  HTTP with JSON responses. `tools/list` exposes 49 tools.
- **Full workflow coverage.** Screen/window source listing and capture, web
  capture, QR and OCR, image export, settings and presets, capture history,
  project create/edit/export, recording import/edit/merge/export/voiceover,
  async jobs and artifact downloads, diagnostics. High-risk operations need an
  explicit `confirm`, artifacts are referenced by opaque IDs, and no local
  paths are exposed to the agent.

Configure the agent with `http://127.0.0.1:4319/mcp` and an
`Authorization: Bearer your-token` header after setting `EASYSHOT_API_TOKEN`.

### Also in this build

- **One shared 48px icon rule for window rows.** The Windows picker now uses the
  same `source-icon.ts` cap as macOS, without upscaling small icons.
- **Two more Windows regression paths.** `windows-record-window.spec.ts`
  covers the HWND ↔ capturable-source join, label origin, icon size and stale
  windows; `mcp.spec.ts` now runs on Windows too, covering capture → OCR →
  project edit → recording export end to end. The Windows unit suite is
  369 tests with zero failures and both new e2e specs pass.

## Verify the download

```bat
certutil -hashfile EasyShot-Setup-1.0.11.exe SHA256
```

Compare the output with `SHA256SUMS.txt` in this directory.

## Install

This is an evaluation build and the installer is unsigned. Windows SmartScreen
will show a warning: choose **More info** then **Run anyway** only if you trust
where the file came from. Windows 10 or 11 on x64 is required.

## Upgrade from 1.0.10 or earlier

Run the installer over the existing installation. No manual uninstall is needed:
the previous version is replaced in place, and settings, history and recording
projects under `%APPDATA%\EasyShot` are kept. Without `EASYSHOT_API_TOKEN` the
new interface stays dormant, so behaviour is unchanged from 1.0.10.
