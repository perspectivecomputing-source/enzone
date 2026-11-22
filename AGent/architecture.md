# Architecture

High-level map of this CloudStream fork. Update when modules, packaging, or UI architecture change.

## Overview

CloudStream is an **extension-based media player**. The core app ships with no video sources; providers are loaded as plugins/extensions. This fork is based on [recloudstream/cloudstream](https://github.com/recloudstream/cloudstream).

| Item | Value |
|------|-------|
| **Display name** | CloudStream Local |
| **Application ID** | `com.krish.cloudstream` |
| **Code namespace** | `com.lagradost.cloudstream3` (unchanged — avoids a full package rename) |
| **Primary UI** | Android (`:app`) |
| **Cross-platform direction** | Kotlin Multiplatform + Compose (see `COMPOSE.md`) |

## Gradle modules

```
CloudStream (root)
├── :app          Android application (phone + TV)
├── :shared       KMP shared UI / logic (androidMain, commonMain, jvmMain)
├── :library      KMP library (providers, core APIs; android / jvm / web)
├── :desktopApp   Desktop JVM target
└── :docs         Documentation module
```

Defined in `settings.gradle.kts`.

## Android app (`:app`)

Entry: `MainActivity` / `MainActivityScreen` under  
`app/src/main/java/com/lagradost/cloudstream3/`.

| Package area | Role |
|--------------|------|
| `ui/` | Screens, fragments, Compose UI, settings (incl. extensions) |
| `mvvm/` | Legacy MVVM helpers (migration toward MVI — see `COMPOSE.md`) |
| `plugins/` | Plugin/extension loading, voting API, plugin manager hooks |
| `network/` | Networking helpers |
| `services/` | Background services |
| `receivers/` | Broadcast receivers |
| `subtitles/` | Subtitle handling |
| `syncproviders/` | Tracking sync (MAL, AniList, Simkl, etc.) |
| `utils/` | Downloads, video skip, UI helpers, serializers |
| `actions/` | Intent / action helpers |
| `widget/` | Custom views / layout managers |

**Application class:** `CloudStreamApp` — context, prefs keys, shared app state.

**Build flavors (typical):** `stable`, `prerelease`, `debug` suffixes via `applicationIdSuffix` in `app/build.gradle.kts`.

**Local build:** `local.properties` → `sdk.dir` (gitignored). Tracking API keys can be added there when needed.

## Shared & library (KMP)

- **`:library`** — provider/API surface shared across targets (`commonMain`, `androidMain`, `jvmMain`, `webMain`).
- **`:shared`** — multiplatform UI pieces and shared Kotlin used by Android/desktop.
- **`:desktopApp`** — JVM desktop shell over shared code.

Direction of travel (from `COMPOSE.md`):

1. **MVI** instead of loose MVVM (single immutable state + sealed events).
2. **KMP-compatible libraries only** for new shared code.
3. Compose UI migration without dropping existing features.

## Extension / plugin model

- Extensions are installed at runtime; they supply search, load, and stream sources.
- Plugin management UI lives under `ui/settings/extensions/`.
- Plugin APIs and voting live under `plugins/` (e.g. `VotingApi`, `PluginManager`).
- Official stance: no built-in copyrighted sources; users install repos/extensions themselves.

## Data & side effects (conceptual)

```
UI (Fragment / Compose)
    ↓ events / calls
ViewModel / MVI store
    ↓
Domain helpers (utils, syncproviders, plugins)
    ↓
Network / local storage (prefs via CloudStreamApp keys, downloads)
```

Persistence is mostly local (preferences, download files). Sync providers talk to external tracking APIs when configured.

## AGent folder (this tree)

Agent operating docs for this workspace — not part of the shipped APK.

| Path | Purpose |
|------|---------|
| `architecture.md` | This file — system design |
| `Additions.md` | Dated feature / change log for our fork |
| `bugs.md` | Reported issues and fixes |
| `agent/` | Durable agent context and rules |
| `apps/` | App inventory / status |
| `diary/` | Day-by-day work log |

## Related docs

- Root `README.md` — product overview, install, contributing
- `COMPOSE.md` — Compose / MVI / KMP migration guide
- `AI-POLICY.md` — AI contribution policy
- `library/README.md`, `shared/readme.md` — module notes
