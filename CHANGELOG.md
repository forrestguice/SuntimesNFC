### ~

### v0.1.3 (2026-12-08)
* adds "Material You" app themes (Android 12+).
* adds translation to Italian (it) (contributed by McCio) (#5).
* updates targetSdkVersion (33 -> 34) (Android 14).
* updates `agp` (8.5.2), `gradle-wrapper` (8.7), and `SuntimesAddon` (0.5.1) dependencies.
* the source code is now mirrored to Codeberg (https://codeberg.org/forrestguice/SuntimesNFC).
* this release rotates the apk signing key.

### v0.1.2 (2025-11-07)
* fixes bug where NFC tags cannot be scanned on Android 12+ (#3).
* allows app backup on Android 12+.
* adds themed app icon (Android 13+).
* adds "online help" button to the help dialog.
* updates `agp` (7.2.2), `gradle-wrapper` (7.6.6), and `SuntimesAddon` (0.4.3) dependencies.

### v0.1.1 (2023-08-05)
* adds support for "text size" and "high contrast" app themes.
* updates targetSdkVersion (31 -> 33) (Android 13); updates androidx libraries.
* updates SuntimesAddon dependency (v0.4.0).

### v0.1.0 (2023-02-01)
* dismiss Suntimes Alarms using an NFC tag; implements `suntimes.action.DISMISS_CHALLENGE`.
