# Privacy Policy for subZero

**Effective Date:** 15 December 2026  
**Application:** subZero (`au.com.openwall.subzero`)  
**Canonical URL:** [subZero Privacy Policy](https://subzero.openwall.com.au/policies/privacy)

subZero is an independent, privacy-first, offline-by-default Android companion
app for NextGen Zero Motorcycles. subZero is not affiliated with or endorsed by
Zero Motorcycles Inc.

---

## 1. Core Privacy Principles

- **100% Offline by Default:** Core motorcycle management, ride recording,
  diagnostics, log viewing, and turn-by-turn dash navigation work completely
  offline. subZero makes **zero** network connections unless you explicitly
  configure and enable an optional online feature.
- **No Analytics, Ads, or Trackers:** subZero contains zero third-party
  advertising, analytics, telemetry, or crash-reporting SDKs, and uses no
  embedded `WebView`s.
- **No Cloud Backups:** Android cloud backup (`allowBackup="false"`) is
  disabled so your motorcycle identifiers, credentials, logs, and rides are
  never uploaded to Google cloud backups.

---

## 2. Data Accessed and Stored Only on Your Device

By default, all data processed by subZero remains exclusively in app-private
storage on your device:

- **Motorcycle & Bluetooth Data (`BLUETOOTH_SCAN`, `BLUETOOTH_CONNECT`):** When
  you connect to your motorcycle over Bluetooth Low Energy (BLE), subZero reads
  and stores vehicle data locally—including your Vehicle Identification Number
  (VIN), Bluetooth MAC address, custom bike name, ECU/BMS firmware and serial
  metadata, battery/charging status, ride modes, fault codes, Starcom telematics
  status/passcode, and binary MBB/BMS diagnostic logs. A foreground
  `connectedDevice` service with a persistent notification maintains your active
  BLE connection, scheduled log pulls, and dash navigation while the app is in
  the background.

- **Location Data (`ACCESS_FINE_LOCATION`, `ACCESS_COARSE_LOCATION`):**
  - **Android 10–11 BLE Scanning:** On Android 10 and 11 (API 29–30), Android
    requires location permission to scan for BLE devices. subZero uses this
    permission solely to discover your motorcycle and never derives or stores your
    location from BLE scans. On Android 12+, subZero uses `BLUETOOTH_SCAN` with
    `neverForLocation`.
  - **Ride Capture & Optional Phone GPS Fallback:** Recorded rides use your
    motorcycle's own BLE telemetry by default. Only if you explicitly enable
    **Phone GPS Fallback** and grant location permission does subZero read precise
    GPS coordinates from your phone (`LocationManager.GPS_PROVIDER`, backed by a
    foreground `location` service notification) while a ride is actively recording
    and motorcycle GPS is unavailable. Recorded routes stay in a local on-device
    SQLite database unless you manually export them (GPX, CSV, or JSON, with
    optional start/end privacy trimming or GPS removal).
- **Notifications & Installed Apps (Navigation Bridge):**
  - If you enable the optional Turn-by-Turn Navigation Bridge
    (`NotificationListenerService`), subZero inspects active notifications
    solely from the navigation apps you select (conversation and messaging
    notifications are excluded) to extract maneuver icons, distances, and road
    names and send them over BLE to your motorcycle's dashboard.
  - subZero queries launchable apps on your device locally only to display the
    navigation app picker. Neither notification content nor your list of
    installed apps ever leaves your device.
- **User-Selected Files & Local App Logs:**
  - Files you import or export (rides, `.mbtiles` offline maps, `.fup`/`.zip`
    firmware packages, navigation rules, and diagnostic or BLE packet logs) are
    accessed only via the Android system file picker (Storage Access Framework)
    and processed locally.
  - Internal app logs and crash stack traces are kept in a bounded local cache
    (`<= 512 KB`) and are never transmitted automatically. When you manually
    export app or BLE packet logs, subZero redacts sensitive identifiers (such as
    VINs, MAC addresses, emails, coordinates, and license keys).

---

## 3. Optional Online Integrations (Data Collected or Transmitted Only If You Opt In)

Openwall does not operate a proprietary telemetry or analytics server for
subZero. Network traffic occurs **only** when you explicitly enable or trigger
one of the following features. Each integration connects directly over HTTPS to
its respective service provider, whose own privacy policy governs their
processing of that data:

| Optional Feature | Recipient Host(s) | Data Transmitted When Enabled | Purpose |
| :--- | :--- | :--- | :--- |
| **Zero Cloud Account, Cypher Store & Starcom** *(Accounts)* | `api-us-cypherstore-prod.zeromotorcycles.com`, `api-eu-cypherstore-prod.zeromotorcycles.com` (Zero Motorcycles Inc.) | Email address, password, 2FA OTP code, session tokens, motorcycle VIN, and Starcom unit ID/passcode. If you register a new account in-app: also first/last name (optional), phone number, and street/billing address. | User-initiated account registration, sign-in, password reset, account deletion, and Starcom cellular telematics management. |
| **Online Firmware Updates** *(Toolbox → Firmware Update)* | `api.cloud.zeromotorcycles.com` (Zero Motorcycles Inc.) | Motorcycle VIN and updatable MBB/BMS ECU part/firmware metadata (plus developer email/credentials only if you use optional Developer Mode sign-in). Post-update diagnostic reports are never uploaded. | Checking for and downloading official `.fup` firmware packages. |
| **ZeroLogs Automatic Log Upload** *(Accounts)* | `api.zerologs.bike` (`zerologs.bike`) | Your `zerologs.bike` Bearer API key, paired device UID, `<VIN>:<ECU>` stream ID, capture timestamps, and raw MBB/BMS binary log segments. | Backing up and analyzing motorcycle ECU diagnostic logs on your `zerologs.bike` account. |
| **Online OpenStreetMap Tiles** *(Settings → Maps / Rides)* | `tile.openstreetmap.org` (OpenStreetMap Foundation) | Map tile coordinates (`z/x/y` up to zoom 19, which reflect the visible ride map area), your IP address, and a generic `subZero-Android/<version>` `User-Agent`. No user or bike IDs are sent. | Displaying street map imagery behind saved ride routes when Online Maps is enabled. |

---

## 4. Data Security

- **Encryption in Transit:** All optional network requests enforce HTTPS
  (`TLS`) with cleartext HTTP disabled (`usesCleartextTraffic="false"`) and a
  strict hardcoded host allowlist.

- **Encryption at Rest:** Saved account credentials, session tokens, API keys,
  and Starcom passcodes are encrypted on your device using hardware-backed
  **Android Keystore AES-GCM** keys (excluded from device-to-device transfers).

- **Release Log Hardening:** Verbose, debug, and informational log statements
  are stripped from release builds at compile time so identifiers and
  navigation text are not exposed to system logs.

---

## 5. Data Retention and Deletion (Including Account Deletion)

- **Local On-Device Data:** All local data remains on your device until you
  delete it. You can delete saved rides, diagnostic logs, cached map tiles,
  remembered motorcycles, navigation rules, or saved credentials directly inside
  subZero at any time, or erase everything by clearing subZero's storage in
  Android Settings or uninstalling the app.

- **Zero Cloud Account Deletion:** If you created or signed into a Zero Cloud
  account in subZero, you can permanently delete that account and unbind your
  motorcycle directly in the app via **Side Drawer → Accounts → Zero Cloud →
  Delete Account** (which deregisters the Starcom unit and user, deletes the
  Cypher Store account on Zero Motorcycles' servers, and wipes local encrypted
  credentials). Because Zero Cloud accounts are hosted by Zero Motorcycles Inc.,
  you can also request account and data deletion outside the app directly from
  Zero Motorcycles via their privacy/support channels at
  `https://zeromotorcycles.com/privacy-policy`.

- **`zerologs.bike` Data Deletion:** Tapping **Remove** in **Side Drawer →
  Accounts → zerologs.bike** immediately deletes your local API key and stops
  future uploads. To manage or delete previously uploaded log streams or your
  `zerologs.bike` account, visit `https://zerologs.bike`.

---

## 6. Children's Privacy

subZero is a motorcycle utility intended for licensed riders and adult vehicle
owners. It is not directed at children under 13 (or the minimum age required in
your jurisdiction) and does not knowingly collect personal information from
children.

---

## 7. Changes to This Policy & Contact Us

We may update this Privacy Policy from time to time as subZero evolves; updates
will be published with a revised **Effective Date** at the top of this
document.

For privacy questions or requests regarding subZero, contact Openwall at:

- **Support Forum:** [subZero Discussions on GitHub](https://github.com/subzero-app/subzero-app.github.io/discussions)
- **Bug Tracker:** [subZero Issue Tracker on GitHub](https://github.com/subzero-app/subzero-app.github.io/issues)
- **Website:** [https://subzero.openwall.com.au/](https://subzero.openwall.com.au/)
