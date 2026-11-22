# Enzone

[![Download Enzone APK](https://img.shields.io/badge/Download-Enzone%20APK-111111?style=for-the-badge&logo=android&logoColor=white)](https://github.com/perspectivecomputing-source/enzone/releases/latest/download/Enzone.apk)

**Enzone** is a custom Android media app based on [CloudStream](https://github.com/recloudstream/cloudstream).

**Warning:** By default this app does not ship any video sources. Install extensions/repositories to add providers.

## About

Enzone is an extension-based multimedia player with tracking support. Features include:

- Ad-free (no ads)
- No analytics tracking
- Bookmarks
- Phone and TV support
- Chromecast
- Extension system for personal customization

## Build

Requirements: JDK 17+ (toolchain auto-provisioned), Android SDK.

```bat
.\gradlew.bat :app:assembleStableDebug
```

APK output:

```
app\build\outputs\apk\stable\debug\app-stable-debug.apk
```

Install:

```bat
adb install -r app\build\outputs\apk\stable\debug\app-stable-debug.apk
```

## Branding

| | |
|---|---|
| **Display name** | Enzone |
| **Application ID** | `com.krish.enzone` |
| **Logo** | `branding/enzone-logo-transparent.png` |

Internal code packages remain `com.lagradost.cloudstream3` / `com.lagradost.cloudstream4` so existing CloudStream extensions stay compatible.

## Extensions

Enzone uses the same extension model as upstream CloudStream. Add repositories in-app after install.

Documentation: [Enzone Docs](https://perspectivecomputing-source.github.io/enzonedocs/)

Extension developer guides: [Getting started](https://perspectivecomputing-source.github.io/enzonedocs/devs/gettingstarted/)

## License

See [LICENSE](LICENSE). This project is a fork of CloudStream and retains its original license terms.
