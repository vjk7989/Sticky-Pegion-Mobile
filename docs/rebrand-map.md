# Sticky Pigeon rebrand and Android build map (mobile)

Verified against G:\saas-run\mobile. RN 0.83.9, New Architecture, Expo 55 (expo-router), WatermelonDB.

## 1. Layout

app/ top-level dirs: actions/ (remote API + local actions), client/ (REST/websocket), components/ (shared UI), constants/ (preferences.ts themes, about_links.ts, push_proxy.ts), context/ (theme, server), database/ (WatermelonDB), helpers/, hooks/, init/ (launch, push, sentry), keyboard/, managers/ (session, security, intune_manager), products/ (calls, playbooks, agents), queries/, routes/, screens/, store/, i18n/ (loader), utils/.
Other roots: index.tsx (entry), assets/base (config.json, i18n/, images/, release/), share_extension/ (RN share-target UI), detox/ (e2e, separate package), fastlane/, patches/ (18 patch-package files), scripts/.

Android (android/):
- namespace and applicationId `com.mattermost.rnbeta` (android/app/build.gradle:127,141); versionCode 848, versionName 2.47.0 (:144-145). Sources: android/app/src/main/java/com/mattermost/{rnbeta,helpers}.
- Flavors: none (only `missingDimensionStrategy 'detox','full'`, :155). Source sets switch src/intune vs src/nointune on INTUNE_ENABLED (:131).
- Signing: debug = android/app/debug.keystore (alias androiddebugkey, pw android) (:167-172). Release signs only if gradle property MATTERMOST_RELEASE_STORE_FILE is set (+ MATTERMOST_RELEASE_PASSWORD, MATTERMOST_RELEASE_KEY_ALIAS) (:158-166, :183); otherwise `signingConfig null` (:216).
- Versions (android/build.gradle:2-10): Gradle 9.0.0 (gradle-wrapper.properties:3), buildTools 36.0.0, compile/targetSdk 36, minSdk 30, Kotlin 2.2.21, NDK 27.1.12297006, google-services plugin 4.4.2, firebase-messaging 24.1.0. Dependency locking ON (buildscript-gradle.lockfile, settings-gradle.lockfile).
- gradle.properties: ABIs armeabi-v7a,arm64-v8a,x86,x86_64; newArch + hermes true; Xmx4096m.
- NDK/CMake: ndkVersion pinned; no externalNativeBuild in app, but New Arch/Hermes/native libs compile C++ via CMake -> NDK + CMake required.
- Firebase: android/app/google-services.json (project_id api-7231322553409637977-752355) has clients for `com.mattermost.rn` and `com.mattermost.rnbeta`. A new applicationId needs your own google-services.json with that package or the plugin (app/build.gradle:328) fails.
- Push: FCM via CustomPushNotification.kt, helpers/CustomPushNotificationHelper.java (channels "High Importance"/"Min Importance", :226,232), ReceiptDelivery.java, NotificationReplyBroadcastReceiver.java; JS react-native-notifications (patched).
- Manifest: schemes `mattermost` (AndroidManifest.xml:89) and `mmauthbeta` (:95); ShareActivity com.mattermost.rnshare.ShareActivity (:105). Sentry gradle only if SENTRY_ENABLED=true (app/build.gradle:76-84).

iOS (list): ios/Mattermost (com.mattermost.rnbeta), ios/MattermostShare (com.mattermost.rnbeta.MattermostShare), ios/NotificationService (com.mattermost.rnbeta.NotificationService), app group group.com.mattermost.rnbeta; also Gekidou, ErrorReporting, MattermostTests, Podfile.

libraries/@mattermost: calls-native, hardware-keyboard, rnshare, rnutils, secure-pdf-viewer (file: deps, package.json:28-37). `intune` is an EMPTY dir (private submodule, .gitmodules) and is NOT in package.json deps.

Intune: everything gated on env INTUNE_ENABLED=1/true, default off.
- android/build.gradle:9,36; android/app/build.gradle:1-20,131,190-210,287-289,332 all inside `if (intuneEnabled)`; react-native.config.js:7-14 adds the dep only if enabled.
- android/app/src/nointune/java/com/mattermost/helpers/{IntuneHelper,IntuneReactActivity}.kt are the stubs compiled otherwise.
- JS callers: app/managers/intune_manager, app/utils/intune_*.ts, session_manager.ts, security_manager, login/sso screens, client/rest/users.ts (verify with `npm run tsc` after install).
- To skip: do not set INTUNE_ENABLED and do not run `npm run intune:*`. No submodule needed.

## 2. Android build prerequisites

- JDK: need 17 (Gradle 9, RN 0.83). PATH java is 22.0.1; `C:\Program Files\Java\jdk-17` exists; JAVA_HOME unset -> set it to jdk-17.
- SDK at G:\asdk (ANDROID_HOME and ANDROID_SDK_ROOT = G:\asdk in the Bash env; a stale C:\...\Android\Sdk value also appeared, check PowerShell/user env): platforms 33,34,35,35-ext14,36,36.1 (need 36 OK); build-tools 34.0.0,35.0.0,36.0.0,36.1.0 (need 36.0.0 OK); ndk 25.2.9519653, 27.0.12077973, 27.1.12297006 (needed, OK), 28.2.13676358; cmake 3.22.1 OK. cmdline-tools present.
- Node: engines ^22.11.0 || ^24.15.0, npm ^10||^11; .nvmrc 24.15.0. Active is v22.18.0 (satisfies engines). nvm has 22.21.1, 24.11.1 (FAILS ^24.15.0), 24.19.0, 24.23.0 -> use 24.19.0.
- No node_modules, no android/local.properties yet.
- postinstall (package.json:205): `patch-package && ./scripts/postinstall.sh` (bash). Copies compass-icons ttf to assets/fonts and android/app/src/main/assets/fonts, runs scripts/generate-assets.js and generate-compass-glyph-map.mjs, copies assets/sounds/* to android/app/src/main/res/raw. pod-install only on darwin; preinstall.sh is mac gems only.

Commands (Git Bash):
```
nvm use 24.19.0     # nvm-windows, from cmd/PowerShell
export JAVA_HOME="/c/Program Files/Java/jdk-17"; export PATH="$JAVA_HOME/bin:$PATH"
export ANDROID_HOME=G:/asdk ANDROID_SDK_ROOT=G:/asdk
cd /g/saas-run/mobile && npm ci
cd android && ./gradlew.bat assembleDebug -PreactNativeArchitectures=arm64-v8a
# APK: android/app/build/outputs/apk/debug/
```
Release: `assembleRelease -PMATTERMOST_RELEASE_STORE_FILE=<abs path> -PMATTERMOST_RELEASE_PASSWORD=.. -PMATTERMOST_RELEASE_KEY_ALIAS=..` (npm `build:android` uses fastlane/bundler; skip). Release has per-ABI splits (app/build.gradle:174-181).

Likely Windows failures: (1) JDK 22 default; (2) postinstall bash/cp needs Git Bash; (3) 260-char path limits in CMake/ninja for native modules (enable LongPathsEnabled; restrict ABIs); (4) google-services.json missing the new package after applicationId change; (5) dependency locking mismatch (use --write-locks); (6) github: deps (@mattermost/calls) need git/network; (7) inline-env npm scripts (`NODE_OPTIONS=... jest`) fail in cmd/PowerShell; (8) first Gradle build is slow, Xmx4096m with parallel may OOM.

## 3. Brand touchpoints

- Display name: android/app/src/main/res/values/strings.xml:2 app_name "Mattermost Beta"; lines 11,12,13,14,18 are MDM restriction strings mentioning Mattermost (6 hits). app.json: name and displayName "Mattermost". iOS: Info.plist, ios/Mattermost/i18n.
- applicationId/bundle: android/app/build.gradle:127,141; package dirs com/mattermost/rnbeta and com/mattermost/helpers; manifest; proguard-rules.pro; fastlane/; google-services.json. Easiest: change only applicationId, keep namespace.
- Deep links: AndroidManifest.xml:89 mattermost, :95 mmauthbeta; app.json expo.scheme "mattermost"; assets/base/config.json:2-3 AuthUrlScheme mmauth:// / mmauthbeta://; iOS Info.plist CFBundleURLSchemes. Server SSO redirects must match.
- Icons/splash: android/app/src/main/res/mipmap-{mdpi,hdpi,xhdpi,xxhdpi,xxxhdpi,anydpi-v26}, drawable-*, drawable-night-*, values/ and values-night/; assets/base/images; iOS Images.xcassets, SplashScreenResource.
- i18n: assets/base/i18n has 64 files. "Mattermost" counts (grep -o): en.json 19; others e.g. zh-CN 21, vi 20, be 20, ru/nl/en_AU/de/da 18, tr/sv/pl/nb_NO/ja/fr/cs 16, uk 16, it 15, zh-TW/es 14, then fewer (about 450 across ~50 non-en files). Only en.json is source; the rest come from the translation sync.
- TS: `grep Mattermost` in app/+share_extension (non-test) = 2159 lines in 2050 files, almost all `Copyright (c) 2015-present Mattermost, Inc.` license headers (leave alone). Real UI occurrences need `grep -v Copyright`.
- mattermost.com URLs in non-test TS: 31 lines. Main: app/constants/about_links.ts:5-7 (about.mattermost.com terms/privacy, forum.mattermost.com), app/constants/report_a_problem.ts:4 (reportaproblem@mattermost.com), app/utils/share_logs.ts (2), app/utils/server/index.ts, app/screens/settings/notifications/send_test_notification_notice/send_test_notification_notice.tsx, app/database/operator/utils/reaction.ts; assets/base/config.json:9-11 (WebsiteURL, ServerNoticeURL, MobileNoticeURL).
- Push proxy: server-driven; only status constants in app/constants/push_proxy.ts, verification in app/actions/remote/{general,session,entry/app,entry/common}.ts and app/actions/app/server.ts. No proxy URL hardcoded in the app.
- Telemetry/Sentry: assets/base/config.json:13-18 (RudderApiKey "", SentryEnabled false, DSNs ""); sentry.options.json (dsn "", all off); app/utils/sentry.ts returns early when disabled. Defaults already off.
- Notification channels: CustomPushNotificationHelper.java:226,232 "High Importance"/"Min Importance"; titles from server `channel_name` (:430). No brand strings.
- Themes: app/constants/preferences.ts:67 THEMES: denim (:68), sapphire (:95), quartz (:123), indigo (:150), onyx (:177). Fields: type, sidebarBg, sidebarText, centerChannelBg, buttonBg, linkColor, etc. Denim/sapphire/quartz light; indigo/onyx dark. Related: app/utils/theme/index.ts, app/context/theme/index.tsx. Plan: add sticky pigeon light/dark entries (light primary #4f46e5, bg #f7f9f3/#ffffff; dark bg #000000/#1a212b, primary #818cf8) and swap default references (grep `THEMES.denim`). Server-synced user theme can override local default.

## 4. Tests

- Jest 29.7 + jest-expo 55 preset, jest.config.js (TZ=UTC, setup test/setup.ts, timeout 30000, ignores /detox/).
- Run: `npm test` (`NODE_OPTIONS=--max_old_space_size=12000 jest --maxWorkers=4`), single file `npx jest <path>`; also `npm run tsc`, `npm run lint`, `npm run check`.
- About 786 *.test.ts(x) files under app/. Guide: docs/testing_guide.md.
- Windows: inline NODE_OPTIONS syntax fails outside Git Bash; run after `npm ci`; reduce --maxWorkers on low RAM. Detox e2e not needed.
