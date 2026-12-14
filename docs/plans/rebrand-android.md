# Plan: Sticky Pigeon mobile rebrand + Android APK (Windows)

Source: lean-planner, 2026-12-14. Map: `docs/rebrand-map.md`. ADRs live in
`G:\saas-run\mattermost\architecture-record-document.md` (ADR-012 covers mobile).

## Key findings
- **CRLF breaks the build.** The working tree is CRLF (`core.autocrlf=true`), which breaks
  `scripts/postinstall.sh` and the 18 patches. W0.1 switches the tree to LF.
- **`isBetaApp` turns false.** It is computed from `applicationId.includes('rnbeta')`
  (`app/utils/general/index.ts:52`), so the new id is not a beta app. Both `AuthUrlScheme` and
  `AuthUrlSchemeDev` become `stickypigeonauth://`.
- **Use a release build.** A debug APK needs Metro running. `assembleRelease` signs with the debug
  key when `MATTERMOST_RELEASE_*` is unset (`app/build.gradle:186-196`), which gives a standalone
  APK. That is the deliverable.
- **Server-side scheme changes.** The webapp emits `mattermost://` (`linking_landing_page.tsx:77`),
  and the server's default auth schemes are `public/model/config.go:349-350`. These are covered by
  SV1/SV2 in the server repo.
- **Change only applicationId.** Keep the Android `namespace` `com.mattermost.rnbeta` and the
  Kotlin/Java packages. AGP R/BuildConfig and relative manifest names depend on them.

## Build environment (MENV, Git Bash)
```
export JAVA_HOME="/c/Program Files/Java/jdk-17"; export PATH="$JAVA_HOME/bin:/c/Program Files/nodejs:$PATH"
export ANDROID_HOME=G:/asdk ANDROID_SDK_ROOT=G:/asdk GRADLE_USER_HOME=G:/gradle-home npm_config_cache=G:/npm-cache TEMP=G:/tmp TMP=G:/tmp
export GRADLE_OPTS="-Djava.io.tmpdir=G:/tmp" npm_config_script_shell="C:/Program Files/Git/bin/bash.exe" NODE_OPTIONS=--max_old_space_size=8192
```
- **Node:** system Node 22.18 (nvm's 24.11.1 fails `^24.15.0`).
- **Disk:** expect 8–12 GB in total; need ≥15 GB free on G:.
- **Workflow:** work in place with no worktrees, one heavy job at a time, and the orchestrator commits each green sub-task.

## Scope anchors
| Area | Anchors |
|---|---|
| Display name | `strings.xml:2,11-14,18`; `app.json` displayName (`name` "Mattermost" stays: `index.tsx:70`, `MainActivity.kt:27`) |
| App id | `android/app/build.gradle:141` (namespace `:127` stays) |
| Firebase | `android/app/google-services.json` (plugin `app/build.gradle:328`) → placeholder for `com.stickypigeon.app` |
| Schemes | `AndroidManifest.xml:89,95`; `app.json` expo.scheme; `assets/base/config.json:2-3`; fixtures `test/setup.ts:81`, `app/init/launch.test.ts:108` |
| Bundle-id list | `app/screens/settings/about/about.tsx:36` |
| i18n | `assets/base/i18n` 64 files, 441 hits (en 19; `:1701` copyright stays); en.json via `npm run i18n-extract` |
| defaultMessages | ~17 lines in ~14 files (see the MI2 list in the planner report) |
| Literals | `init/managed_app.ts:46`, `managers/security_manager/index.ts:871`, `screens/terms_of_service/terms_of_service.tsx:94`, `utils/alerts/index.ts:300,327,402,429`, `utils/share_logs.ts:28,46` |
| Links | `constants/about_links.ts:5-7` (MANUAL `about.` host), `constants/report_a_problem.ts:4`, `send_test_notification_notice.tsx:55`, `utils/server/index.ts:227`, `utils/share_logs.ts:57`, `config.json:9`. Keep `config.json:10-11`, `use_external_link.ts:33`, `create_test_connection.ts` |
| Themes | `app/constants/preferences.ts:67-203`; `types/api/preferences.d.ts:4-42`; `utils/theme/index.ts:183-198`; `context/theme/index.tsx:27-32`; 68 files use `THEMES.<preset>`; 12 snapshots |
| Android art | 25 mipmaps, 20 splash files, `values{,-night}/colors.xml` splashscreen_bg → #f7f9f3 / #000000 |
| In-app art | `assets/base/images/icon.png` 152² only. Assets build through `node scripts/generate-assets.js` into `dist/assets` |
| Fonts (optional) | `assets/fonts`, `android/app/src/main/assets/fonts`, `utils/typography.ts:12-16`, `utils/markdown/index.ts:31` |
| iOS (no build here) | `com.mattermost.rnbeta` in 3 Info.plist, 3 entitlements, pbxproj; AppIcon/Splash sets |

## Sub-tasks
| Wave | Id | Lane | Title | Size | Deps |
|---|---|---|---|---|---|
| W0 | W0.1 | orch | `core.longpaths true`, `core.autocrlf input`, re-checkout (LF); G: dirs; `android/local.properties` | S | disk ≥15 GB on G: |
| W0 | W0.2 | runner | `npm ci` | M | W0.1 |
| W0 | W0.3 | runner | JS baselines: tsc, lint, i18n-extract clean, jest json | M | W0.2 |
| W0 | W0.4 | runner | Gradle baseline `assembleDebug -PreactNativeArchitectures=arm64-v8a` (unmodified app) | L | W0.2 |
| W1 | MTH1 | D1 | Theme core + `THEMES.<old>` → new keys (scripted, 68 files) | L | W0 |
| W1 | MID | D2 | applicationId `com.stickypigeon.app` + placeholder google-services.json | M | W0 |
| W1 | MA1 | D3 | `G:/saas-run/mattermost/branding/build_mobile_assets.py --mobile-root` (45 res PNGs, icon.png, colors.xml, white notification icon, `--verify`) | L | W0, server A1 |
| W1 | MN1→MSCH | D4 | Display name; then schemes `stickypigeon` / `stickypigeonauth` + config.json + fixtures | S+M | W0 |
| W2 | MTH2 | D1 | Theme tests + snapshots (only hex/theme-name diff lines); commit with MTH1 | M | MTH1 |
| W2 | MI1 | D2 | Locale catalogs via server `rebrand_text.py` (explicit paths) | M | server I1 |
| W2 | MIOS1 | D3 | iOS ids/names/schemes (plists parse; untestable build) | M | MSCH |
| W2 | ML1 | D4 | Links via `rebrand_links.py ts` + `PRODUCT_LINK_BASE` in `about_links.ts` + hand MANUAL edits | M | server L0 |
| W3 | MF1 | D1 | (optional, user approval) DM Sans / Space Mono TTFs | L | MTH2 |
| W3 | MI2→MLIT | D2 | defaultMessage sweep + extract; then fallback literals | M+S | MI1 |
| W3 | MIOS2 | D3 | iOS art via `--ios` | S | MA1 |
| W4 | MB1 | runner | Gate: `npm run check`, jest ⊆ baseline failures, `assembleRelease` arm64 → aapt shows `com.stickypigeon.app` / `Sticky Pigeon`, JS bundled | L | all |

Server-repo tasks (in the main todo):
- **SV1:** `config.go:349-350` default schemes, with `stickypigeonauth://` first and the old ones kept.
- **SV2:** `linking_landing_page.tsx:77` → `stickypigeon`.

## Do not rename
- Kotlin/Java packages and the Android namespace; `com.mattermost.rnshare.ShareActivity`;
  `@mattermost/*` libs; npm name.
- Registered component names `Mattermost`/`MattermostShare`; `app.json` `name`; resource names;
  i18n ids; testIDs.
- Gradle props `MATTERMOST_RELEASE_*`, `INTUNE_ENABLED`; intune stubs.
- UA `Mattermost Mobile/`; `X-Mattermost-*` headers; cookies; push constants; legacy theme
  type names (map keys).
- `Mattermost, Inc.` and license names; NOTICE URLs; plugin and service names ("Mattermost Calls"
  does change to "Sticky Pigeon Calls").
- Code comments, fixture hosts, fastlane/, detox/, .github/.

## Risks
| Risk | Handling |
|---|---|
| CRLF | W0.1 switches to LF; scripts write `newline=''` |
| Disk | Gate on ≥15 GB on G:; arm64-v8a only; `gradlew --stop` and remove `.cxx` between builds |
| Long paths | LongPathsEnabled=1 already; `core.longpaths`; fallback `subst M:` |
| google-services | The placeholder client matches the applicationId with format-valid dummies; push stays off until the real file arrives |
| SSO scheme | SV1 server default; admin note: `mmctl config set NativeAppSettings.AppCustomURLSchemes "stickypigeonauth://" "mmauth://" "mmauthbeta://"` |
| Intune | Never set `INTUNE_ENABLED` |
| Stale `dist/assets` | `node scripts/generate-assets.js` before jest/tsc/build |

## User actions
- Free disk space.
- Approve the font download (MF1).
- Provide a real `google-services.json`.
- Create a release keystore outside the repo, with props in `G:/gradle-home/gradle.properties`.
- Device smoke test: `adb install -r app-release.apk`.
