# Calculator (KitKat) — Standalone Gradle Build

Standalone Gradle build for AOSP KitKat **Calculator** (`com.android.calculator2.kitkat`), buildable from the command line without Android Studio.

## Prerequisites

- **JDK 17** (`java` / `javac` in `PATH` or `JAVA_HOME` set)
- **Android SDK** with `platforms;android-25` and `build-tools;35.0.0`
- **Internet access** on the first build for Gradle dependencies (`support-v4`, `guava`)

## SDK Configuration

Set your SDK path in `local.properties` (gitignored):
```properties
sdk.dir=/media/pc/data/android-sdk
```
Or export `ANDROID_HOME=/media/pc/data/android-sdk`.

## Building

```bash
./gradlew assembleDebug
```
Output APK: `build/outputs/apk/debug/Calculator-debug.apk`

For a release build:
```bash
./gradlew assembleRelease
```

## Installing & Testing via ADB

```bash
adb -s emulator-5554 install -r build/outputs/apk/debug/Calculator-debug.apk
adb -s emulator-5554 shell am start -n com.android.calculator2.kitkat/com.android.calculator2.Calculator
```

## Notes

- Uses `applicationId 'com.android.calculator2.kitkat'` so it installs side-by-side with the system Calculator app.
- Bundles the existing `arity-2.1.2.jar` directly from the repository root.

## Screenshots

<p>
  <img src="screenshots/calculator.png" alt="Calculator" width="260" />
</p>
