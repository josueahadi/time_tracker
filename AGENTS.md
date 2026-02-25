# AGENTS.md

## Cursor Cloud specific instructions

### Project overview

Flutter Time Tracker app (Dart/Flutter). No backend, no database — all data persisted locally via `shared_preferences`. See `pubspec.yaml` for dependencies.

### Flutter SDK

Flutter SDK is installed at `/opt/flutter_sdk` and added to `PATH` via `~/.bashrc`. Dart SDK `^3.8.1` is required (bundled with Flutter).

### Key commands

| Action | Command |
|---|---|
| Install deps | `flutter pub get` |
| Lint / analyze | `flutter analyze` |
| Run tests | `flutter test` |
| Build web | `flutter build web` |
| Serve web build | `cd build/web && python3 -m http.server 8080` |

### Caveats

- The widget test in `test/widget_test.dart` is the default Flutter counter template and **does not match** the actual Time Tracker app. It will fail — this is a pre-existing issue, not a regression.
- `flutter analyze` reports 8 pre-existing info/warning-level diagnostics (no errors).
- Linux desktop deps (`libgtk-3-dev`, `ninja-build`, `cmake`, `pkg-config`, `clang`) are installed for `flutter run -d linux` if needed, but the easiest way to test on a headless VM is via the web target.
- Chrome is available at `/usr/local/bin/google-chrome` for `flutter run -d chrome` (requires a display; use web build + HTTP server for headless testing).
