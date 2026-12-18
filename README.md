<h1 align="center">app_availability_guard</h1>

<p align="center">
  Force updates, optional update prompts, and maintenance mode for Flutter,
  driven by Firebase Remote Config.
</p>

<p align="center">
  <a href="https://pub.dev/packages/app_availability_guard"><img alt="pub package" src="https://img.shields.io/pub/v/app_availability_guard.svg"></a>
  <a href="https://github.com/YOUR_USERNAME/app_availability_guard/actions"><img alt="build" src="https://github.com/YOUR_USERNAME/app_availability_guard/actions/workflows/ci.yml/badge.svg"></a>
  <a href="LICENSE"><img alt="license" src="https://img.shields.io/badge/license-MIT-blue.svg"></a>
</p>

---

## Why this package?

Shipping a broken build or running a backend migration shouldn't mean hoping users update. `app_availability_guard` gives you one controller and one widget that decide, at any moment, whether your app should be:

| State | What the user sees |
| --- | --- |
| 🛠 **Maintenance** | A blocking maintenance screen (from Remote Config *or* an API outage) |
| ⛔ **Mandatory update** | A blocking "update required" screen |
| 💡 **Optional update** | A dismissible "update available" prompt |
| ✅ **Available** | Your app, untouched |

## Features

- Separate Remote Config keys per platform (iOS / Android)
- Dotted numeric version comparison (`1.10 > 1.9`, `1.0 == 1.0.0`)
- Real-time Remote Config updates, with refresh on startup and on resume
- Optional API health check callback
- Defers update prompts during critical work (uploads, payments) and never cancels them
- Custom UI through builders, or localized default screens via `GuardStrings`
- Protects the back gesture and predictive back on guarded routes
- No dependency on GoRouter, GetIt, or your app's API client or translations

## Installation

```yaml
dependencies:
  app_availability_guard: ^0.1.0
```

Or straight from GitHub:

```yaml
dependencies:
  app_availability_guard:
    git:
      url: https://github.com/YOUR_USERNAME/app_availability_guard.git
      ref: v0.1.0
```

Firebase must already be initialized in your app (`Firebase.initializeApp()`).

## Quick start

### 1. Define your Remote Config key names

The package ships **no default key names**. Your app owns the mapping, so you can use different keys per project or environment.

```dart
const appGuardKeys = GuardConfigKeys(
  iosLatest: 'my_app_ios_latest_version',
  iosMinimum: 'my_app_ios_minimum_version',
  iosStore: 'my_app_ios_store_url',
  iosNotes: 'my_app_ios_release_notes',
  androidLatest: 'my_app_android_latest_version',
  androidMinimum: 'my_app_android_minimum_version',
  androidStore: 'my_app_android_store_url',
  androidNotes: 'my_app_android_release_notes',
  maintenanceEnabled: 'my_app_maintenance_enabled',
  maintenanceTitle: 'my_app_maintenance_title',
  maintenanceMessage: 'my_app_maintenance_message',
  maintenanceEndTime: 'my_app_maintenance_end_time',
);
```

### 2. Create one controller for the app's lifetime

```dart
final controller = AppGuardController(
  repository: FirebaseGuardRepository(
    FirebaseRemoteConfig.instance,
    configuration: FirebaseGuardConfiguration(
      platform: currentGuardPlatform(),
      keys: appGuardKeys,
      additionalDefaults: {'unrelated_feature_enabled': false},
    ),
  ),
  apiUnavailable: apiUnavailableNotifier,         // optional ValueListenable<bool>
  criticalOperationActive: criticalWorkNotifier,  // optional ValueListenable<bool>
  checkApiAvailable: checkApiAvailability,        // optional Future<bool> Function()
);
final guardObserver = GuardNavigatorObserver(controller);
```

### 3. Wrap your app

**MaterialApp**

```dart
MaterialApp(
  navigatorObservers: [guardObserver],
  builder: (context, child) => AppGuardGate(
    controller: controller,
    child: child!,
  ),
  home: const HomeScreen(),
);
```

**GoRouter**

```dart
final router = GoRouter(observers: [guardObserver], routes: [...]);

MaterialApp.router(
  routerConfig: router,
  builder: (context, child) => AppGuardGate(
    controller: controller,
    child: child!,
  ),
);
```

With additional nested navigators, attach an observer to the **same controller** on each navigator whose routes must be protected.

### 4. Shut down cleanly

```dart
await controller.close(); // or controller.dispose() from a widget's dispose()
```

The controller owns its repository, so don't share one repository between controllers. Notifiers you pass in are yours to dispose.

## Remote Config parameters

You create these in the Firebase Console under the names you chose in `GuardConfigKeys`. Passing names in code only sets **local defaults**. It does not create or publish Console parameters.

| Field | Type | Local fallback | Purpose |
| --- | --- | --- | --- |
| `iosLatest`, `androidLatest` | String | `0.0.0` | Newest released version |
| `iosMinimum`, `androidMinimum` | String | `0.0.0` | Oldest allowed version (below this means mandatory update) |
| `iosStore`, `androidStore` | String | empty | Store listing URL |
| `iosNotes`, `androidNotes` | String | empty | Release notes shown in the prompt |
| `maintenanceEnabled` | Boolean | `false` | Turns maintenance on or off |
| `maintenanceTitle`, `maintenanceMessage` | String | empty | Maintenance copy (blank uses UI defaults) |
| `maintenanceEndTime` | String | empty | Raw string, e.g. `2026-11-20T23:59:59Z` (no surrounding quotes) |

Notes:
- All twelve keys are required. Use distinct, non-blank names.
- The end time stays a raw string. Parse and format it in your `maintenanceBuilder`. The package never shows a countdown and never expires maintenance on its own. **Publish `false` for `maintenanceEnabled` to end it.**

## How decisions are made

Evaluated top to bottom, first match wins:

1. **Maintenance**: Remote Config flag *or* API unavailable, shown immediately.
2. **Mandatory update**: unless critical work is active.
3. **Optional update**: when eligible and not suppressed.
4. **Accessible**: your app.

Maintenance never cancels in-flight work. The gate keeps your app's subtree mounted underneath. Critical-operation signals defer *update* UI only, not maintenance. When maintenance ends, any applicable update prompt is revealed next.

### Version rules
- Dotted numeric only, compared component by component, with missing parts treated as zero.
- No prerelease or build suffixes.
- Uses `PackageInfo.version`, so build-number-only releases can't be distinguished.
- An invalid version or a reversed range reports an error and **keeps the last valid decision**. On first launch with no valid decision, a bad update policy alone does not block the app. Maintenance is evaluated independently.

## Refreshing

| Method | Fetches from Firebase? | Calls API checker? | Use when |
| --- | --- | --- | --- |
| `refresh()` | ✅ | ✅ | Startup, resume, or a "Try again" button (concurrent calls coalesce) |
| `reevaluate()` | ❌ | ❌ | Re-read already-available policy and metadata |
| `allowOptionalPromptAgain()` | ❌ | ❌ | Clear optional-prompt suppression |

The gate refreshes on startup and on resume by default, and each can be toggled independently. Real-time Remote Config publications activate and re-evaluate both policies.

> ⚠️ **A refresh is not a freshness guarantee.** There is no app-level cooldown, but the defaults are a 10-second fetch timeout and a 1-hour minimum fetch interval. A cached mandatory policy can stay active offline, or after a server-side rollback, until newer values arrive. `PolicyOrigin.refreshed` means the fetch/activate call succeeded, not that the data came fresh from the network. Use `lastSuccessfulFetch` for SDK timing.

Refresh progress is independent of policy. Blocking UI stays visible until refresh work finishes, and failed refreshes keep the previous restrictions. Errors surface through `lastError` / `onError`. Firebase fallback diagnostics go through `FirebaseGuardConfiguration.onError`.

## Store handling

- The default validator accepts App Store and Google Play listing URL forms. For other channels, pass `isStoreUriAllowed`.
- You are responsible for publishing the right URL and making sure the required release is available to targeted users. Version enforcement does not check store rollout status.
- `openStore()` coalesces repeated taps and returns a `StoreOpenResult`. On failure, recovery controls stay visible.
- A successful launch dismisses **optional** UI only. It does not prove installation and never releases a mandatory block.

## Custom UI and localization

Use `GuardStrings` for localized default copy, or supply your own builders:

```dart
AppGuardGate(
  controller: controller,
  maintenanceBuilder: (context, controller) => MyMaintenanceScreen(controller),
  mandatoryBuilder:   (context, controller) => MyForceUpdateScreen(controller),
  optionalBuilder:    (context, controller) => MyUpdateSheet(controller),
  child: child!,
);
```

Inside builders, call `controller.refresh`, `controller.openStore`, and `controller.dismissOptional`. **Don't pop the host Navigator manually.** Builders run inside the package's own Navigator. Default screens follow the ambient `ThemeData` and scroll on small viewports. Remote strings are displayed as-is, so language targeting belongs in your Firebase configuration.

## Using your own Remote Config setup

By default the adapter owns all SDK defaults and fetch settings. Add your other defaults through `additionalDefaults` (guard keys win on conflicts). If your app already has a central Remote Config owner, pass `configureSdk: false` and use `appGuardKeys.defaults` as the safe fallback map. Don't run two initialization services against the same SDK instance.

## Architecture

```
lib/
├── domain/        Policy entities, repository contracts, version comparison & evaluation
├── data/          Firebase adapter/config, platform metadata & store adapters
├── application/   Controller, policy/progress state, concurrency, eligibility
└── presentation/  Gate, Navigator observer, default UI, copy customization
```

## Example

The offline example simulates optional, mandatory, maintenance, API-outage, and critical-work scenarios. It doesn't contact Firebase or install anything.

```sh
cd example
flutter create --platforms=android,ios,web .
flutter run
```

## Development

```sh
flutter pub get
flutter analyze
flutter test
```

## Contributing

Issues and pull requests are welcome. Please run `flutter analyze` and `flutter test` before opening a PR.

## License

MIT, see [LICENSE](LICENSE).
