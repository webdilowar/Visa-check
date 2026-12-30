# Visa Check

**Visa Check** is a privacy-first native Android Kotlin app (Jetpack Compose + Material 3 + Room + WebView) that stores passport records and multiple visa status portal URLs strictly on your device and autofills whichever portal you choose.

---

## Features

- **Local Room Database** — Stores `PassportRecord(id, name, applicationId, passportNo, createdAt)` and saved `PortalSite(id, label, url, isSelected, createdAt)` records strictly on-device with no cloud backup or external sync.
- **Multi-Portal Switcher** — Starts with `https://bangladesh.nic.in/` and lets you add, select, or delete extra portal sites from both the Home screen and directly inside `WebViewActivity` so you can try 2–3 sites in one tap.
- **Home Screen (`MainActivity`)** — Displays saved records as boarding-pass-style cards with an interactive portal selector chip, search filtering, one-tap copy, edit, delete confirmation with undo snackbar, and an **Add Record** FAB.
- **Add / Edit Screen (`AddRecordActivity`)** — Live card preview, inline validation, and monospace ID inputs (`JetBrains Mono`) so `0`/`O` and `1`/`l` are unmistakably clear.
- **Portal Autofill (`WebViewActivity`)** — Opens your selected portal, allows live switching between saved sites, restricts navigation to saved portal hosts, and runs `assets/autofill.js` after `onPageFinished`.
- **Smart JS Injection (`app/src/main/assets/autofill.js`)** — Locates fields by `id`, `name`, `placeholder`, `<label>`, or table-cell text, sets values via the native `HTMLInputElement.prototype` value setter, and dispatches `input`/`change`/`keyup` events.
- **Zoomed Manual Captcha Overlay** — Detects the captcha `<img>`, reports its `getBoundingClientRect()` (plus a high-res same-origin canvas snapshot when available, with live WebView crop fallback) over the `@JavascriptInterface` bridge (`VisaBridge`), and opens a zoomed dialog where you type the captcha manually, refresh it if unclear, and inject + click **Check Status**.

---

## Permissions & Security

- **Only `INTERNET` permission** is declared in `AndroidManifest.xml`. No SMS, storage, location, camera, or analytics permissions.
- **Local-only data** — `android:allowBackup="false"`, and both `backup_rules.xml` and `data_extraction_rules.xml` exclude the Room database and preferences.
- **Scoped network security** — `res/xml/network_security_config.xml` blocks cleartext HTTP globally and permits it strictly for `bangladesh.nic.in` and its subdomains if needed.
- **Hardened WebView** — File access and content access are disabled, mixed content is blocked, navigation is restricted to `bangladesh.nic.in`, and all values injected into JavaScript are escaped with `JSONObject.quote(...)`.

---

## Project Structure

```text
app/src/main/
├── AndroidManifest.xml
├── assets/
│   └── autofill.js
├── java/com/example/
│   ├── MainActivity.kt              # Saved records Home screen
│   ├── AddRecordActivity.kt         # Add / edit PassportRecord form
│   ├── WebViewActivity.kt           # Portal WebView + JS bridge + captcha dialog
│   ├── data/
│   │   ├── PassportRecord.kt        # Room @Entity
│   │   ├── PassportDao.kt           # Room @Dao
│   │   ├── AppDatabase.kt           # Room singleton database
│   │   └── PassportRepository.kt    # Repository abstraction
│   └── ui/
│       ├── HomeViewModel.kt         # Reactive StateFlow + search + undo delete
│       ├── components/
│       │   └── PassportRecordCard.kt
│       └── theme/
│           ├── Color.kt
│           ├── Theme.kt
│           └── Type.kt
└── res/xml/
    ├── network_security_config.xml
    ├── backup_rules.xml
    └── data_extraction_rules.xml
.github/workflows/
└── build.yml                        # GitHub Actions release APK workflow
```

---

## Building Locally

### Requirements
- JDK 21
- Android SDK (API 37) / Android Studio

### Build Debug APK
```bash
./gradlew assembleDebug
```
Output: `app/build/outputs/apk/debug/app-debug.apk`

### Build Release APK
Set your signing credentials as environment variables and run:
```bash
export KEYSTORE_PATH=/path/to/my-upload-key.jks
export STORE_PASSWORD=your_store_password
export KEY_PASSWORD=your_key_password

./gradlew assembleRelease
```
Output: `app/build/outputs/apk/release/app-release.apk`

---

## Building with GitHub Actions

Push to `main` (or trigger manually from the **Actions** tab) to run `.github/workflows/build.yml`. The workflow uses `gradle/gradle-build-action@v3` to execute `./gradlew assembleRelease` and uploads `VisaAutoFill-release-apk` via `actions/upload-artifact@v4`.

To sign the release APK with your own key in GitHub Actions, add these repository secrets under **Settings → Secrets and variables → Actions**:

| Secret | Description |
| --- | --- |
| `KEYSTORE_BASE64` | Base64-encoded `.jks` keystore containing alias `upload` |
| `STORE_PASSWORD` | Keystore password |
| `KEY_PASSWORD` | Key password |

Encode your keystore with:
```bash
base64 -w 0 my-upload-key.jks
```

If secrets are not yet configured, the workflow generates a temporary CI-only keystore so release build verification still completes (do not publish CI-signed builds to app stores).
