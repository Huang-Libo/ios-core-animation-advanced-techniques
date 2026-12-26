# Changelog

[中文](CHANGELOG.zh.md)

## 2026-12-26

### Chapter 1/1.1 — LayerTest

#### Fixes and Changes

- Raised the minimum deployment target in the Debug and Release configurations from iOS 6.1 to iOS 27.3, matching the highest SDK version available in the local Xcode 27.3 installation.
- Replaced deprecated `UIScreen.mainScreen` and `UIWindow.initWithFrame:` with the `UIWindowScene` lifecycle, fixing the build failure caused by deprecation warnings being treated as errors.
- Added `SceneDelegate.h` and `SceneDelegate.m` to create the application window and root view controller, and registered them in the project's compile target.
- Updated `AppDelegate` and `LayerTest-Info.plist` to adopt the Scene configuration.
- Used `PRODUCT_BUNDLE_IDENTIFIER` to manage the Bundle ID, removing the configuration warning in the newer Xcode.
- Removed the obsolete `armv7` device capability requirement.

#### User-Provided Fix

- While opening the project in Xcode, the user was prompted to convert the legacy XIB and manually converted `Chapter 1/1.1/Classes/ViewController.xib` from the legacy Interface Builder archive format to the modern XIB document format (version 3.0, Xcode 8+ format), preserving the existing view hierarchy, colors, outlets, and Auto Layout constraints. The model initially missed this issue; future compatibility checks must proactively migrate legacy-format XIB files.

#### Verification

- Debug clean build passed with no compiler warnings.
- Release simulator build passed.
- Installed and launched the app on the iPhone 18 Pro (iOS 27.3) simulator; the UI correctly displays the gray background, white container, and blue `CALayer`.
- No application crash was found in the launch logs, and `git diff --check` passed.
