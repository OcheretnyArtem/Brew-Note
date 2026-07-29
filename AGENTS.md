# Brew-Note

Android app (Kotlin, Gradle) for creating/storing/sharing coffee profiles. Multi-module: `:app` (Compose UI, Hilt, MVI), `:data` (Room + Firestore + DataStore), `:domain`. See `README.md` for the tech overview.

## Cursor Cloud specific instructions

Environment already provisioned by the startup update script (JDK 17 + Android SDK). `JAVA_HOME`, `ANDROID_HOME`/`ANDROID_SDK_ROOT`, and the SDK `PATH` are exported from `~/.bashrc`, so interactive shells pick them up automatically.

Non-obvious caveats:

- Use JDK 17. The system default JDK is 21, which is too new for this project's Gradle 7.3.3 / AGP 7.2.1. `~/.bashrc` pins `JAVA_HOME` to JDK 17; non-login shells should export it too.
- `app/google-services.json` is a **dev-only placeholder** (gitignored, recreated by the update script). It lets the `com.google.gms.google-services` plugin and the build succeed, but it is NOT a real Firebase project. Anything that actually talks to Firestore/Firebase Auth at runtime will not connect to a real backend.
- `local.properties` (`sdk.dir`) is gitignored and recreated by the update script.
- The Android app CANNOT be run on an emulator in this VM: there is no `/dev/kvm`, so x86_64 AVDs refuse to boot ("x86_64 emulation currently requires hardware acceleration"). Anything needing a running device — launching the UI, or `connectedAndroidTest`/instrumented tests in `src/androidTest` — is not possible here. Only JVM unit tests (`src/test`), lint, and building the APK work headlessly.

Common commands (run from repo root):

- Build (dev/debug): `./gradlew assembleDebug` → `app/build/outputs/apk/debug/app-debug.apk`
- Unit tests (JVM): `./gradlew testDebugUnitTest`
- Lint: `./gradlew lintDebug` → report at `app/build/reports/lint-results-debug.html`
