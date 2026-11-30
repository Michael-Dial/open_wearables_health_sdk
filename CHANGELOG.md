## Unreleased

* **OWSync 1.4.2: a Samsung device Samsung Health no longer lists is not described as the phone.** The Android SDK pin moves from upstream `the-momentum/open_wearables_android_sdk` `v0.13.1` to the lab's fork at `06e8aa3609` (JitPack `com.github.Michael-Dial.open_wearables_android_sdk:sdk:06e8aa3609`): `v0.13.1` plus Michael-Dial/open_wearables_android_sdk#1. With the Samsung Health provider, a record whose device id was missing from the connected-device list (a watch since unpaired, a ring no group returned) was sent with the phone's manufacturer, model and name and typed `phone`; it now keeps its device id and sends no description. `"Unknown"` placeholders are sent as null. Health Connect is unchanged. Android only; the iOS build is unaffected.
* **OWSync 1.4.1: background sync no longer stalls until the app is opened.** The iOS SDK pin (Podfile, `Podfile.lock` and `Package.swift`) moves to `de42b4a` (Michael-Dial/open_wearables_ios_sdk#16). Every HealthKit delivery shared one background task, and the first piece of work to finish ended it: a delivery arriving while a sync was running ended the time that sync was using, iOS suspended OWSync mid-run, and the frozen run blocked every later delivery and background task until the app was opened. Each sync now holds its own background time until it ends; a sync whose time runs out stops cleanly and asks for a processing task, so the next wake starts fresh. The podspec is unchanged in that range, so `Podfile.lock`'s checksum stays as it was.
* **OWSync 1.4.0: overnight data without opening the app, and pool-swim lap fields.** The iOS SDK pin (Podfile, `Podfile.lock` and `Package.swift`) moves to `0b819c3` (Michael-Dial/open_wearables_ios_sdk#14).
  - Port of upstream #81 (closed upstream without merging): a HealthKit read refused because the phone is locked now leaves a persisted flag and re-submits both background tasks, so sleep and early-morning workouts written overnight reach the backend from a background task or the next foreground instead of waiting for the user to open OWSync. Background tasks skip the read while locked and complete when their sync ends instead of after a fixed 20s/25s wait.
  - Upstream #79 (open upstream): each workout `laps` entry carries `strokeStyle` and, on iOS 16+, `swolf` as typed values. Older servers ignore the new keys.
  The podspec is unchanged in that range, so `Podfile.lock`'s checksum stays as it was.
* **OWSync 1.3.0: send all history again.** While sync is running, "Send All History Again" (after a confirmation) stops sync, calls `resetAnchors()`, and starts again with `syncDaysBack: 0`, which both native SDKs read as no limit, so the first run uploads every Health record the phone holds, however old. Open Wearables keys each sample on source, type and time, so nothing is stored twice; what the re-send adds is the per-source device and app description Open Wearables now keeps (Michael-Dial/open-wearables#122), for data synced before it existed. The days-back picker is set back to full history to match.
* **OWSync 1.2.0: device provenance and the real device behind third-party writes.** The iOS SDK pin (Podfile, `Podfile.lock` and `Package.swift`) moves from `8c9af27` to `45587e0` (Michael-Dial/open_wearables_ios_sdk#13). Two changes reach participants:
  - Every record's source now carries the device's firmware version, HealthKit's local device identifier and UDI, and the writing app's version, each only when HealthKit has one. Open Wearables records them as dated provenance per data source (Michael-Dial/open-wearables#122), so a firmware or app update partway through a study shows beside its data. A backend without #122 ignores them.
  - From the fork's merge of upstream #73: a third-party writer's records (Oura, WHOOP, a Bluetooth strap) report the writer's own `HKDevice` model, or none, instead of the iPhone that relayed them. The Open Wearables fork already handles this (upstream #1882).
  The podspec is unchanged in that range, so `Podfile.lock`'s checksum stays as it was. Upstream's workout routes also arrive with the pin; Dart's `HealthDataType` has no `workoutRoute`, so OWSync does not request them.
* **OWSync 1.1.1: percentages on a 0-100 scale.** The iOS SDK pin (Podfile, `Podfile.lock` and `Package.swift`) moves to `8c9af27`, the fork's merge of upstream #77: body fat, walking asymmetry, walking double support and workout humidity are sent on a 0-100 scale like SpO2, and the SDK reports version `0.17.0`. The podspec's native dependency moves from `~> 0.16.0` to `~> 0.17.0`, which the new pin needs to resolve. **Deploy the Open Wearables backend with the-momentum/open-wearables#1986 (Michael-Dial/open-wearables#105) before shipping this build**: an older backend multiplies these values by 100 again, so body fat 30.4 would be stored as 3040, and a later upgrade does not correct those rows.
* **OWSync 1.1.0: upstream 0.0.26 (all HealthKit dietary types).** Merges the-momentum/open_wearables_health_sdk 0.0.26. Dart's `HealthDataType` gains the 34 remaining HealthKit dietary quantity types, and OWSync authorizes `HealthDataType.values`, so it now requests them, and HealthKit food entries with them. Participants already syncing see a Health permission sheet for the new types on their next launch (the session-restore authorization), and what they grant uploads grouped by meal. The backend needs Open Wearables 0.10.0 or later. The iOS SDK pin (Podfile, `Podfile.lock` and `Package.swift`) moves to `3177803`, the fork's merge of upstream #75: every `/sync` upload now carries `X-Open-Wearables-App-State` and `X-Open-Wearables-Sync-Trigger`, which the backend logs as `app_state` and `sync_trigger`, so server logs show whether a batch came from a HealthKit wake, a BGTask, launch or foreground, and whether the app was in the background. `Info.plist` gains `ITSAppUsesNonExemptEncryption = false`, so App Store Connect stops asking about export compliance on every build. Upstream's UIScene change was already in the fork; the fork's `AppDelegate` with its launch restore is kept.
* **OWSync 1.0.4: HRV RMSSD whatever Xcode builds it.** The iOS SDK pin (Podfile, `Podfile.lock` and `Package.swift`) moves to `d8cf100`, which names HealthKit's iOS 27 RMSSD type by raw value instead of behind `#if compiler(>=6.4)`. Under that guard a build from a pre-27 Xcode compiled RMSSD out with no error: OWSync never asked for or uploaded it while SDNN kept syncing. The pin also follows the fork to its new home, `Michael-Dial/open_wearables_ios_sdk`, rather than relying on GitHub's redirect from `dial203/dial203-open_wearables_ios_sdk`; the SPM product's package identity changes with the URL.
* **OWSync 1.0.3: iOS SDK 0.16.0.** The iOS SDK pin (Podfile, `Podfile.lock` and `Package.swift`) moves to `f7b8013`, the fork's merge of upstream 0.16.0 (heart rate recovery, all HealthKit dietary types and food correlations). The podspec's native dependency moves from `~> 0.15.0` to `~> 0.16.0`, which the new pin needs to resolve. No change in what OWSync collects: Dart's `HealthDataType` still lists only five dietary types and no food correlation, so the new dietary types are not requested.
* **OWSync 1.0.2: reopening the app syncs.** The iOS SDK pin (Podfile and `Package.swift`) moves to `9df024f`, which adds to the launch restore that reopening a suspended app runs an incremental sync, at most every 2 minutes. A suspended app keeps its observers, so the launch catch-up never runs for it, and new data waited for a delivery or a manual stop and start.
* **OWSync background sync after the UIScene change (iOS)**: Apple Health data reached the backend only while OWSync was open, or after stopping and restarting sync. Since OWSync adopted the UIScene lifecycle the Flutter engine starts with the scene, which a background launch never connects, so Dart's `configure` never ran when HealthKit woke the app and no observer query was there to receive the delivery. `AppDelegate` now calls the native SDK's `restoreBackgroundSyncAtLaunch()` in `didFinishLaunching`. The SPM iOS SDK pin and the example app's Podfile pin move to `cd4a4da` of `dial203/dial203-open_wearables_ios_sdk`. OWSync 1.0.1.
* **Beat-to-beat capture (iOS, dial203 fork)**: `HealthDataType.heartbeatSeries` authorizes Apple Watch heartbeat series. Which series are uploaded is decided per participant on the backend (`off`, `sleep`, `all_day`, plus requested windows); the native SDK reads those instructions after each sync. Each beat arrives as the interval in ms since the previous beat at the beat's own time, in the backend's `pulse_to_pulse_interval` series. The SPM iOS SDK pin and the example app's Podfile pin move to `f41a35a` of `dial203/dial203-open_wearables_ios_sdk`. Ignored on Android, and under CocoaPods unless the app's Podfile points `OpenWearablesHealthSDK` at the fork (the podspec alone resolves upstream `~> 0.15.0`).

## 0.0.28

* Bumped native Android SDK from `v0.13.2` to `v0.13.3`.
  - **Release builds with AGP 9 no longer crash on start**: apps built with Android Gradle Plugin 9.0 and `isMinifyEnabled = true` crashed before the first frame in `androidx.startup.InitializationProvider` (`Failed to create an instance of class androidx.work.impl.WorkDatabase`). R8 9.0 removed the constructor Room uses to create WorkManager's database. The SDK now uses WorkManager 2.12.0 and ships keep rules for it. Apps on AGP 8 were not affected. Apps that added their own Room keep rules for this can drop them.
  The fork keeps its own pin (`com.github.Michael-Dial.open_wearables_android_sdk:sdk:06e8aa3609`); OWSync is being retired, so it does not move.

## 0.0.27

* Bumped native Android SDK from `v0.13.1` to `v0.13.2`.
  - **Health Connect authorization no longer fails after the data grant**: when the user granted data types, `requestAuthorization` now returns `true` even if the follow-up background/history permission request fails. Before, on Android 14+ devices without the Health Connect app package, the fallback screen could not be opened and the whole call returned `false`. Background and history read are now requested only when Health Connect reports them available.
  The fork keeps its own pin (`com.github.Michael-Dial.open_wearables_android_sdk:sdk:06e8aa3609`); OWSync is being retired, so it does not move.

## 0.0.26

* Bumped native iOS SDK dependency from `~> 0.15.0` to `~> 0.16.0` (CocoaPods and SPM).
  - **Heart rate recovery**: `HealthDataType.heartRateRecoveryOneMinute` (iOS 16+), the one-minute post-workout HR drop Apple Watch writes after a recorded workout.
  - **HRV RMSSD**: `HealthDataType.heartRateVariabilityRMSSD` (iOS 27+, built with Xcode 27). Skipped on older iOS versions and older Xcode builds.
  - **All HealthKit dietary types** (#58): `HealthDataType` now includes all 39 dietary quantity types (fiber, sugar, fats, cholesterol, sodium, vitamins, minerals, caffeine…). Requesting any dietary type also reads HealthKit food entries, so nutrients are grouped by meal. Requires Open Wearables 0.10.0 or later.
  - New types are iOS-only and are ignored on Android.
* iOS Swift Package Manager support (#52). CocoaPods still works.

## 0.0.25

* Bumped native Android SDK dependency from `v0.13.0` to `v0.13.1` (JitPack `com.github.the-momentum.open_wearables_android_sdk:sdk:v0.13.1`).
  - A partial Health Connect or Samsung Health grant is enough. Sync uploads the granted types, and Start Sync appears after that screen.
  - Samsung `activeEnergy` is active calories, not distance reported as kcal.
  - Samsung steps and active calories re-read the last 48 hours, aligned to the hour, so a late watch batch can replace that hour.

## 0.0.24

* Bumped native Android SDK dependency from `v0.12.0` to `v0.13.0` (JitPack `com.github.the-momentum.open_wearables_android_sdk:sdk:v0.13.0`).
  - Incremental sync uses Health Connect change tokens and Samsung `readChanges`, so backfilled records are no longer dropped.
  - Background sync starts immediately and retries when the device is locked. An open app reads 2000 records per page; background stays at 100.
  - `signOut()` tells the backend the connection was removed. Every `signIn()`, and switching between Samsung Health and Health Connect, starts a full export.
  - Samsung workout codes are sent as activity names, and integer body-composition values are no longer dropped.
  - Implausible timestamps are rejected, and Health Connect history permission is requested so full export is not limited to the recent window.

## 0.0.23

* Bumped native iOS SDK dependency from `~> 0.14.0` to `~> 0.15.0`.
* **iOS workout effort** (#51): `HealthDataType` now includes `workoutEffortScore` and `estimatedWorkoutEffortScore` (iOS 18+), plus the iOS aliases `restingEnergy` and `bloodOxygen`.
* **iOS tokenRefreshURL**: `configure(host:, tokenRefreshURL:)` forwards an optional absolute refresh endpoint to the native iOS SDK when the auth/mint server is not the sync host. Ignored on Android.
* **iOS cycling metrics** (#44 / #63): `HealthDataType` now includes `cyclingPower`, `cyclingCadence`, `cyclingSpeed`, and `cyclingFunctionalThresholdPower` so `HealthDataType.values` requests them during HealthKit authorization.
* **iOS running dynamics** (#13 / #55): `HealthDataType` now includes `runningPower`, `runningVerticalOscillation`, and `runningGroundContactTime` so `HealthDataType.values` requests them during HealthKit authorization.

## 0.0.22

* Bumped native Android SDK dependency from `v0.11.2` to `v0.12.0`.
  - Health Connect now reads power, speed, cycling cadence, and total calories (previously dropped silently).
  - Workout sessions include HR / power / speed / distance / calorie / cadence aggregates.
  - Descending pagination no longer re-includes range records; record-count page size capped at Health Connect's 5000 limit.

## 0.0.21

* Bumped native iOS SDK dependency from `~> 0.13.0` to `~> 0.14.0`.
* Bumped native Android SDK dependency from `v0.10.0` to `v0.11.2`.
* **iOS: fixed sync loop** — full export no longer gets poisoned into an infinite re-upload of old data on first-upload failure. Anchor capture errors and outbox retry storms also fixed.
* **Historical sync banner**: example app now shows "Historical data sync in progress" with a live record count while the initial export runs, and keeps the screen awake until it completes (`wakelock_plus`).
* **New `getSyncStatus()` keys**: `initialExportDone` and `isSyncing` exposed on both platforms.

## 0.0.20

* Bumped native iOS SDK dependency from `~> 0.12.0` to `~> 0.13.0`.
* Bumped native Android SDK dependency from `v0.9.0` to `v0.10.0`.
* **Sync telemetry**: both iOS and Android SDKs now send diagnostic events (`sync_start`, per-type `sync_end`, `device_state`) to the `/logs` endpoint during initial full syncs.
* **Android: auto full export**: first sync now automatically runs as full export, matching iOS behavior.
* **Android: fixed OkHttp connection leaks** in sync uploads and log requests.

## 0.0.19

* Bumped native iOS SDK dependency from `~> 0.11.0` to `~> 0.12.0`.
* **Source device name**: health data payloads now include a human-readable device `name` field alongside existing source metadata (via iOS SDK 0.12.0).

## 0.0.18

* Bumped native iOS SDK dependency from `~> 0.10.0` to `~> 0.11.0`.
* Bumped native Android SDK dependency from `v0.8.0` to `v0.9.0`.
* **Smarter disconnect behavior**: transient network errors during token refresh no longer force user sign-out — only genuine authentication failures (401/403) trigger disconnect.
* Added Sentry error logging to the example app for disconnect events and sync failures.

## 0.0.17

* **Breaking: Foreground service type changed from `dataSync` to `health`** to comply with Google Play policy. Apps must update their Play Console FGS declaration from "Data Sync" to "Health" and remove any manual `<service android:foregroundServiceType="dataSync">` from their `AndroidManifest.xml` — the SDK now provides the correct declaration via manifest merge.
* Added `FOREGROUND_SERVICE_HEALTH` and `HIGH_SAMPLING_RATE_SENSORS` permissions to the plugin manifest.
* Updated README with Android foreground service requirements, Play Console declaration guide, and mandatory `setSyncNotification()` usage.
* Bumped native Android SDK dependency from `v0.7.0` to `v0.8.0`.

## 0.0.16

* Bumped native iOS SDK dependency from `~> 0.9.0` to `~> 0.10.0`.
* Bumped native Android SDK dependency from `v0.6.0` to `v0.7.0`.
* Fixed `isSignedIn` returning `true` after `signOut()` — Dart-side state is now always cleared in a `finally` block.
* Fixed Android `signOut()` hanging if native call throws — wrapped in `try-catch` with guaranteed `result.success()`.
* Added `setSyncNotification(title, text)` — customize the Android foreground service notification shown during background sync (no-op on iOS).

## 0.0.15

* Bumped native iOS SDK dependency from `~> 0.8.0` to `~> 0.9.0`.
* Bumped native Android SDK dependency from `v0.5.0` to `v0.6.0`.

## 0.0.14

* Bumped native iOS SDK dependency from `~> 0.7.0` to `~> 0.8.0`.

## 0.0.13

* Added `syncDaysBack` parameter to `startBackgroundSync()` — control how many days of history to sync.
* Added `setLogLevel()` API with `OWLogLevel` enum (`none`, `always`, `debug`).
* SDK logs are now auto-printed to the Dart console based on the log level (debug by default).
* Bumped native iOS SDK dependency from `~> 0.6.0` to `~> 0.7.0`.
* Bumped native Android SDK dependency from `v0.4.0` to `v0.5.0`.

## 0.0.12

* Bumped native Android SDK dependency from `v0.3.0` to `v0.4.0`.

## 0.0.11

* Fixed LLDB "overlapping Mach-O section" warnings (`__TPRO_CONST` / `__DATA_CONST`) on iOS <17 devices when built with Xcode 15+.
* Added `-ld_classic` linker flag in Podfile to force legacy Mach-O section layout.
* Bumped native iOS SDK dependency from `~> 0.5.0` to `~> 0.6.0`.
* Aligned iOS deployment target to 15.0 across all podspecs.

## 0.0.10

* **Android support** — the plugin now works on both iOS and Android.
* Android implementation uses the [Open Wearables Android SDK](https://github.com/the-momentum/open_wearables_android_sdk) via JitPack — the Flutter plugin is a thin wrapper, same as on iOS.
* Dual health provider support on Android: **Samsung Health** and **Health Connect** with runtime selection (`setProvider`, `getAvailableProviders`).
* Background sync powered by WorkManager with resumable sessions and incremental updates.
* Token auth with automatic 401 refresh + API key alternative.
* Updated example app with provider picker, invitation code flow, and live sync logs.

## 0.0.9

* Bumped native iOS SDK dependency from `~> 0.3.0` to `~> 0.4.0`.

## 0.0.8

* Bumped native iOS SDK dependency from `~> 0.2.0` to `~> 0.3.0`.

## 0.0.7

* **Breaking:** Replaced the embedded native iOS implementation with the [OpenWearablesHealthSDK](https://cocoapods.org/pods/OpenWearablesHealthSDK) CocoaPod (`~> 0.2.0`). The Flutter plugin is now a thin wrapper around the native iOS SDK.
* All HealthKit logic (authorization, background sync, anchored queries, data serialization, keychain storage) is now handled by the native SDK.
* Health data type authorization now uses the native `HealthDataType` enum instead of raw strings.
* No changes to the public Dart API — existing Flutter integrations continue to work without modification.

## 0.0.6

* Replaced `baseUrl` with required `host` parameter in SDK configuration
* Added refresh token handling with automatic token renewal on 401 errors
* Added invitation code flow support
* Improved sync resilience and error handling
* Removed `customSyncUrl` support

## 0.0.5

* Fixed example app default sync URL to use correct `/api/v1/` base path

## 0.0.4

* Fixed iOS sync endpoint URL - added missing `/api/v1/` prefix

## 0.0.3

* Changed sync endpoint URL from `/sdk/users/{user_id}/sync/apple/healthion` to `/sdk/users/{user_id}/sync/apple`

## 0.0.2

* Added repository and issue tracker URLs for pub.dev

## 0.0.1

* Initial release of Open Wearables Health SDK
* Background health data synchronization from Apple HealthKit (iOS)
* Secure credential storage using iOS Keychain
* Token-based authentication with automatic refresh support
* Incremental sync using anchored queries
* Resumable sync sessions for interrupted uploads
* Support for 40+ health data types including:
  - Activity: steps, distance, flights climbed, walking metrics
  - Heart: heart rate, resting heart rate, HRV, VO2 max
  - Body: weight, height, BMI, body fat percentage
  - Sleep: sleep analysis, mindful sessions
  - Workouts: all workout types with detailed statistics
  - And more...
