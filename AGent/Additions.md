# Additions

Dated log of features and intentional changes made in **this fork**.  
Newest entries at the top. One date block per work session when possible.

## How to append

```markdown
## YYYY-MM-DD

- **Feature / change name** — short description; key files or modules touched.
```

---

## 2026-11-22

- **Custom application ID** — `applicationId` set to `com.krish.cloudstream` so the APK installs beside the official CloudStream app. Namespace kept as `com.lagradost.cloudstream3`. (`app/build.gradle.kts`)
- **Custom display name** — `app_name` set to `CloudStream Local`. (`app/src/main/res/values/strings.xml`)
- **Local SDK config** — added `local.properties` with `sdk.dir` for Windows Android SDK (gitignored).
- **AGent docs** — added `architecture.md`, `Additions.md`, and `bugs.md` under `AGent/` for agent + fork tracking.
