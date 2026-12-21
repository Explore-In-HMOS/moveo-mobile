# Moveo

Android phone app (Kotlin, Jetpack Compose), the phone half of Moveo. The user signs in with a Huawei ID in a WebView (OAuth authorization code), the app reads one year of steps, calories, distance and the latest heart rate from the Huawei Health Kit cloud REST API and shows them in a grid; "Send Ping" pings the paired watch app and "Send File" sends the four values as a text file through Wear Engine P2P. The watch half is the SportWatch (Lite Wearable) app [sportwatch-moveo](https://github.com/Explore-In-HMOS/sportwatch-moveo). Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Android phone; talks to a SportWatch (Lite Wearable) through the Huawei Health app |
| Language | Kotlin, Jetpack Compose, Navigation Compose (`login`, `authentication`, `main`), ViewModels |
| Build | Gradle 9.3.1 wrapper, AGP 8.12.3, Kotlin 2.0.21, daemon JVM 21 (`gradle/gradle-daemon-jvm.properties`), version catalog in `gradle/libs.versions.toml` |
| Android SDK | `compileSdk` 36.1, `targetSdk` 36, `minSdk` 24, `jvmTarget` 11 |
| Libraries | `com.huawei.hms:wearengine:5.0.3.302` (from `https://developer.huawei.com/repo/`), Retrofit 2.9.0 + Gson, OkHttp logging 4.12.0, DataStore Preferences 1.0.0 |
| Cloud APIs | `https://oauth-login.cloud.huawei.com/oauth2/v3/token`, `https://hihealthbase-dre.things.dbankcloud.cn/healthkit/v2/sampleSet:polymerize` |
| Permissions | None declared in `AndroidManifest.xml` (see Before it runs) |
| Application ID | `com.hmosdemos.moveo` |

## Layout

Sources are under `app/src/main/java/com/hmosdemos/moveo/`.

| Path | Role |
|---|---|
| `MainActivity.kt` | Nav graph `login` → `authentication` → `main`; creates the Wear Engine managers |
| `common/Constants.kt` | `AUTH_URL`, `CLIENT_ID`, `CLIENT_SECRET`, `REDIRECT_URL` |
| `common/TokenManager.kt` | Access/refresh token and expiry in DataStore (`auth_prefs`) |
| `pages/LoginScreen.kt`, `AuthenticationScreen.kt` | Sign-in button; WebView that loads `AUTH_URL` and catches the `code` query parameter |
| `pages/HomeScreen.kt`, `MainScreen.kt` | Health data grid, Send Ping and Send File buttons |
| `viewmodel/AuthenticationViewModel.kt` | Exchanges the code for tokens (`grant_type=authorization_code`) |
| `viewmodel/HomeViewModel.kt` | Health Kit polymerize calls, Wear Engine permission check, ping, file send |
| `service/` | Retrofit `AuthApi`, `HealthApi`, `RetrofitClient` |
| `wearengine/` | `AuthManager` (`DEVICE_MANAGER`), `DeviceManager` (bonded devices), `P2pManager` (ping) |

## Before it runs

| Placeholder | File | Value |
|---|---|---|
| `YOUR_AUTH_URL` | `common/Constants.kt` | Huawei OAuth authorize URL with your client ID, redirect URI and Health Kit scopes |
| `YOUR_CLIENT_ID`, `YOUR_CLIENT_SECRET` | `common/Constants.kt` | Credentials of your Huawei Developer app; keep real values out of git |
| `REDIRECT_URL` | `common/Constants.kt` | Must match the redirect URI registered for the app |
| `YOUR_PACKAGE_NAME`, `YOUR_FINGER_PRINT` | `viewmodel/HomeViewModel.kt` `sendPing()` | Bundle name and signing fingerprint of the watch app (`com.hmosdemos.lite_wearable.moveo` in sportwatch-moveo) |
| peer package and fingerprint | `viewmodel/HomeViewModel.kt` `sendFile()` | Hard-coded to another app (`com.sample.trdtse.payment.lite`); replace with the watch app's values |

- `AndroidManifest.xml` declares no `android.permission.INTERNET`, which the WebView sign-in and Retrofit calls need. Check the merged manifest and add it if no library contributes it.
- Health Kit access and Wear Engine must be approved for the app in the Huawei Developer console.
- The phone needs the Huawei Health app with the watch paired. `sendFile` uses the device found by the last `sendPing`, so ping first.

## Build and run

1. Open the repository root in Android Studio; Gradle uses a JDK 21 toolchain (foojay resolver).
2. `./gradlew assembleDebug`, or Run on a physical phone. The emulator has no Huawei Health app, so Wear Engine calls fail there.

## Conventions

- Keep the placeholders; never commit real client secrets, tokens, fingerprints, keystores or `local.properties`.
- Write "HarmonyOS" (never "HarmonyOS NEXT") and "SportWatch (Lite Wearable)" in docs and UI strings of this repo.
- The first line of `README.md` is the catalog index note; keep it first.
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
