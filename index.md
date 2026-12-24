# Privacy Policy — NDT (NoDownTime)

**Effective Date:** December 24, 2026  
**App Name:** NDT (NoDownTime)  
**Package ID:** `com.nodowntime.app`

---

## 1. Overview

NDT (NoDownTime) is a 100% on-device Android HTTP/HTTPS health-check monitor. Your privacy is fundamental to how the app is built: **NDT operates with zero backend servers, zero user accounts, zero analytics, and zero third-party tracking SDKs.**

---

## 2. Data We Collect or Share

**None.**

- We do **not** collect personal information, usage analytics, telemetry, crash logs, advertising IDs, or device identifiers.
- We do **not** transmit any data to the developer or any third party.
- We do **not** sell or share user data.

---

## 3. Data Stored Locally on Your Device

All app data stays strictly on your Android device in private app storage:

- **Service Configurations:** Names, endpoint URLs, HTTP methods, request bodies, schedules, retry rules, tags, validation rules, and alert preferences you enter.
- **Authentication Credentials:** Basic Auth credentials, JWT login endpoints/credentials/tokens, and custom HTTP headers you configure for your endpoints. These are encrypted locally using **Google Tink AES-256-GCM** backed by the Android Keystore.
- **Check Logs, Response Snippets & TLS Expiry:** Health-check timestamps, HTTP status codes, latencies, error messages, passive SSL/TLS certificate expiry timestamps (read from the HTTPS handshake), and optional response body excerpts (capped at 16 KB) are stored locally in an on-device SQLite (Room) database and automatically pruned according to your chosen retention period (7, 14, 30, or 90 days).
- **App Preferences:** Display and layout preferences (such as theme mode, log retention window, and Home Screen Widget settings) are stored locally in Android `SharedPreferences`.
- **Cloud Backup Disabled:** Android Auto Backup (`android:allowBackup="false"`) is disabled so your secrets and service URLs are never automatically uploaded to cloud backups.

---

## 4. Network Activity

NDT only initiates network connections in two situations:

1. **User-Configured Health Checks:** Periodic and manual HTTP/HTTPS requests sent directly from your device to the exact endpoint URLs (and optional JWT login URLs) that you configure. Any data sent to those endpoints is governed by the privacy policy of the servers you choose to monitor. HTML response previews are rendered strictly offline inside a sandboxed, JavaScript-disabled WebView with all network requests blocked.
2. **External Links Opened by You:** If you tap the optional Ko-fi link in Settings, Android opens `https://ko-fi.com/madrigals1` in your external web browser. Ko-fi is governed by its own privacy policy.

---

## 5. Android Permissions Used

NDT requests only the permissions required for reliable on-device health monitoring:

| Permission | Purpose |
|---|---|
| `INTERNET` | Perform HTTP/HTTPS health checks against your configured endpoints. |
| `ACCESS_NETWORK_STATE` | Detect offline state and avoid unnecessary checks/wake-ups when disconnected. |
| `POST_NOTIFICATIONS` | Show service outage alerts, loud alarm notifications, recovery notifications, and SSL/TLS certificate expiry warnings. |
| `SCHEDULE_EXACT_ALARM` | Optional user-granted permission for precise 1–15 minute check intervals during Android Doze mode. |
| `RECEIVE_BOOT_COMPLETED` | Automatically resume your active monitoring schedule after a device reboot. |
| `WAKE_LOCK` | Keep scheduled background check work alive briefly while an HTTP probe completes. |
| `VIBRATE` | Vibrate on outage alert notifications. |

---

## 6. Data Control, Export & Deletion

You have full control over all data stored by NDT:

- **Export / Import:** You may manually export or import your service configuration as a local JSON file via Android's system file picker in Settings.
- **Clear Logs / Delete Services:** You can clear check logs for any service or delete any service at any time inside the app.
- **Complete Deletion:** Clearing app data in Android Settings or uninstalling NDT permanently deletes all stored services, encrypted credentials, and check logs from your device.

---

## 7. Children's Privacy

NDT is a developer and server-monitoring utility not directed at children under 13, and it does not knowingly collect personal information from anyone.

---

## 8. Changes to This Policy

If this privacy policy is updated in a future release, the revised policy will be posted at this URL with an updated effective date.

---

## 9. Contact

If you have questions about this Privacy Policy, please contact the developer at:  
**`sabyrbayev.adi32@gmail.com`**

