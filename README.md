# Notifolders

Notifolders groups notifications from chosen apps into collapsible folders in the Android notification shade. It consists of an LSPosed/libxposed module plus a companion app (Android 17 / SystemUI, libxposed API 102).

## Features

- Folder rows in the notification shade, including folders with a single notification
- Mixed-app folders with each app's name shown on its notifications
- Per-folder transparency (0–100%); expanding a folder makes it solid while open
- Optional Silent folder that collects background / keep-running notifications
- Custom folder order, applied live in the shade
- Empty folders stay out of the shade

## Requirements

- Rooted Android device with LSPosed or Vector supporting libxposed API 102
- Scope: **System UI** (`com.android.systemui`)
- Notification access and notification permission granted to Notifolders

## Install

1. Download and install the latest APK from Releases.
2. Open **Notifolders**, grant notification access and allow notifications.
3. Enable the module in LSPosed/Vector, scope it to **System UI** (`com.android.systemui`), and restart System UI.
4. Create folders, add apps, and optionally configure transparency, the Silent folder, or folder order.

## Source

https://github.com/RealFakeGitter/notifolders

## Changelog

### 1.45 (versionCode 46)

- Application ID changed to `io.github.realfakegitter.notifolders`.
- Fixed phantom folder rows: a normal folder no longer remains in the shade when its only active notification is a background keepalive routed to the Silent folder.

### 1.44 (versionCode 45)

- Initial public release: folder grouping, app labels, per-folder transparency, silent/keep-running folder, custom folder order, and live folder sorting.
