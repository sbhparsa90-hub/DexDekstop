# Production-Readiness Static Audit

**Build not executed — Android SDK/toolchain unavailable** in the environment this project was authored in (no `gradle`/`sdkmanager` binary, no network access to `dl.google.com`/Maven Central). Everything below is a static inspection: version-compatibility cross-checks, manifest review, and a full sweep of all 42 Kotlin files for brace/paren balance, package-declaration correctness, and grep-verified API usage. Fixed everything that could be fixed without guessing; flagged everything that can only be confirmed by an actual build.

| # | Area | Finding | Action taken |
|---|---|---|---|
| 1 | Gradle configuration | `settings.gradle.kts`/root `build.gradle.kts`/`app/build.gradle.kts` all present and consistent | No change needed |
| 2 | Gradle wrapper | `gradlew`, `gradlew.bat`, `gradle-wrapper.properties` present; `gradle-wrapper.jar` (binary) is not — Android Studio generates it on first sync using your machine's internet | Documented in README; can't generate a binary jar without network access |
| 3 | AGP compatibility | AGP 8.5.2 requires Gradle 8.7+ | Wrapper already pinned to 8.7 — compatible |
| 4 | Kotlin version | Kotlin 1.9.24 | Matches Compose compiler 1.5.14 per the official Compose-Kotlin compatibility map — compatible |
| 5 | compileSdk/targetSdk/minSdk | 34 / 34 / 26 | Consistent; minSdk 26 justified by `Presentation`/adaptive-icon/notification-channel needs |
| 6 | Compose dependencies | BOM 2024.06.00 + versionless `ui`/`ui-graphics`/`ui-tooling-preview`/`material3`/`material-icons-extended` | Consistent, BOM-managed |
| 7 | AndroidX dependencies | `ViewTreeViewModelStoreOwner` and `setViewTreeSavedStateRegistryOwner` are imported directly in `DesktopPresentation.kt` but were only reachable transitively | **Fixed**: added explicit `androidx.lifecycle:lifecycle-viewmodel-ktx:2.8.4` and `androidx.savedstate:savedstate-ktx:1.2.1` |
| 8 | Manifest permissions | `BLUETOOTH_CONNECT` was declared but no code calls any Bluetooth API that needs it | **Fixed**: removed the unused permission |
| 9 | Services/exported components | `MainActivity` exported (correct, launcher), `TouchpadActivity`/`ScreenRecordService` not exported (correct), `DexNotificationListenerService` exported + `BIND_NOTIFICATION_LISTENER_SERVICE` (correct, required by the system to bind it) | No change needed |
| 10 | MediaProjection requirements | Foreground service type `mediaProjection` declared; `FOREGROUND_SERVICE`/`FOREGROUND_SERVICE_MEDIA_PROJECTION` present | `startService()` calls switched to **`ContextCompat.startForegroundService()`** (correct pattern for a service that calls `startForeground()` immediately) |
| 11 | Notification permissions | `POST_NOTIFICATIONS` declared in manifest but never requested at runtime (required on API 33+ for the recording notification to show) | **Fixed**: added a real `registerForActivityResult(RequestPermission())` launcher, requested at startup |
| 12 | Storage/SAF permissions | Uses `ACTION_OPEN_DOCUMENT_TREE`/`ACTION_OPEN_DOCUMENT` + persistable URI permissions exclusively — no `READ/WRITE_EXTERNAL_STORAGE` | Correct for scoped storage on minSdk 26+; no change needed |
| 13 | USB permissions | No manifest permission declared for `UsbManager.getDeviceList()` (correct — reading the list needs none; opening a device triggers a runtime system dialog) | No change needed |
| 14 | External Display APIs | `Presentation`/`DisplayManager` usage is standard public API, available well below minSdk 26 | No change needed |
| 15 | Samsung/Android compatibility | `DexDetector`'s only Samsung-specific probe is a reflection call wrapped in try/catch defaulting to `UNKNOWN` | No change needed — already defensive |
| 16 | Deprecated APIs | `Display.getRealMetrics()` already `@Suppress`-ed; `display.width`/`display.height` in `DesktopPresentation.kt` were **not** suppressed | **Fixed**: added `@Suppress("DEPRECATION")` (still functional on all supported API levels — deprecation, not removal) |
| 17 | Missing imports | Full-project grep sweep for unresolved symbols in touchpad gesture code, Compose Modifier extensions, MediaProjection/foreground-service classes | None found this pass |
| 18 | Missing resources | `strings.xml`, `themes.xml`, adaptive icon (`mipmap-anydpi-v26` + 2 drawables) all present; the one system-resource reference (`android.R.drawable.presence_video_online`) is always available on-device | No change needed |
| 19 | Missing classes/functions | Cross-checked every call site against its target's actual signature (constructors, composable params, companion members) across all 42 files | None found this pass |
| 20 | Build configuration | Only a `release` build type declared; the `debug` build type is AGP's implicit default (debuggable, auto-signed) | Sufficient for `assembleDebug` — no change needed |
| 21 | Universal APK configuration | `splits { abi/density { isEnable = false } }` | Already correct |
| 22 | Application ID | Single `applicationId "com.dexshell.app"`, single module | Already correct |
| 23 | Debug signing | No explicit `signingConfig` — AGP auto-generates/uses `~/.android/debug.keystore` for the `debug` build type | Correct as-is; nothing to configure for `assembleDebug` |
| 24 | Dependency conflicts | Cross-checked every declared version against the others (AGP/Kotlin/Compose compiler/BOM table above); no duplicate/conflicting transitive majors identified statically | Can only be fully confirmed by an actual Gradle dependency resolution run |

## What remains genuinely unverifiable without a real build
- Actual Gradle dependency resolution (network-dependent, can surface conflicts a static review can't predict)
- Real device/OEM behavior of `ActivityOptions.setLaunchDisplayId`, `MediaProjection` on the external display specifically, and the Samsung DeX-detection reflection call — all already documented as PARTIAL/best-effort in FEASIBILITY.md, unchanged by this pass
- Whether Android Studio's bundled JDK version on your machine satisfies AGP 8.5.2's JDK 17 requirement (virtually all current Android Studio releases bundle a compatible JDK by default)
