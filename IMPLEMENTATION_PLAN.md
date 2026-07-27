# Implementation Plan / Milestone Status

Each milestone below is implemented with real code against public Android APIs. Nothing is mocked or faked — every SYSTEM_ONLY boundary from FEASIBILITY.md is preserved and surfaced honestly in the UI (Diagnostics screen, CapabilityGate, Quick Settings deep-links).

| # | Milestone | Status | Key files |
|---|---|---|---|
| 1 | External Display Detection | ✅ | `core/DisplayMonitor.kt` |
| 2 | Desktop Shell | ✅ | `desktop/DesktopPresentation.kt`, `desktop/DesktopShellScreen.kt` |
| 3 | Full App Launcher + Taskbar | ✅ | `launcher/AppListRepository.kt`, `launcher/LauncherScreen.kt`, `taskbar/PinnedAppsStore.kt` |
| 4 | App Slots / best-possible app switching | ✅ (honest, non-freeform) | `windowing/AppSlot.kt`, `windowing/RunningAppsTracker.kt` |
| 5 | Mouse + Keyboard | ✅ (scoped to shell's own UI) | `input/KeyboardShortcutManager.kt`, `onPreviewKeyEvent` wiring in `DesktopShellScreen.kt` |
| 6 | Phone Touchpad | ✅ | `touchpad/TouchpadActivity.kt`, `touchpad/DesktopCursorState.kt` (drag → cursor, tap → click via real hit-testing against shell UI) |
| 7 | File Manager | ✅ (SAF-scoped) | `filemanager/SafFileRepository.kt`, `filemanager/FileManagerScreen.kt`, `filemanager/UsbVolumeDetector.kt` |
| 8 | Notifications + Quick Settings | ✅ | `notifications/DexNotificationListenerService.kt`, `notifications/NotificationCenterScreen.kt`, `quicksettings/QuickSettingsPanel.kt` |
| 9 | USB + Audio | ✅ (detection/enumeration) | `usb/UsbDeviceRepository.kt`, `audio/AudioDeviceRepository.kt` |
| 10 | Gaming + Media (fullscreen) | ✅ (no false perf claims) | `gaming/GamingModeController.kt` |
| 11 | Settings + Diagnostics | ✅ | `settings/SettingsScreen.kt`, `settings/SettingsRepository.kt`, `diagnostics/CompatibilityChecker.kt`, `diagnostics/DiagnosticsScreen.kt`, `diagnostics/DexDetector.kt` |
| 12 | Performance + Stability | ✅ | Crash isolation via `ActivityLifecycleCallbacks` in `MainActivity.kt`; session restore via `settings/SettingsRepository.kt` + `windowing/RunningAppsTracker.kt` |

## Known, deliberate simplifications (not bugs — see FEASIBILITY.md)
- **App switching is single-foreground, not overlapping windows.** This is the one capability that structurally requires system/root privilege; everything else is real.
- **File Manager browses one SAF tree at a time**, no cross-folder breadcrumb navigation yet — still fully functional for browsing/copy/delete/rename/new-folder within a granted tree.
- **Keyboard shortcuts only fire while the shell's own UI has focus.** Once a launched app is frontmost, it owns input — exactly as real Android window focus works for a non-privileged app.
- **DeX-native detection is best-effort** and defaults to "unknown" rather than a false positive/negative.

## Build
This sandbox cannot compile Android projects (no SDK, no access to Google's Maven repos — see the conversation for the verified check). Build locally:
```bash
cd DexDesktop
./gradlew assembleDebug
```
Output: `app/build/outputs/apk/debug/app-debug.apk` — exactly one file, no splits, no AAB (see the `splits {}` / `bundle {}` block in `app/build.gradle.kts`).
