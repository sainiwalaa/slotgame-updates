# SAINIWALAA Color Flow — vX.Y.Z

> **Template only:** Replace all placeholders (`X.Y.Z`, dates, version codes, notes, and SHA-256 hashes) before publishing an actual release. Do **not** publish with placeholder text or debug APKs.

- **Release Title:** `SAINIWALAA Color Flow vX.Y.Z`
- **Version Name:** `X.Y.Z`
- **Version Code:** `<INTEGER_VERSION_CODE>`
- **Minimum Supported Version Code:** `<INTEGER_MIN_SUPPORTED_VERSION_CODE>`
- **Release Date:** `<YYYY-MM-DD>`
- **Package ID:** `com.sainiwalaa.colorflow`
- **Distribution Repository:** `https://github.com/sainiwalaa/slotgame-updates`

---

## New Features
- Describe any new player-facing features added in this release (or write `None in this release.`).

## Improvements
- Describe performance, visual, layout, accessibility, or usability improvements.

## Bug Fixes
- Describe bugs resolved in this release.

## Security & Compatibility Notes
- **Android compatibility:** Minimum Android version (`minSdk 24` / Android 7.0+ unless changed).
- **Signing:** Signed with the dedicated official **SAINIWALAA Color Flow** release certificate (same certificate as prior official releases for safe in-place upgrades).
- **Update verification:** Checked automatically via HTTPS, `version.json` validation, SHA-256 digest, package ID, `versionCode`, and signing certificate match.
- **Permissions:** Document any permission changes (or write `No new permissions added.`).

## Update Instructions
- **In-app update (recommended):** Open **Menu & Updates → Check for Updates → Download Update → Install Update**.
- **Manual update:** Download `SAINIWALAA-Color-Flow-vX.Y.Z.apk` from this release, verify its SHA-256 checksum, and install directly over the existing official app.
- **Android 8.0+ permission:** Allow **"Install unknown apps"** when prompted to install a verified update.
- **Data preservation:** Updating in-place between official releases signed with the same key preserves saved game progress and settings. Progress preservation is **not** guaranteed across builds with incompatible signing certificates.

## Known Issues
- List any known issues and workarounds (or write `No known issues reported at release time.`).

## Required Release Assets & Verification Information

Every published release must include these exact three files:

1. `SAINIWALAA-Color-Flow-vX.Y.Z.apk`
2. `SAINIWALAA-Color-Flow-vX.Y.Z.apk.sha256`
3. `version.json`

- **APK SHA-256:** `<64-CHARACTER_LOWERCASE_SHA256_FROM_RELEASE_BUILD>`
- **Verify on Windows (PowerShell):**
  ```powershell
  Get-FileHash .\SAINIWALAA-Color-Flow-vX.Y.Z.apk -Algorithm SHA256
  Get-Content .\SAINIWALAA-Color-Flow-vX.Y.Z.apk.sha256
  ```
- **Verify on Linux / macOS:**
  ```bash
  sha256sum -c SAINIWALAA-Color-Flow-vX.Y.Z.apk.sha256
  ```
- **Verify package & certificate (optional, Android SDK):**
  ```bash
  apksigner verify --verbose --print-certs SAINIWALAA-Color-Flow-vX.Y.Z.apk
  ```
  Confirm package ID is `com.sainiwalaa.colorflow` and the certificate is **not** `CN=Android Debug`.
