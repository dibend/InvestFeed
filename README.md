# InvestFeed

A Flutter reader for investing, markets, finance, and cryptocurrency RSS feeds. The app downloads public RSS feeds and opens articles in an in-app WebView. Network access is required.

An existing [Android release](https://github.com/dibend/InvestFeed/releases/tag/android) is available for installation. For a fresh build, follow the steps below.

## Current platform status

| Target | Status |
| --- | --- |
| Android | Project files are included; local and FlutLab APK builds are available. |
| iOS | Project files are included; build on macOS with Xcode and signing configured. |
| macOS | Flutter and `webview_flutter` support it, but this repository does not yet contain a `macos/` runner. Generate and configure it before building. |
| Linux and Windows | This app's `webview_flutter` article viewer has no implementation for these targets. A runner alone will not make the app usable; replace or adapt the viewer and test it first. |
| Web | Intentionally outside this project's build instructions. |

The current `pubspec.yaml` requires Dart 3 (`>=3.0.0 <4.0.0`). Flutter includes the Dart SDK; a separate Dart installation is unnecessary. See [Flutter's platform setup guide](https://docs.flutter.dev/platform-integration) and [`webview_flutter` platform support](https://pub.dev/packages/webview_flutter).

## Local setup

1. [Install the current stable Flutter SDK](https://docs.flutter.dev/install), add its `bin` directory to your `PATH`, and install the toolchain for the target platform. Android needs the Android SDK; iOS and macOS need a Mac with Xcode. Then check the setup:

   ```sh
   flutter --version
   dart --version
   flutter doctor -v
   ```

2. Clone this repository and fetch Dart packages:

   ```sh
   git clone https://github.com/dibend/InvestFeed.git
   cd InvestFeed
   flutter pub get
   flutter devices
   ```

3. Run on a connected Android device or emulator, or on an iOS simulator/device from macOS. Replace `DEVICE_ID` with a value printed by `flutter devices`:

   ```sh
   flutter run -d DEVICE_ID
   ```

4. Check code with `flutter analyze`. Feed content is loaded from third-party sites, so a successful build does not guarantee that every feed currently responds.

## FlutLab (no local SDK)

1. Sign in at [flutlab.io](https://flutlab.io), then import this GitHub repository or upload a ZIP of the repository root. Keep `pubspec.yaml`, `lib/`, and the platform folders together.
2. In the Builder settings, choose an **Android** target (for example, `android-arm64` for a modern phone or `android-x64` for an emulator). Do not choose the default Web target.
3. Press **Build**. Download the resulting APK, or use FlutLab Installer to load it on an Android device. Test the feed list and article viewer on the device.

FlutLab's [project import guide](https://flutlab.io/docs/how-to-add-a-project-to-the-sandbox) and [Android device guide](https://flutlab.io/docs/how-to-run-flutter-code-from-chatgpt-claude-or-gemini-on-a-real-android-device) describe the current interface. Use the local Xcode workflow below for a distributable iOS build.

## Native builds

Run these commands from the repository root after `flutter pub get`.

### Android (Linux, macOS, or Windows host)

```sh
flutter build apk --release
flutter build appbundle --release
```

The APK is at `build/app/outputs/flutter-apk/app-release.apk`; the Play Store bundle is at `build/app/outputs/bundle/release/app-release.aab`. Configure a unique application ID and [release signing](https://docs.flutter.dev/deployment/android) before distributing either artifact.

### iOS (macOS host)

Configure the app's bundle ID, signing team, and provisioning in `ios/Runner.xcworkspace` with Xcode. Then:

```sh
flutter build ipa --release
```

The archive is under `build/ios/archive/` and the IPA under `build/ios/ipa/`. See the [iOS release guide](https://docs.flutter.dev/deployment/ios) for signing and App Store or TestFlight submission. An iOS build cannot be produced locally on Linux or Windows.

### macOS (macOS host; setup required)

Add the missing runner, then allow outbound requests in both `macos/Runner/DebugProfile.entitlements` and `macos/Runner/Release.entitlements`:

```sh
flutter create --platforms=macos .
```

Add `<key>com.apple.security.network.client</key><true/>` inside each entitlement file's `<dict>`, then run:

```sh
flutter run -d macos
flutter build macos --release
```

Review and commit the generated `macos/` folder after testing. See Flutter's [desktop setup](https://docs.flutter.dev/platform-integration/desktop) and [macOS networking guidance](https://docs.flutter.dev/platform-integration/macos/building). Distribution requires Apple signing and, outside the App Store, notarization.

### Linux and Windows (port required)

Flutter can build these targets on their respective host operating systems, but this app's article viewer must first be ported to a plugin or external-link flow that works there. After changing and testing the viewer, generate the appropriate runner with `flutter create --platforms=linux .` or `flutter create --platforms=windows .`, then use `flutter run -d linux` / `flutter build linux --release` or `flutter run -d windows` / `flutter build windows --release`. See the [Flutter desktop guide](https://docs.flutter.dev/platform-integration/desktop). These are future porting steps, not verified build commands for the current app.

## Embedded content

Article pages come from external publishers and the current WebView enables JavaScript. Avoid entering sensitive data into pages you do not trust. Skipping Flutter Web does not remove risks from untrusted pages inside an embedded WebView.
