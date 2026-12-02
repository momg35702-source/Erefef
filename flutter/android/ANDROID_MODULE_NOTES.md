# RustDesk Android module notes

This archive contains the complete `flutter/android/` directory from the supplied RustDesk source archive, with its Gradle configuration, manifest, Kotlin sources, resources, accessibility configuration, and Gradle wrapper files.

## Important integration boundary

The Android module is not a standalone Android application. It is loaded by the Flutter project at `flutter/` and depends on Rust/Cargo sources and generated native libraries elsewhere in the repository. Keep this directory in place when building RustDesk for Android.

File-transfer screens, session initiation, and much of the file-transfer policy are implemented in Flutter/Dart and Rust outside this directory. Removing only Android files cannot reliably disable file transfer; deleting `DocumentPicker` or `DocumentStorage` is especially unsafe because the native document picker also supports log-folder selection and storage operations. A complete file-transfer removal requires coordinated changes outside this Android module and a full repository build/test.

## Security and functionality intentionally preserved

- Android MediaProjection consent flow and lifecycle handling.
- Foreground screen-capture service and its visible notification.
- Accessibility/input service used for authorized remote input.
- Existing permission declarations and Android 12+ notification behavior.
- Document picker support still required by the existing Flutter code.

No attempt is made here to hide active sessions, suppress consent, bypass Android permissions, or silently accept remote connections.

## Build validation

This environment did not have the Flutter SDK or Cargo installed, so an APK build could not be run. The supplied source was packaged without changing the Android build scripts or Kotlin implementation. Build from the repository root using the project's documented RustDesk Android build process; do not try to build this subfolder by itself.
