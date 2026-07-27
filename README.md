# DeX Shell — non-root DeX-like Desktop for Samsung phones

Read first: **FEASIBILITY.md** (what's really possible), **ARCHITECTURE.md** (how it's structured), **IMPLEMENTATION_PLAN.md** (milestone/phase status), **PRODUCTION_READINESS_AUDIT.md** (this pass's static build audit).

## Build not executed — Android SDK/toolchain unavailable in the authoring environment
Everything below was verified **statically** (dependency/version compatibility, manifest correctness, brace/paren balance and package-declaration matching across all 42 Kotlin files, grep-verified API usage). No `gradle`/Android SDK is available in that environment to actually run `./gradlew assembleDebug`. Treat this as a thorough static review, not a confirmed green build — the very first real build on your machine is the actual proof.

## Step-by-step: build the APK in Android Studio

1. **Unzip** this project anywhere on your machine.
2. **Open Android Studio** (Koala 2024.1+ or newer recommended) → **File → Open** → select the unzipped `DexDesktop` folder (the one containing `settings.gradle.kts`).
3. Android Studio will detect the Gradle project and start syncing. On first sync it will:
   - Download Gradle 8.7 (already pinned in `gradle/wrapper/gradle-wrapper.properties`) and generate the missing `gradle-wrapper.jar` automatically.
   - Download Android Gradle Plugin 8.5.2 and Kotlin 1.9.24 from Google's/Maven's repositories.
   - Resolve all AndroidX/Compose dependencies listed in `app/build.gradle.kts`.
   - **This requires internet access** (to `dl.google.com`, `repo.maven.apache.org`, `services.gradle.org`) and a local install of **JDK 17+** (Android Studio bundles its own, so this is normally automatic).
4. If prompted, let Android Studio install any missing SDK Platform (**Android 14 / API 34**) and Build-Tools via the SDK Manager dialog it shows automatically.
5. Once sync finishes with no red errors in the "Build" tab, build the APK:
   - **Build → Build Bundle(s) / APK(s) → Build APK(s)**, or
   - Run `./gradlew assembleDebug` in the Terminal tab inside Android Studio (or any terminal, once `JAVA_HOME` points at a JDK 17+).
6. When the build finishes, Android Studio shows a notification with a **"locate"** link. The file is at:
   ```
   app/build/outputs/apk/debug/app-debug.apk
   ```
   This is signed automatically with Android Studio's auto-generated debug keystore (`~/.android/debug.keystore`) — no signing configuration needed for a debug build.
7. **Install directly on your Samsung phone:**
   - With the phone connected over USB and USB debugging enabled, click the green **Run ▶** button in Android Studio (installs + launches in one step), **or**
   - `adb install app/build/outputs/apk/debug/app-debug.apk`

## What you'll get — confirmed one APK
- One Gradle module (`:app`), one `applicationId` (`com.dexshell.app`), no dynamic-feature modules.
- `splits { abi/density { isEnable = false } }` and `bundle { abi/density/language { enableSplit = false } }` in `app/build.gradle.kts` — both explicitly disabled so neither `assembleDebug`/`assembleRelease` nor an accidental `bundleRelease` can emit more than one file.
- No AAB is produced unless you deliberately run `./gradlew bundleRelease` (not needed, not documented further here since you asked for APK only).

## First-run checklist on the phone
1. Launch the app — phone shows "Waiting for an external monitor…"
2. Connect via USB-C → HDMI/DisplayPort adapter or a dock.
3. The desktop shell should appear on the external display within ~1 second, confirming `Presentation` is rendering independently (not mirroring).
4. Open Settings → grant Notification access, Do Not Disturb access, and "Modify system settings" (brightness) as needed — each is a one-time OS-level grant, not something the app can pre-authorize itself.

## Troubleshooting a real build
| Symptom | Likely cause |
|---|---|
| Gradle sync fails resolving `com.android.application` or `compose-bom` | No internet access to Google's/Maven Central's repositories, or a corporate proxy blocking them |
| "Failed to find target with hash string 'android-34'" | SDK Platform 34 not installed — accept Android Studio's prompt to install it, or add it via SDK Manager manually |
| `gradle-wrapper.jar` missing / `./gradlew` fails standalone | Open the project in Android Studio first (it generates the jar), or run `gradle wrapper --gradle-version 8.7` once if you have a system Gradle install |
| Recording notification never appears on Android 13+ | The app now requests `POST_NOTIFICATIONS` at startup — if you denied it, recording still works, just silently in the background |
