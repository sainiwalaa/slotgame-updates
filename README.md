# SAINIWALAA Color Flow — Official Android APK Releases

> **Release Status:** **No public release is currently available.** This repository will host official signed Android APK releases once the first production-signed build is verified and published.

**SAINIWALAA Color Flow** (`com.sainiwalaa.colorflow`) is a free, offline-first **Color Flow Puzzle Adventure** Android game featuring 10 themed worlds, 100+ levels, Endless Mode, and automatic local progress saving.

> **Important Notice**
> - This repository distributes **official signed Android APK releases and update metadata only**.
> - This is a family-friendly **color sorting puzzle game** — NOT a casino or slot machine game.
> - Source code, signing keys, passwords, tokens, and debug APKs are **never** stored or published here.
> - Source repository (separate): [`https://github.com/sainiwalaa/slotgame`](https://github.com/sainiwalaa/slotgame)

---

## Official Download & Metadata Endpoints

- **Official download link (latest release):** `https://github.com/sainiwalaa/slotgame-updates/releases/latest`
- **All GitHub Releases:** `https://github.com/sainiwalaa/slotgame-updates/releases`
- **Latest version metadata URL:** `https://github.com/sainiwalaa/slotgame-updates/releases/latest/download/version.json`
- **GitHub Releases API endpoint:** `https://api.github.com/repos/sainiwalaa/slotgame-updates/releases/latest`

> *Note:* Because no public release has been published yet, the `releases/latest` download and `version.json` endpoints currently return HTTP `404`.

---

## Automatic In-App Update Checking

**SAINIWALAA Color Flow** includes a built-in update checker inside **Menu & Updates**:
- **Manual check:** Tap **Check for Updates** at any time while connected to the internet.
- **Optional startup check:** A toggle inside **Menu & Updates** lets you enable automatic checking on app launch (disabled by default and throttled to at most once every 24 hours).
- **Safe offline play:** Checking for updates is completely optional; the game starts and plays normally offline.
- **Draft & prerelease protection:** The app ignores draft and prerelease entries and checks only the latest published official release.
- **Explicit confirmation:** The app shows the installed version and available version, displays download progress (with Cancel support), verifies integrity after download, and starts installation only after you tap **Install Update**.

---

## Installation Instructions (Android — New Users)

1. Once a public release is available, open the official download link:
   `https://github.com/sainiwalaa/slotgame-updates/releases/latest`
2. Download `SAINIWALAA-Color-Flow-vX.Y.Z.apk` and its matching `SAINIWALAA-Color-Flow-vX.Y.Z.apk.sha256` file.
3. *(Recommended)* Verify the APK SHA-256 checksum using the commands in [SHA-256 APK Integrity Verification](#sha-256-apk-integrity-verification).
4. Tap the downloaded APK file on your Android device.
5. If prompted on Android 8.0 or newer, allow **Install unknown apps** for your browser or file manager (see below).
6. Tap **Install**, then launch **SAINIWALAA Color Flow**.

### Android 8.0+ "Install Unknown Apps" Permission

Starting with Android 8.0 (Oreo), Android requires per-app permission before installing APKs outside an app store:
- **During in-app updates:** **SAINIWALAA Color Flow** requests **Install unknown apps** permission **only when installing a verified update**. Tap **Allow App Installs**, toggle **Allow from this source** on, then navigate back to the app to tap **Install Update**.
- **During manual browser installation:** Open **Settings → Apps → Special app access → Install unknown apps**, select your browser or file manager, and temporarily allow installation. You may turn this permission off again after installing.

---

## Update Instructions (Existing Users)

- **Recommended (in-app):** Open **Menu & Updates → Check for Updates**. If a newer official release is found, tap **Download Update**, wait for verification to succeed, and tap **Install Update**.
- **Manual update:** Download the newer `SAINIWALAA-Color-Flow-vX.Y.Z.apk` from the official **Releases** page, verify its SHA-256 checksum, and install it directly over the existing app without uninstalling.

### Game Progress & Data Preservation

- When updating **in-place** using an official APK signed with the **same release signing certificate** (and a strictly higher `versionCode`), Android preserves your completed levels, best scores, Endless Mode progress, and app settings automatically.
- **Important limitation:** Progress preservation is **not guaranteed** if the existing app and the new APK have **incompatible signing certificates** (for example, switching from a test/debug build or an unofficial copy to an official signed release). Android blocks in-place installation in that case; uninstalling the previous app removes its local app data.

---

## SHA-256 APK Integrity Verification

Always compare the computed SHA-256 digest of the downloaded APK against both `SAINIWALAA-Color-Flow-vX.Y.Z.apk.sha256` and the `sha256` field in `version.json`. Replace `X.Y.Z` with the actual version you downloaded.

### Windows (PowerShell)
```powershell
Get-FileHash .\SAINIWALAA-Color-Flow-vX.Y.Z.apk -Algorithm SHA256
Get-Content .\SAINIWALAA-Color-Flow-vX.Y.Z.apk.sha256
```
Confirm that the `Hash` value matches the 64-character hex string in the `.sha256` file (case-insensitive) and in `version.json`.

### Linux / macOS
```bash
sha256sum -c SAINIWALAA-Color-Flow-vX.Y.Z.apk.sha256
```
Expected output:
```text
SAINIWALAA-Color-Flow-vX.Y.Z.apk: OK
```
*(On macOS, if `sha256sum` is unavailable, run `shasum -a 256 -c SAINIWALAA-Color-Flow-vX.Y.Z.apk.sha256`.)*

---

## Official Release Authenticity & Signing Certificate Verification

Before offering to install any downloaded update, **SAINIWALAA Color Flow** performs automatic checks:
1. **HTTPS & host allowlist:** Downloads only over HTTPS from official GitHub domains (`api.github.com`, `github.com`, `objects.githubusercontent.com`, `release-assets.githubusercontent.com`), re-validating every redirect.
2. **Metadata validation:** Ensures `version.json` has a valid `packageId` (`com.sainiwalaa.colorflow`), semantic `versionName`, positive `versionCode`, matching `apkUrl`, valid `sha256`, and valid `minimumSupportedVersionCode`.
3. **SHA-256 check:** Compares the computed APK digest in constant time against both `version.json` and `.apk.sha256`.
4. **Archive verification:** Inspects the downloaded APK via Android `PackageManager` to confirm:
   - Package ID equals `com.sainiwalaa.colorflow`.
   - Archive `versionCode` strictly exceeds the installed version and matches `version.json`.
   - The **signing certificate SHA-256 digest** matches the currently installed app.
5. **Fail-safe deletion:** If any check fails, the downloaded file is deleted immediately, the UI shows **Verification failed**, and installation is blocked.

Manual certificate inspection (optional, requires Android SDK `apksigner`):
```bash
apksigner verify --verbose --print-certs SAINIWALAA-Color-Flow-vX.Y.Z.apk
```

---

## Version Numbering & `versionCode` Policy

Releases use semantic versioning (`MAJOR.MINOR.PATCH`) paired with a strictly increasing integer `versionCode`:
- `MAJOR`: Major gameplay or breaking release milestones.
- `MINOR`: New features, worlds, or significant enhancements.
- `PATCH`: Bug fixes, stability, and polish updates.
- **`versionCode`:** Always increases strictly (`new > previous`) and is never reused or lowered. Downgrades and duplicate `versionCode` values are blocked automatically by the release validator and the Android app.

## Minimum Supported Version Policy

Every `version.json` includes `minimumSupportedVersionCode`:
- Value is an integer satisfying `1 <= minimumSupportedVersionCode <= versionCode`.
- Indicates the oldest installed `versionCode` supported for in-place upgrade to that release.

---

## Exact Release Asset Contract

Every published GitHub Release (`vX.Y.Z`) must contain **these three required assets**:

1. `SAINIWALAA-Color-Flow-vX.Y.Z.apk`
2. `SAINIWALAA-Color-Flow-vX.Y.Z.apk.sha256`
3. `version.json`

### Illustrative `version.json` Schema

> **Illustrative example only — NOT an actual published release.** Replace placeholders with real release values generated by the build pipeline; do **not** publish this example as a real `version.json`.

```json
{
  "packageId": "com.sainiwalaa.colorflow",
  "versionName": "X.Y.Z",
  "versionCode": 2,
  "apkUrl": "https://github.com/sainiwalaa/slotgame-updates/releases/download/vX.Y.Z/SAINIWALAA-Color-Flow-vX.Y.Z.apk",
  "sha256": "REPLACE_WITH_REAL_64_CHARACTER_SHA256",
  "releaseNotesUrl": "https://github.com/sainiwalaa/slotgame-updates/releases/tag/vX.Y.Z",
  "minimumSupportedVersionCode": 1
}
```

| Field | Requirement |
| --- | --- |
| `packageId` | Must equal `com.sainiwalaa.colorflow` |
| `versionName` | Semantic version `X.Y.Z` |
| `versionCode` | Strictly increasing integer `>= 1` |
| `apkUrl` | Official HTTPS GitHub Release download URL matching `SAINIWALAA-Color-Flow-vX.Y.Z.apk` |
| `sha256` | 64-character lowercase SHA-256 hex digest matching the APK and `.apk.sha256` |
| `releaseNotesUrl` | Official HTTPS GitHub Release page URL for `vX.Y.Z` |
| `minimumSupportedVersionCode` | Integer `>= 1` and `<= versionCode` |

*(The release metadata generator also includes additional compatible fields — `tagName`, `apkAssetName`, `sha256AssetName`, and `releaseNotes` — used by the release publisher and in-app release summary.)*

---

## Troubleshooting

| Issue | Possible Cause & Resolution |
| --- | --- |
| **"No published update release was found yet."** | Expected until the first official signed release is published on this repository (GitHub returns HTTP `404`). |
| **Network error / rate limit** | Check your internet connection or wait briefly before tapping **Retry** (GitHub API applies per-IP rate limits). |
| **Download stops or is canceled** | Partial files are removed automatically. Check free storage space and network stability, then retry. |
| **Verification failed (checksum mismatch)** | The download was corrupted or tampered with and was deleted safely. Retry from the official Releases page. |
| **Verification failed (signing certificate mismatch)** | The installed app was signed with a different certificate than the release APK. Install only official signed builds; do not mix incompatible signatures. |
| **Android blocks installation** | Enable **Install unknown apps** for **SAINIWALAA Color Flow** (in-app update) or your browser/file manager (manual install), then retry. |
| **App not installed (version conflict)** | Ensure the downloaded APK has a higher `versionCode` than the currently installed version (downgrades are blocked by Android). |

---

## Security Warning

- Install **SAINIWALAA Color Flow** **only** from official releases published in **`https://github.com/sainiwalaa/slotgame-updates/releases`**.
- Never install modified APKs, files from unofficial mirrors, or builds that fail SHA-256 checksum or signing certificate verification.
- Never trust any release claiming to be official if its package ID is not `com.sainiwalaa.colorflow`.
