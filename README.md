# ROVE Pilot Console — Public Releases

Public downloads + update manifest for **ROVE Pilot Console**.

This repo is the **release/artifacts channel** (not the source-code repo).  
The actual system behind these releases is a full custom stack engineered by **Ahmed Fadel**:

- custom PCB design (ROV joystick/controller board)
- embedded firmware (ATmega328P, safety-first)
- Windows desktop control software (ROVE Pilot Console)

---

## What this release channel is for

- Host app/firmware release artifacts
- Host `latest.json` (update manifest used by the desktop app)
- Let the app check updates and show release notes
- Provide manual download links for users

No source code is published here.

---

## What the system does (high level)

### Hardware (custom board)
A purpose-built controller board designed with real-world electrical noise in mind:
- isolation-minded architecture (field/power vs logic vs PC side)
- cleaner analog handling for joystick axes
- protected output driving stages
- safer diagnostics/programming connection
- practical, maintainable design choices for workshop/field use

### Firmware
- standalone board operation
- EEPROM-saved settings (internal MCU EEPROM)
- safety behaviors (E-Stop, lock modes, USB failsafe)
- serial diagnostics/config protocol

### Desktop app
- live telemetry dashboard
- calibration + mapping
- keyboard/gamepad simulation
- serial diagnostics + logs
- built-in HEX flashing (no avrdude on client machine)
- update checks with SHA-256 verified downloads

---

## Files in this repo

- `latest.json` — manifest consumed by ROVE Pilot Console
- release assets attached to GitHub Releases (HEX / installer / zip)

## Manifest URL used by the app
`https://raw.githubusercontent.com/medofadel100/ROVE-Joystick-Releases/main/latest.json`

---

## For users
1. Open the app
2. Go to **Updates**
3. Click **Check for Updates**
4. Download firmware/app package as needed

If automatic download is not used, download from GitHub Releases manually.

## For maintainer (release checklist)
1. Build firmware HEX / app package
2. Upload assets to a GitHub Release tag (e.g. `v1.3.0`)
3. Update `latest.json` (version, URL, sha256, size, notes)
4. Push `latest.json`
5. Verify the app detects the update

---

## Credits
**Ahmed Fadel** — PCB design, embedded firmware, desktop software, system integration.
