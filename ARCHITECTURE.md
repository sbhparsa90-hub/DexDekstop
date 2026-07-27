# Architecture — DeX-like Desktop Shell

## Stack
- Kotlin, Jetpack Compose (UI), Material 3
- MVVM per module + a small shared Core module
- Single-module Gradle project for now (Milestones 1–4); split into Gradle modules once Milestone 6+ lands, to keep early iteration fast

## Module map (package-level for now, physical Gradle modules later)

```
com.dexshell.app
├── core/            DisplayMonitor, AppState, SessionManager, PermissionGate
├── desktop/          DesktopPresentation (the Presentation shown on the external
│                     display), DesktopShellScreen (Compose root), Wallpaper,
│                     DesktopIconGrid, ContextMenu, VirtualCursor
├── taskbar/          TaskbarBar, RunningAppsTracker, Clock, PinnedAppsStore
├── launcher/         AppListRepository (PackageManager query), AppLauncher,
│                     LauncherScreen, AppInfoSheet
├── input/            MouseInputRouter, KeyboardShortcutManager, HidDeviceMonitor
├── touchpad/          TouchpadActivity (runs ON THE PHONE), TouchpadProtocol
│                     (same-process event bus to DesktopPresentation)
├── notifications/    DexNotificationListenerService, NotificationCenterScreen
├── quicksettings/    QuickSettingsPanel, SettingsPanelLauncher (deep-links for
│                     Wi-Fi/BT/Airplane where direct toggle is not permitted)
├── filemanager/      SafFileRepository, FileManagerScreen, UsbVolumeDetector
├── usb/              UsbDeviceRepository (UsbManager), UsbDiagnosticsScreen
├── audio/            AudioDeviceRepository, AudioOutputPicker, VolumePanel
├── media/            FullscreenMediaMode
├── gaming/           GamingModeController (fullscreen + hide chrome, honest
│                     "no perf boost claimed")
├── settings/         SettingsScreen (per-category, mirrors Phase 25 structure)
├── diagnostics/      CompatibilityChecker, DeviceInfoCollector, DexDetector
└── util/             FeatureFlag (Full/Partial/SystemOnly enum used everywhere
                     so the UI can honestly gray-out/redirect unsupported items)
```

## Key architectural decisions driven by the Feasibility Audit

1. **`FeatureFlag` enum (`FULL`, `PARTIAL`, `SYSTEM_ONLY`) is a first-class type**, not just documentation. Every ViewModel exposes the flag for a capability alongside its state, and the UI layer has a single reusable component (`CapabilityGate`) that either shows the real control, shows a degraded/best-effort control with an explanatory tooltip, or shows a disabled control with a "why" dialog + deep-link to system Settings. This directly implements Phase 27 (honest error handling) as a pattern instead of ad-hoc strings scattered around.

2. **`DesktopPresentation` is the entire "desktop"**: a single `android.app.Presentation` attached to the external `Display`, hosting one Compose UI tree. Wallpaper, icon grid, taskbar, notification center, and quick settings are all Composables inside it — not separate Android windows — because a normal app cannot create multiple independent OS-level windows on a display it doesn't own.

3. **"Windows" are single-foreground-app slots, not overlapping frames.** `RunningAppsTracker` keeps an ordered list of Activities the shell itself launched (via `Intent` + `ActivityOptions`, targeting the external display's ID when the device honors `setLaunchDisplayId`, falling back to same-display fullscreen otherwise). The taskbar's "windows" are really tabs into this list. This is named honestly in-code as `AppSlot`, not `Window`, to avoid ever implying doc/window compositing that doesn't exist.

4. **`TouchpadActivity` runs on the phone's own screen** as a separate Activity and talks to `DesktopPresentation` in-process (they're the same app, same process, just different `Display`s) via a simple event bus (`TouchpadProtocol`) that emits cursor-delta / click / scroll events consumed by `VirtualCursor` inside the Presentation. No IPC/socket needed since it's one process.

5. **`DexDetector` is isolated and defensive.** It wraps any undocumented-signal checks (heuristics for native Samsung DeX) in try/catch with a conservative default of "unknown → don't auto-launch," so a One UI update that changes internals never crashes the app — it just falls back to manual user confirmation ("Are you currently in Samsung DeX mode?").

6. **`SessionManager`** persists window/app-slot layout, pinned apps, and last-used display mode (Desktop+Phone / Touchpad / Screen-off) to `DataStore`, restoring them on reconnect (Phase 6/33 requirement) without needing any process-level system hook.

## Data flow (simplified)

```
USB-C connect ──▶ DisplayMonitor (DisplayManager.DisplayListener)
                     │
                     ▼
              SessionManager decides: native DeX active? ──▶ if yes, no-op
                     │ no
                     ▼
          DesktopPresentation attached to external Display
                     │
        ┌────────────┼─────────────────────┐
        ▼            ▼                     ▼
  DesktopIconGrid  TaskbarBar        NotificationCenter / QuickSettings
        │            │
        ▼            ▼
   AppLauncher   RunningAppsTracker ──▶ launches Activity, targets external
                                        display id when permitted, else
                                        fullscreen on same display
```

## Crash isolation (Phase 33)
Each `AppSlot` launch goes through a `try/catch` + `Activity.onError`/`Application.ActivityLifecycleCallbacks` observer; a crash in a launched app can only kill that Activity's task, never `DesktopPresentation`'s process state, since the shell never runs launched apps' code in-process.
