# ROVE Pilot Console — Public Releases (OTA)

Public release channel for **ROVE Pilot Console** (desktop control app + firmware HEX updates).

This repository is intentionally **artifacts-only** (no source code). It exists so the desktop app can safely check for updates and users can download verified release files manually.

---

## What this project is (quick context)
ROVE Pilot Console is a Windows desktop tool for an ATmega328P-based ROV joystick controller system. It supports:
- Live telemetry and diagnostics (serial monitor, status, input/output state)
- Calibration and output mapping
- Simulation (keyboard/gamepad) for safe testing
- Firmware flashing (`.hex`) with a built-in flasher (no avrdude on client machine)
- Applying/saving settings to the board’s **internal EEPROM** so the board runs standalone

Project author/maintainer: **Ahmed Fadel**

---

## What you will find here
- `latest.json` — manifest used by the app’s update checker
- Firmware files (`.hex`) for board updates
- App installer/package files (`.exe` / `.zip`) when published
- Release notes / version metadata in the manifest

## What is NOT here
- No source code
- No private build secrets

---

## How the app checks updates
1. App reads `latest.json` from this repo (raw GitHub URL).
2. App compares local versions vs manifest versions.
3. If a newer version exists, app shows update availability + notes.
4. Downloaded files are verified by **SHA-256** before use.

### Current manifest URL used by the app
`https://raw.githubusercontent.com/medofadel100/ROVE-Joystick-Releases/main/latest.json`

---

## Manual download (if needed)
You can download files directly from GitHub Releases:
- https://github.com/medofadel100/ROVE-Joystick-Releases/releases

---

## Maintainer release checklist (manual)
1. Build release artifacts (firmware HEX / app installer-zip)
2. Create GitHub Release tag (example: `v1.3.0`) and upload assets
3. Update `latest.json` with:
   - version(s)
   - URLs
   - SHA-256
   - file size
   - release notes (`notes`)
4. Commit + push `latest.json`
5. Open the app and click **Check for Updates**

## Security / integrity
- The app verifies downloads using SHA-256 from `latest.json`.
- Do not publish files without matching checksums.

## License / ownership
Project materials are owned by the project author unless stated otherwise.
