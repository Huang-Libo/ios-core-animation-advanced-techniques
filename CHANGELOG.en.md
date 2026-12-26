# Changelog

[中文](CHANGELOG.zh.md)

## 2026-12-26

### Chapters 1–15 — Full Compatibility Migration

#### Common Changes

- Raised the minimum deployment target for all 102 projects (101 iOS apps and 1 macOS command-line tool) to 27.3 in both Debug and Release configurations, including the upgrade of Chapter 01/1.1 from iOS 6.1, the target-level 5.0 overrides in `6.2`, `6.3`, and `6.4`, and the macOS 10.8 override in `6.11`.
- Migrated all 101 iOS apps to the `UIWindowScene` lifecycle: added `SceneDelegate.h/.m`, updated `AppDelegate`, compile-target references, and `UIApplicationSceneManifest` in Info.plist while preserving each app's root view controller, orientations, and sample behavior.
- Moved Bundle ID management in all 101 iOS apps to `PRODUCT_BUNDLE_IDENTIFIER`, assigned each app the unique `com.charcoaldesign.chapter<N>.example<M>` identifier, set `CFBundleIdentifier` to `$(PRODUCT_BUNDLE_IDENTIFIER)`, and removed the obsolete `armv7` device capability requirement; the existing landscape-only configurations in `11.4` and `11.5` were preserved.
- Fixed shared Schemes by renaming Schemes that did not match their targets and correcting `BuildableName` (`3.3`–`3.5`, `4.7`, `6.16`, `14.7`, `14.8`), added missing shared Schemes for `8.12` and `13.2`, and removed the legacy `-Wall` linker flag from `8.12`.
- Migrated 102 XIB files in total: `Chapter 01/1.1/Classes/ViewController.xib` was manually converted by the user after Xcode prompted for the upgrade, which was an issue initially missed by the model; the model then proactively used Xcode 27.3's `ibtool --upgrade` to migrate all 101 XIB files in Chapters 2–15 (including both child-controller XIBs in `8.12` and the custom XIBs in `6.1`–`6.16`). All 102 XIBs now use the modern `retina6_12` device canvas in the orientation matching each app, with the legacy `variant="6xAndEarlier"` marker and simulated screen metrics removed, and root/subview frames updated accordingly (39 Auto Layout XIBs solved from their constraints, 62 resized using autoresizing rules, and `11.4`/`11.5` using landscape canvases); the original view hierarchy, colors, outlets, actions, and Auto Layout constraints are preserved, and all compile to NIBs and were confirmed to display correctly in build and simulator runtime validation.
- Fixed the `Classes` groups in `3.1`, `3.2`, `4.6`, `8.4`, and `10.5`, which incorrectly pointed to a nonexistent `LayerTest` directory, and changed them to the actual `Classes` path to remove the red folder display in Xcode.
- Fixed the `LCDClock-Info.plist` file reference in `4.6 LCDClock` by changing its `sourceTree` from `<group>` to `SOURCE_ROOT`, preventing it from resolving to the nonexistent `Classes/Classes/LCDClock-Info.plist` and appearing as a red file in Xcode.
- Zero-padded the top-level Chapter 1–9 directories to `Chapter 01`–`Chapter 09` for correct lexicographic ordering in shells, Finder, and Xcode, and updated project path and project-list chapter references in this document.
- Set `CFBundleDisplayName` for all 101 iOS apps with an example-number prefix (for example, `7.1 AnimationTest`) while keeping targets, product names, and Schemes unchanged, making each example easier to identify and launch from the simulator Home Screen.
- Changed the code-created custom `CALayer` properties from `weak` to `strong` in `3.4`, `3.5`, `7.1`, `7.2`, `7.3`, `7.6`, `8.5`, and `10.3`, fixing premature deallocation that hid the blue sublayer and made the Change Color interaction in `7.1`–`7.3` appear to have no effect.
- Kept `GCC_TREAT_WARNINGS_AS_ERRORS = YES` enabled across all iOS projects, fixing source and configuration diagnostics instead of globally disabling warnings.

#### Specific Fixes

- Chapter 01/1.1 — LayerTest: as the first repaired project, raised the minimum deployment target in both Debug and Release configurations from iOS 6.1 to iOS 27.3; replaced deprecated `UIScreen.mainScreen` and `UIWindow.initWithFrame:` with the `UIWindowScene` lifecycle, added `SceneDelegate`, and adopted the Scene configuration; managed the Bundle ID with `PRODUCT_BUNDLE_IDENTIFIER` and removed the `armv7` device capability requirement; its `ViewController.xib` was manually converted by the user after Xcode prompted, an issue initially missed by the model.
- Chapter 2: `2.5 DrawingTest` added `CALayerDelegate` conformance to `ViewController` and replaced deprecated `UIScreen.mainScreen.scale` with `layerView.traitCollection.displayScale`.
- Chapter 3: `3.1 ClockFace` and `3.2 ClockFace` updated deprecated `NSCalendar` identifiers and calendar unit constants; `3.4 LayerTouchTest` and `3.5 LayerTouchTest` replaced `UIAlertView` with `UIAlertController`; `3.3`–`3.5` corrected Scheme filenames.
- Chapter 4: `4.6 LCDClock` updated the calendar API; `4.7 GroupedAlpha` corrected its Scheme from `LayerTest` to `GroupedAlpha`.
- Chapter 5: `5.1`–`5.10` had no additional source issues and completed the common migration, XIB upgrade, and runtime validation.
- Chapter 6: `6.3 TextLayerTest` replaced `UIScreen.mainScreen.scale` with `labelView.traitCollection.displayScale`; `6.4 LayerLabel`, `6.9 ReflectionView`, and `6.10 ScrollView` added `[super awakeFromNib]` in `awakeFromNib`; `6.12 TileTest` added `CALayerDelegate` conformance and fixed its format string to `%02li` with `(long)` arguments; `6.14 GLTest` retained its OpenGL ES/GLKit demo and added `GLES_SILENCE_DEPRECATION` and `GLKIT_SILENCE_DEPRECATION` compatibility macros; `6.16 VideoTest` corrected its Scheme from `LayerTest` to `VideoTest`.
- Chapter 6 `6.11 TileCutter` (macOS command-line tool): raised the minimum deployment target from macOS 10.8 to 27.3, replaced `NSJPEGFileType` with `NSBitmapImageFileTypeJPEG`, replaced `properties:nil` with `@{}`, and added a shared `TileCutter` Scheme.
- Chapter 7: `7.5 ActionTest` replaced deprecated `beginAnimations:context:` / `commitAnimations` with block-based `animateWithDuration:animations:`.
- Chapter 8: `8.3 AnimationDelegate`, `8.4 ClockFace`, and `8.15 StartStopTest` added `CAAnimationDelegate` conformance; `8.4` updated the calendar API; `8.12 TabBarTransition` retained its `UITabBarController` root, `FirstViewController`/`SecondViewController`, and `CATransition` switching animation, with a dedicated `SceneDelegate` and a shared Scheme.
- Chapter 9: `9.1 RepeatTest` added `CAAnimationDelegate` conformance; the remaining projects completed the common migration.
- Chapter 10: `10.5 EasedClock` updated the calendar API and added `CAAnimationDelegate` conformance; `10.6`–`10.8 BouncyBall` added `CAAnimationDelegate` conformance.
- Chapter 11: `11.3 PhysicsTest`, `11.4 PhysicsTest`, and `11.5 SimulationTime` replaced the Chipmunk 6.1.x static library that only contained `i386/armv7/armv7s` with `Chipmunk.xcframework`, rebuilt from the official upstream Chipmunk 6.1.4 source using the iPhoneOS 27.3 SDK (arm64) and iPhoneSimulator 27.3 SDK (x86_64/arm64) so both device and simulator linking are supported, and included the upstream `LICENSE.txt` (MIT); `viewDidLoad` in all three projects now calls `[super viewDidLoad]`, and the obsolete `LIBRARY_SEARCH_PATHS` entries were removed.
- Chapter 11: `11.4 PhysicsTest` and `11.5 SimulationTime` removed the `UIAccelerometer`/`UIAccelerometerDelegate` APIs obsoleted in iOS 27 and migrated to CoreMotion's `CMMotionManager`, preserving the `y/-x` gravity mapping; accelerometer updates start only when available, `CoreMotion.framework` is linked, and the landscape-only configurations remain unchanged.
- Chapter 12: `12.2 Performance` replaced `UIScreen.mainScreen.scale` used for `rasterizationScale` with `tableView.traitCollection.displayScale`.
- Chapter 13: `DrawingView` in `13.1 DrawingTest`, `13.2 DrawingTest`, `13.3 Chalkboard`, and `13.4 Chalkboard` added `[super awakeFromNib]` in `awakeFromNib`; `13.2` added a shared Scheme.
- Chapter 14: `viewDidLoad` in `14.1`, `14.2`, `14.3`, and `14.5` now calls `[super viewDidLoad]`; `14.4 CarouselTest` added `CALayerDelegate` and `[super viewDidLoad]`, and replaced the tiled layer scale with `collectionView.traitCollection.displayScale`; `14.6 Benchmark` fixed `NSInteger` format arguments with `%03li` and `(long)`; `14.7 HybridImage` corrected its Scheme to `HybridImage` and fixed `BuildableName`; `14.8 PVRTCTest` corrected its Scheme to `PVRTCTest`, fixed `BuildableName`, and retained its OpenGL ES/GLKit texture demo with compatibility macros.
- Chapter 15: `15.2 RoundedCorners` replaced `UIScreen.mainScreen.scale` with `layerView.traitCollection.displayScale`; `viewDidLayoutSubviews` in `15.4 Parallax` and `15.5 Parallax` now calls `[super viewDidLayoutSubviews]`, and their `NSUInteger`/`NSInteger` log format arguments were fixed with `%lu`/`%li` and `(unsigned long)`/`(long)`.

#### Verification

- Built all 102 projects in Debug with Xcode 27.3 (iOS projects on the iPhone 18 Pro / iOS 27.3 simulator); **102/102 passed with zero compiler warnings**, including `6.11 TileCutter`, which was built and run successfully as a macOS tool. Chapter 01/1.1 also passed a Release simulator build.
- `11.3`, `11.4`, and `11.5` in Chapter 11 separately passed `generic/platform=iOS` device arm64 builds, confirming that the device slice of `Chipmunk.xcframework` links correctly.
- Installed and launched all 101 iOS apps individually on the iPhone 18 Pro (iOS 27.3) simulator. Launch logs contained no crashes or uncaught exceptions; each app process was still alive before termination after its screenshot, and all 101 screenshots were inspected and showed correct UI. All 101 Bundle IDs are unique, every built product reported `MinimumOSVersion` as `27.3`, and the `CFBundleDisplayName` of both built products and apps installed on the simulator includes the example-number prefix (e.g. `7.1 AnimationTest`). After fixing the `weak CALayer` properties, `3.4`, `3.5`, `7.1`, `7.2`, `7.3`, `7.6`, `8.5`, and `10.3` were rebuilt and run, all eight show the blue sublayer correctly, and the preserved screenshots were updated.
- Ran `TileCutter` with `Chapter 01/1.1/Images/Default-568h@2x.png` as input; it exited with code 0 and generated 15 non-empty JPEG tiles.
- All 102/102 XIB files repository-wide use the modern `version="3.0"` document format and a `retina6_12` device canvas matching each app's orientation, with no legacy `<archive>`, `variant="6xAndEarlier"`, or simulated screen metrics remaining; root view sizes match the canvas (393×852 portrait or 852×393 landscape), the 39 Auto Layout XIBs have a maximum constraint residual of about `0.0007`, and the 62 autoresizing XIBs plus all root/subview frames were migrated accordingly; each passed `ibtool --compile` with no errors or warnings, and build and simulator runtime validation confirmed that the original UI content is preserved.
- Project structure auditing confirmed that all 102 projects open cleanly with `xcodebuild -list` and each has exactly one matching Scheme; all 619 groups and 2137 file references resolve without missing local paths, and the images/classes referenced by XIBs as well as compiled source files are complete; every rewritten UIKit lifecycle method calls its matching `super` method, all 101 Bundle IDs are unique, every `Classes` group points to an existing directory, and Chapter 11 no longer contains obsolete `LIBRARY_SEARCH_PATHS` entries; `git diff --check` passed.

#### Projects Covered

Note: each example maps to the project directory `Chapter NN/N.x` (chapter numbers are zero-padded, e.g. `Chapter 01/1.1`); the listed name is the Xcode target.

| Chapter | Projects |
| --- | --- |
| Chapter 01 | `1.1 — LayerTest` |
| Chapter 02 | `2.1 — ContentsTest`<br>`2.2 — ContentsGravity`<br>`2.3 — LayerSprites`<br>`2.4 — StretchableButtons`<br>`2.5 — DrawingTest` |
| Chapter 03 | `3.1 — ClockFace`<br>`3.2 — ClockFace`<br>`3.3 — OverlapTest`<br>`3.4 — LayerTouchTest`<br>`3.5 — LayerTouchTest` |
| Chapter 04 | `4.1 — ClipTest`<br>`4.2 — ClipTest`<br>`4.3 — ClipTest`<br>`4.4 — ShadowTest`<br>`4.5 — MaskTest`<br>`4.6 — LCDClock`<br>`4.7 — GroupedAlpha` |
| Chapter 05 | `5.1 — LayerTest`<br>`5.2 — LayerTest`<br>`5.3 — LayerTest`<br>`5.4 — LayerTest`<br>`5.5 — LayerTest`<br>`5.6 — LayerTest`<br>`5.7 — LayerTest`<br>`5.8 — LayerTest`<br>`5.9 — CubeTest`<br>`5.10 — LightingTest` |
| Chapter 06 | `6.1 — ShapeLayerTest`<br>`6.2 — TextLayerTest`<br>`6.3 — TextLayerTest`<br>`6.4 — LayerLabel`<br>`6.5 — CubeTest`<br>`6.6 — GradientTest`<br>`6.7 — GradientTest`<br>`6.8 — ReplicatorTest`<br>`6.9 — ReflectionTest`<br>`6.10 — ScrollTest`<br>`6.11 — TileCutter` (macOS command-line tool)<br>`6.12 — TileTest`<br>`6.13 — ParticleTest`<br>`6.14 — GLTest`<br>`6.15 — VideoTest`<br>`6.16 — VideoTest` |
| Chapter 07 | `7.1 — AnimationTest`<br>`7.2 — TransactionTest`<br>`7.3 — CompletionTest`<br>`7.4 — DurationTest`<br>`7.5 — ActionTest`<br>`7.6 — CustomActionTest`<br>`7.7 — PresentationLayerTest` |
| Chapter 08 | `8.1 — AnimationTest`<br>`8.2 — AnimationTest`<br>`8.3 — AnimationDelegate`<br>`8.4 — ClockFace`<br>`8.5 — KeyframeTest`<br>`8.6 — PathTest`<br>`8.7 — PathTest`<br>`8.8 — RotationTest`<br>`8.9 — RotationTest`<br>`8.10 — GroupTest`<br>`8.11 — TransitionTest`<br>`8.12 — TabBarTransition`<br>`8.13 — UIKitTransitionTest`<br>`8.14 — CustomTransition`<br>`8.15 — StartStopTest` |
| Chapter 09 | `9.1 — RepeatTest`<br>`9.2 — AutoreverseTest`<br>`9.3 — TimeOffsetTest`<br>`9.4 — ManualAnimation` |
| Chapter 10 | `10.1 — EasingTest`<br>`10.2 — UIKitEasing`<br>`10.3 — KeyframeTest`<br>`10.4 — EasingGraph`<br>`10.5 — EasedClock`<br>`10.6 — BouncyBall`<br>`10.7 — BouncyBall`<br>`10.8 — BouncyBall` |
| Chapter 11 | `11.1 — TimerTest`<br>`11.2 — DisplayLinkTest`<br>`11.3 — PhysicsTest`<br>`11.4 — PhysicsTest`<br>`11.5 — SimulationTime` |
| Chapter 12 | `12.1 — Performance`<br>`12.2 — Performance` |
| Chapter 13 | `13.1 — DrawingTest`<br>`13.2 — DrawingTest`<br>`13.3 — Chalkboard`<br>`13.4 — Chalkboard` |
| Chapter 14 | `14.1 — CarouselTest`<br>`14.2 — CarouselTest`<br>`14.3 — CarouselTest`<br>`14.4 — CarouselTest`<br>`14.5 — CarouselTest`<br>`14.6 — Benchmark`<br>`14.7 — HybridImage`<br>`14.8 — PVRTCTest` |
| Chapter 15 | `15.1 — RoundedCorners`<br>`15.2 — RoundedCorners`<br>`15.3 — Parallax`<br>`15.4 — Parallax`<br>`15.5 — Parallax` |
