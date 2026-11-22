<p align="center">
  <img src="branding/enzone-logo-readme.png" alt="Enzone" width="180" />
</p>

<h1 align="center">Enzone</h1>

<p align="center">
  <strong>A custom Android media app</strong> — extension-based, ad-free, built for phone &amp; TV.
</p>

<p align="center">
  <a href="https://github.com/perspectivecomputing-source/enzone/releases/latest/download/Enzone.apk">
    <img src="https://img.shields.io/badge/Download-Enzone%20APK-3d50fa?style=for-the-badge&logo=android&logoColor=white" alt="Download Enzone APK" />
  </a>
  &nbsp;
  <a href="https://github.com/perspectivecomputing-source/enzone/releases">
    <img src="https://img.shields.io/badge/Releases-All%20builds-111111?style=for-the-badge&logo=github&logoColor=white" alt="Releases" />
  </a>
  &nbsp;
  <a href="https://perspectivecomputing-source.github.io/enzonedocs/">
    <img src="https://img.shields.io/badge/Docs-Enzone%20Docs-F53B66?style=for-the-badge&logo=readthedocs&logoColor=white" alt="Enzone Docs" />
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Android-3DDC84?style=flat-square&logo=android&logoColor=white" alt="Android" />
  <img src="https://img.shields.io/badge/TV-Supported-3b65f5?style=flat-square&logo=androidtv&logoColor=white" alt="TV" />
  <img src="https://img.shields.io/badge/Chromecast-Yes-F53B66?style=flat-square&logo=googlechromecast&logoColor=white" alt="Chromecast" />
  <img src="https://img.shields.io/badge/Ads-None-111111?style=flat-square" alt="Ad-free" />
  <img src="https://img.shields.io/badge/Analytics-None-111111?style=flat-square" alt="No analytics" />
  <img src="https://img.shields.io/badge/Fork-CloudStream-1C1C20?style=flat-square&logo=github&logoColor=white" alt="CloudStream fork" />
</p>

---

## About

**Enzone** is based on [CloudStream](https://github.com/recloudstream/cloudstream). It ships as an empty player — install repositories and extensions to add your own providers.

| | |
| :--- | :--- |
| Ad-free | No ads, ever |
| Private | No analytics tracking |
| Bookmarks | Save what you're watching |
| Devices | Phone and Android TV |
| Cast | Chromecast support |
| Extensions | Personalize with community providers |

> **Note:** By default this app does not ship any video sources. Add repositories in **Settings → Extensions** after install.

---

## Branding

| | |
| :--- | :--- |
| **Display name** | Enzone |
| **Application ID** | `com.krish.enzone` |
| **Logo** | [`branding/enzone-logo-transparent.png`](branding/enzone-logo-transparent.png) |
| **README mark** | [`branding/enzone-logo-readme.png`](branding/enzone-logo-readme.png) |
| **Accent** | `#3d50fa` · `#3b65f5` · `#F53B66` |

Internal packages remain `com.lagradost.cloudstream3` / `com.lagradost.cloudstream4` so existing CloudStream extensions stay compatible.

---

## Extensions

Enzone uses the same extension model as upstream CloudStream.

1. Open **Settings → Extensions → Add repository**
2. Paste a repository URL or shortcode
3. Install the plugins you want
4. Pick a provider from Home

| Resource | Link |
| :--- | :--- |
| User docs | [Enzone Docs](https://perspectivecomputing-source.github.io/enzonedocs/) |
| Developer guides | [Getting started](https://perspectivecomputing-source.github.io/enzonedocs/devs/gettingstarted/) |
| Extension lists | [CloudStream wiki](https://cloudstream.miraheze.org/wiki/List_of_extensions) |

---

## Build

**Requirements:** JDK 17+ (toolchain auto-provisioned), Android SDK.

```bat
.\gradlew.bat :app:assembleStableDebug
```

**APK output**

```
app\build\outputs\apk\stable\debug\app-stable-debug.apk
```

**Install**

```bat
adb install -r app\build\outputs\apk\stable\debug\app-stable-debug.apk
```

Or grab a prebuilt build from [Releases](https://github.com/perspectivecomputing-source/enzone/releases).

---

## License

See [LICENSE](LICENSE). This project is a fork of CloudStream and retains its original license terms.
