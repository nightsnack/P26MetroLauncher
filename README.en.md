# P26 Metro Launcher

[简体中文](README.md) · [Download 0.14.8](https://github.com/nightsnack/P26MetroLauncher/releases/tag/v0.14.8) · [Clean install test](#clean-install-test)

An Android launcher for the square display of the ZINWA P26. Arrange apps, clocks and widgets on Start. Swipe left for apps or right for news. The optional arrow stays in the upper-right corner as the tiles scroll.

| Start | Edit a tile | Choose a background |
|---|---|---|
| ![Start](screenshots/home.png) | ![Edit](screenshots/editing.png) | ![Color](screenshots/custom.png) |

## Getting started

1. Install the APK from Releases. Open P26 Metro from your app list to try it before choosing it as the Home app in Android settings. Basic use requires neither root nor Shizuku.
2. The launcher follows the system language. Swipe left, tap the gear and open **look and themes → screen+language** to change it.
3. Hold an app to pin it. Hold a tile to move or resize it. Tap the pencil to customize it. Choose **Windows Phone look** under **look and themes** for the classic toolbar shown here.
4. In **start and tiles**, scroll down the first tab to the app list shortcut. Select the arrow beside the tiles. The same tab controls spacing, columns and page order.
5. Notification access enables message previews and playback controls. You can skip it. Grant calendar, contacts and widget access only as needed.

| Welcome | Initial layout | Arrow options |
|---|---|---|
| ![Welcome](screenshots/welcome.png) | ![Default tiles](screenshots/start.png) | ![Arrow options](screenshots/arrows.png) |

## Four pages

From left to right, the default order is **Now Playing → News → Start → Apps**. Tap a letter in Apps to jump to another section. News requires a connection. Now Playing explains how to enable notification access when it is off.

| Apps | Alphabet | News | Now Playing |
|---|---|---|---|
| ![Apps](screenshots/apps2.png) | ![Index](screenshots/alphabet.png) | ![News](screenshots/news2.png) | ![Permission prompt](screenshots/playing.png) |

## Clean install test

A fresh test package on the P26 started with 12 tiles after skipping notification access. I pinned Bilibili, picked its dominant color, switched to the classic toolbar and enabled the side arrow. I saved a JSON file under **Settings → backup and profiles → backup and restore**.

After clearing only the test package, the confirmation screen showed 13 saved tiles and 12 current tiles. The extra tile, pink background and side arrow survived a restore and cold start. The language reverted to system English. Select Chinese again if needed. Widget authorization across devices remains untested.

| Settings | Grid | Backup | Restore preview |
|---|---|---|---|
| ![Settings](screenshots/zh-settings.png) | ![Grid](screenshots/zh-tiles.png) | ![Backup](screenshots/backup.png) | ![Restore](screenshots/restore.png) |

## Scope and credits

- 0.14.8 pins the side arrow and keeps manual backup and restore. Automatic sync and backup sharing have been removed.
- Package `org.zinwa.p26.metro`, version code 165. Requires Android 8.0 or later. Tested on the P26 only. The APK matches the daily installation byte for byte and uses its local debug signing key. Keep the key for updates.
- Screenshots use a separate debug package without the personal icon bundle. The guide still mentions a retired countdown tile. The initial Browser tile crops the Chrome icon.
- Private archive. No source, keys or personal backups are included. Based on [MetroWin Launcher](https://github.com/developerkenshi-coder/MetroWinLauncher), licensed under [GPLv3 or later](LICENSE). See [third-party notices](THIRD_PARTY_NOTICES.md). MetroV inspired the interactions. The personal build includes Whicons artwork. Do not redistribute this archive as-is.
