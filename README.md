# ROVE Pilot Console — Public Releases (OTA)

This repository hosts **public release artifacts only** for the ROVE Pilot Console project.

## What is stored here
- `latest.json` — update manifest (read by the desktop app)
- Firmware `.hex` files
- Desktop app installer/package files (EXE/ZIP)
- Release notes / checksums metadata

## What is NOT stored here
- No source code
- No private development files

## How the desktop app uses this repo
1. App checks `latest.json` (GitHub Releases/latest download URL)
2. Compares app/firmware versions
3. Shows "what's new" notes (from manifest)
4. Downloads selected artifact and verifies SHA-256 before use

## Manual download
Users can always download files manually from the GitHub Releases page.

## Maintainer release checklist (manual)
1. Build/upload firmware HEX and app package to a GitHub Release tag (e.g. `v1.3.0`)
2. Update `latest.json` URLs + versions + SHA-256 + size + notes
3. Commit and push `latest.json` to this repo
4. Verify the desktop app detects the new version
