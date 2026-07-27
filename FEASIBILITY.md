# Feasibility Audit — DeX-like Desktop Shell (Non-root APK)

Legend: 🟢 FULL (real public API, works reliably) · 🟡 PARTIAL (limited, device/version dependent, or "best-effort" substitute) · 🔴 SYSTEM ONLY (needs root, device-owner, or a signature|system permission — not achievable in a normal APK)

## 1. External Display / Multi-Display
| Capability | Status | Notes |
|---|---|---|
| Detect external display connect/disconnect | 🟢 | `DisplayManager.DisplayListener`, `UiModeManager` |
| Read resolution, density, rotation | 🟢 | `Display.getRealMetrics()`, `Display.getMode()` |
| Read refresh rate / supported modes | 🟢 | `Display.getSupportedModes()` (API 23+) |
| Render distinct (non-mirrored) content on external display | 🟢 | `android.app.Presentation` — this is the real, official "second screen" API |
| Force landscape desktop UI on external display | 🟢 | Set orientation inside the Presentation's window |
| HDR capability info | 🟡 | `Display.getHdrCapabilities()` exists but many Samsung DP/HDMI dongles don't report it correctly |
| Changing resolution/refresh rate from the app | 🔴 | Not exposed to apps; only the user via system Display settings can do this |

## 2. Desktop Shell / Launcher (your own app)
| Capability | Status | Notes |
|---|---|---|
| Wallpaper, icon grid, folders inside your Presentation | 🟢 | Fully custom UI, your own canvas |
| List installed launchable apps (icons/labels) | 🟢 | `PackageManager.queryIntentActivities(ACTION_MAIN/CATEGORY_LAUNCHER)` |
| Launch another app from your desktop | 🟢 | Standard `Intent` / `startActivity()` |
| **Launch another app *inside your desktop's window frame* (embedded)** | 🔴 | No public API lets one app embed another app's Activity UI. This is the single biggest constraint of the whole project. |
| **Move / resize / snap another app's window that your shell manages** | 🔴 | Requires `INTERNAL_SYSTEM_WINDOW`, being device owner, or signature-level `ActivityTaskManager` access — exactly what Samsung DeX itself has as a system component |
| Send a launched app to freeform/multi-window automatically | 🟡 | You can add `resizeableActivity="true"` hints and use `ActivityOptions` with `WINDOWING_MODE_FREEFORM`, but on non-rooted stock Samsung firmware this silently falls back to fullscreen for apps you don't own; behavior is inconsistent across One UI versions |
| Your OWN app's activities in split/multi-window | 🟢 | Standard Android multi-window API works for your own Activities |
| Become the default Home app (real launcher) | 🟢 | Standard `CATEGORY_HOME` intent-filter — but a Home app runs on the *default* display, not automatically tied to desktop mode |

**Conclusion:** a true "multiple 3rd-party apps as movable/resizable windows on one desktop, managed by your shell" is not possible without root/system privilege. What IS achievable and still very DeX-like: a full desktop shell (wallpaper, icons, taskbar, launcher, notifications, quick settings, file manager, clipboard) that **launches other apps full-screen on the external display**, tracks which one is "active," and lets the user Alt-Tab/swap between them — i.e., single-foreground-app-at-a-time multitasking rather than true overlapping windows.

## 3. Taskbar / App Switching
| Capability | Status | Notes |
|---|---|---|
| Persistent taskbar overlay in your own desktop UI | 🟢 | It's just a UI region of your Presentation |
| Pinned apps, search, clock, quick settings icons | 🟢 | Your own UI/state |
| "Running apps" list (apps launched by your shell) | 🟢 | You track this yourself since you did the launching |
| "Running apps" list (system-wide, e.g. apps the user opened outside your shell) | 🔴 | `ActivityManager.getRunningAppProcesses()` returns almost nothing for other apps since Android 5+ (privacy restriction) |
| True Alt-Tab across arbitrary overlapping windows | 🔴 | Same limitation as above |
| Alt-Tab across apps *your shell launched* | 🟢 | You can maintain a task stack and switch which Activity is on top |

## 4. Mouse / Keyboard / Touchpad
| Capability | Status | Notes |
|---|---|---|
| USB/Bluetooth mouse: click, scroll, hover, drag | 🟢 | `View.OnHoverListener`, `MotionEvent.ACTION_SCROLL`, `PointerIcon` — standard since Android 3.0+ |
| USB/Bluetooth keyboard + shortcuts (Ctrl+C/V/X/A/Z, Alt-Tab, arrows, F-keys) | 🟢 | `KeyEvent` API, fully public |
| Custom global shortcut manager inside your shell | 🟢 | Works for your own UI; cannot intercept shortcuts inside other apps' foreground windows |
| Phone screen as touchpad controlling **your own desktop's cursor** | 🟢 | You render a virtual cursor in your Presentation and move it from touch deltas sent from the phone activity |
| Phone screen as touchpad controlling **a 3rd-party app's cursor** | 🔴 | Same embedding limitation — you don't own that app's window |

## 5. Notifications & Quick Settings
| Capability | Status | Notes |
|---|---|---|
| Read notifications (title, app, time, grouping) | 🟢 | `NotificationListenerService` — public API, requires one-time user grant in Settings (not a system/root permission, just a "special access" toggle) |
| Clear / open notification from your desktop | 🟢 | Via the listener's `PendingIntent` and `cancelNotification()` |
| Wi-Fi / Bluetooth **toggle directly** | 🔴 | Removed for 3rd-party apps since Android 10 (Wi-Fi) / restricted since Android 13 (Bluetooth) |
| Wi-Fi / Bluetooth **open system panel** | 🟢 | `Settings.Panel.ACTION_INTERNET_CONNECTIVITY`, `ACTION_BLUETOOTH` — official replacement |
| Brightness read/set | 🟡 | Reading is 🟢; setting requires `WRITE_SETTINGS` app-op the user must approve manually in Settings |
| Do Not Disturb toggle | 🟡 | Requires Notification Policy Access grant (user-approved, not root) then `NotificationManager.setInterruptionFilter()` works |
| Airplane mode toggle | 🔴 | No 3rd-party API since Android 4.2+ |
| Volume control | 🟢 | `AudioManager` |
| Hotspot toggle | 🔴 | No public toggle API; can only deep-link to Settings |

## 6. File Manager
| Capability | Status | Notes |
|---|---|---|
| Browse/copy/move/delete/rename via Storage Access Framework | 🟢 | `ACTION_OPEN_DOCUMENT_TREE`, `DocumentsContract` |
| Browse full filesystem paths directly (legacy-style) | 🟡 | Needs `MANAGE_EXTERNAL_STORAGE` (sideload-only realistically; Play Store restricts this permission to actual file-manager category apps) |
| Access USB flash drive contents | 🟡 | Works if the device auto-mounts the volume (most Samsung phones do) and you go through SAF/`StorageManager` on it; raw block-level access to unmounted filesystems is not available |

## 7. Clipboard
| Capability | Status | Notes |
|---|---|---|
| Shared text clipboard between apps | 🟢 | `ClipboardManager` — standard OS-level clipboard, already shared |
| Image/file clipboard | 🟡 | Supported via `ClipData` with URIs if the receiving app also supports it; not universal |
| Background clipboard read (Android 10+) | 🟡 | OS blocks silent background reads unless your app is the current input-method/foreground app — a documented privacy restriction |

## 8. USB Devices
| Capability | Status | Notes |
|---|---|---|
| Detect connected USB mouse/keyboard/gamepad | 🟢 | Handled automatically by the input framework |
| Detect USB mass storage / hub | 🟢 (detection) / 🟡 (access) | `UsbManager` for detection; file access depends on OS auto-mount |
| USB audio interface | 🟢 | Handled automatically by `AudioManager`/OS |
| List raw USB device descriptors (Diagnostics page) | 🟢 | `UsbManager.getDeviceList()` |

## 9. Audio
| Capability | Status | Notes |
|---|---|---|
| Enumerate output devices (speaker, HDMI, BT, USB) | 🟢 | `AudioManager.getDevices()` |
| Volume control per stream | 🟢 | `AudioManager` |
| Force-route system-wide audio output | 🔴 | 3rd-party apps cannot force system audio routing, only their own stream via `setPreferredDevice()` (API 28+, and only reliably for apps using `AudioTrack` directly, not general system sound) |

## 10. Screenshot / Screen Recording
| Capability | Status | Notes |
|---|---|---|
| Record/capture the *default* display | 🟢 | `MediaProjection` API |
| Record/capture the *external* display specifically | 🟡 | Not officially guaranteed by the public API; in practice `MediaProjection` mirrors the default display content, so capturing exactly what's on the external screen is inconsistent across OEM builds |

## 11. Gaming / Performance
| Capability | Status | Notes |
|---|---|---|
| Fullscreen immersive mode, hide taskbar/notifications | 🟢 | `WindowInsetsController` |
| Your own app's CPU/RAM/battery/thermal stats | 🟢 (partial fields) | `ActivityManager.MemoryInfo`, `BatteryManager`, `Debug.MemoryInfo` |
| Other apps'/system-wide CPU usage | 🔴 | `/proc` access to other processes blocked since Android 8 |
| Claiming a real "performance boost" for games | 🔴 (as a claim) | No public API grants extra CPU/GPU priority to a non-privileged app; the shell must never claim this |

## 12. Samsung DeX / One UI Detection
| Capability | Status | Notes |
|---|---|---|
| Detect if native Samsung DeX is currently active | 🟡 | No fully documented public API; common heuristic is checking `Configuration` display metrics / a `com.samsung.android.intent.action.dex.*` broadcast, which is undocumented and can break across One UI versions — must be implemented defensively with try/catch and treated as "best guess," never as certainty |
| Avoid conflicting with native DeX | 🟢 (by design) | If DeX is detected/active, the shell should simply not attempt to also present on the external display |

---

## Summary of the one real architectural boundary

Every 🔴 item above traces back to **one root cause**: a non-root Android app cannot manage or embed the windows of *other* apps. Samsung DeX can do this because it's a signed system component with `INTERNAL_SYSTEM_WINDOW`/`MANAGE_ACTIVITY_TASKS`-class privilege baked into the firmware.

Given the decision to stay non-root, the shell is built as an **honest "Desktop Launcher + single-foreground-app switcher"**: full desktop chrome (wallpaper, icons, taskbar, launcher, notifications, quick settings, file manager, clipboard, mouse/keyboard/touchpad, audio, USB, gaming/fullscreen mode), where launched apps take over the external display full-screen and the taskbar lets you swap which one is frontmost — instead of true overlapping resizable windows.
