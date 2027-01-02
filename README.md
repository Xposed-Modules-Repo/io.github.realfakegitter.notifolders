# Notifolders

Notifolders groups notifications from chosen apps into collapsible folders in the Android notification shade. It consists of an LSPosed/libxposed module plus a companion app (Android 17 / SystemUI, libxposed API 102).

## Features

- Folder rows in the notification shade, including folders with a single notification
- Mixed-app folders with each app's name shown on its notifications
- Per-folder transparency (0–100%); expanding a folder makes it solid while open
- Optional Silent folder that collects silent (low/min importance or flagged silent) and background / keep-running notifications
- Custom folder order, applied live in the shade
- Empty folders stay out of the shade
- Backup & restore of folders/apps/settings to a JSON file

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

### 1.55 (versionCode 56)

- Silent folder now also catches low/min importance (soundless) notifications from assigned apps, even when the app does not mark them ongoing (for example TeraBox backup progress and completion). Alert-like notifications (calls, alarms, reminders, events, full-screen alerts) still stay outside the Silent folder.

### 1.54 (versionCode 55)

- Fixed folder rows disappearing and their notifications spilling outside the folder (for example Entertainment and Silent). Folder placeholder anchors are now posted before the summary so Android's NotificationManagerService never treats a folder group as a sparse group, and summaries/anchors use fresh tags and IDs to recover folders whose summary was previously cached as canceled by NMS.

### 1.53 (versionCode 54)

- Expanded folders can now show more than SystemUI's 8-child limit (up to 64 notifications) and scroll through them all. Normal notification groups and collapsed folders keep stock behavior.

### 1.52 (versionCode 53)

- Restart System UI now requests root first, falling back to the module broadcast.
- Folder notifications can show heads-up popups again; the alert returns to its folder afterwards.

### 1.51 (versionCode 52)

- Re-applied folder label height after SystemUI updates row limits so long notification text is not clipped.

### 1.50 (versionCode 51)

- Fixed clipped second text lines in folder notifications: rows now reserve extra height for the app-name label.

### 1.49 (versionCode 50)

- Fixed Restart System UI by registering the module's restart receiver once System UI's context is ready.

### 1.48 (versionCode 49)

- Restart System UI asks the module inside System UI to restart itself (no root prompt needed).

### 1.47 (versionCode 48)

- Added a Restart System UI button (with confirmation) to quickly reload the module and folder rows.

### 1.46 (versionCode 47)

- Added Back up and Restore backup buttons (JSON file via the system file picker).

### 1.45 (versionCode 46)

- Application ID changed to `io.github.realfakegitter.notifolders`.
- Fixed phantom folder rows: a normal folder no longer remains in the shade when its only active notification is a background keepalive routed to the Silent folder.

### 1.44 (versionCode 45)

- Initial public release: folder grouping, app labels, per-folder transparency, silent/keep-running folder, custom folder order, and live folder sorting.
