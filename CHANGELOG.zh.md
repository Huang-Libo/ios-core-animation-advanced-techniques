# Changelog

[English](CHANGELOG.en.md)

## 2026-12-26

### Chapter 1–15 — 全量兼容性迁移

#### 通用改动

- 将全部 102 个工程（101 个 iOS 应用和 1 个 macOS 命令行工具）的 Debug、Release 最低支持版本统一提升至 27.3，包括 Chapter 01/1.1 从 iOS 6.1 的升级、`6.2`、`6.3`、`6.4` 的 target 级 5.0 覆盖和 `6.11` 的 macOS 10.8 覆盖。
- 将 101 个 iOS 应用全部迁移到 `UIWindowScene` 生命周期：新增 `SceneDelegate.h/.m`，更新 `AppDelegate`、编译目标引用和 Info.plist 中的 `UIApplicationSceneManifest`，保持原有根视图控制器、方向和示例行为。
- 101 个 iOS 应用的 Bundle ID 全部改由 `PRODUCT_BUNDLE_IDENTIFIER` 管理，统一设置为唯一的 `com.charcoaldesign.chapter<N>.example<M>`，`CFBundleIdentifier` 使用 `$(PRODUCT_BUNDLE_IDENTIFIER)`，并移除过时的 `armv7` 设备能力要求；保留 `11.4`、`11.5` 原有的横屏配置。
- 修正共享 Scheme：重命名与 target 不一致的 Scheme 并修正 `BuildableName`（`3.3`–`3.5`、`4.7`、`6.16`、`14.7`、`14.8`），为缺失共享 Scheme 的 `8.12` 和 `13.2` 补齐 Scheme；移除 `8.12` 遗留的 `-Wall` 链接参数。
- 共迁移 102 个 XIB：`Chapter 01/1.1/Classes/ViewController.xib` 由用户根据 Xcode 提示手动从旧版 Interface Builder 归档格式转换为现代 XIB 文档格式（version 3.0，Xcode 8+ 格式），这是模型最初遗漏的问题；模型随后主动使用 Xcode 27.3 的 `ibtool --upgrade` 迁移了 Chapter 2–15 的全部 101 个 XIB（包括 `8.12` 的两个子控制器 XIB 及 `6.1`–`6.16` 的自定义 XIB）。所有 102 个 XIB 均已移除旧版 `variant="6xAndEarlier"` 画布标记和旧模拟屏幕尺寸，统一使用与各应用方向匹配的现代 `retina6_12` 设备画布，并同步更新根视图及子视图 frame（39 个 Auto Layout XIB 按约束求解，62 个按 autoresizing 规则迁移，`11.4`、`11.5` 使用横屏画布）；原有视图层级、颜色、outlet、action 和 Auto Layout 约束均保留，全部可编译为 NIB，并在编译和模拟器运行验证中确认显示正常。
- 修正 `3.1`、`3.2`、`4.6`、`8.4`、`10.5` 工程中 `Classes` 分组错误指向不存在的 `LayerTest` 目录的问题，统一改为实际的 `Classes` 路径，消除 Xcode 中的红色目录显示。
- 修正 `4.6 LCDClock` 中 `LCDClock-Info.plist` 的文件引用：将 `sourceTree` 从 `<group>` 改为 `SOURCE_ROOT`，避免解析为不存在的 `Classes/Classes/LCDClock-Info.plist` 并在 Xcode 中显示为红色文件。
- 将 Chapter 1～9 顶层目录统一补零为 `Chapter 01`～`Chapter 09`，保证 shell、Finder 和 Xcode 中目录按章节顺序排列，并同步更新本文档中的工程路径与工程清单章节引用。
- 为全部 101 个 iOS 应用设置带示例编号前缀的 `CFBundleDisplayName`（例如 `7.1 AnimationTest`），保持 target、产品名和 Scheme 不变，便于在模拟器主屏幕快速识别和启动对应示例。
- 将 `3.4`、`3.5`、`7.1`、`7.2`、`7.3`、`7.6`、`8.5`、`10.3` 中由代码创建并加入图层树的自定义 `CALayer` 属性由 `weak` 改为 `strong`，修复图层在显示前被释放导致蓝色方块不显示，以及 `7.1`～`7.3` 点击 Change Color 后没有可见变化的问题。
- 所有 iOS 工程继续启用 `GCC_TREAT_WARNINGS_AS_ERRORS = YES`，通过修复源码和配置消除诊断，而不是全局关闭警告。

#### 专项修复

- Chapter 01/1.1 — LayerTest：作为首个修复工程，将 Debug 和 Release 配置的最低支持版本从 iOS 6.1 提升至 iOS 27.3；使用 `UIWindowScene` 生命周期替换已弃用的 `UIScreen.mainScreen` 和 `UIWindow.initWithFrame:`，新增 `SceneDelegate` 并接入 Scene 配置；使用 `PRODUCT_BUNDLE_IDENTIFIER` 管理 Bundle ID 并移除 `armv7` 设备能力要求；其 `ViewController.xib` 由用户按 Xcode 提示手动转换，模型最初遗漏了该问题。
- Chapter 2：`2.5 DrawingTest` 为 `ViewController` 补充 `CALayerDelegate` 协议声明，并将已弃用的 `UIScreen.mainScreen.scale` 替换为 `layerView.traitCollection.displayScale`。
- Chapter 3：`3.1 ClockFace`、`3.2 ClockFace` 更新已弃用的 `NSCalendar` 标识符和日历单位常量；`3.4 LayerTouchTest`、`3.5 LayerTouchTest` 将 `UIAlertView` 替换为 `UIAlertController`；`3.3`–`3.5` 修正 Scheme 文件名。
- Chapter 4：`4.6 LCDClock` 更新日历 API；`4.7 GroupedAlpha` 将 `LayerTest` Scheme 更正为 `GroupedAlpha`。
- Chapter 5：`5.1`–`5.10` 无额外源码问题，完成通用迁移、XIB 升级和运行验证。
- Chapter 6：`6.3 TextLayerTest` 将 `UIScreen.mainScreen.scale` 替换为 `labelView.traitCollection.displayScale`；`6.4 LayerLabel`、`6.9 ReflectionView`、`6.10 ScrollView` 在 `awakeFromNib` 中补充 `[super awakeFromNib]`；`6.12 TileTest` 补充 `CALayerDelegate` 协议声明并将格式串改为 `%02li` 和 `(long)` 参数；`6.14 GLTest` 保留原 OpenGL ES/GLKit 演示并配置 `GLES_SILENCE_DEPRECATION`、`GLKIT_SILENCE_DEPRECATION` 兼容宏；`6.16 VideoTest` 将 `LayerTest` Scheme 更正为 `VideoTest`。
- Chapter 6 `6.11 TileCutter`（macOS 命令行工具）：最低支持版本从 macOS 10.8 提升至 27.3；将 `NSJPEGFileType` 替换为 `NSBitmapImageFileTypeJPEG`，将 `properties:nil` 替换为 `@{}`，并补齐共享 `TileCutter` Scheme。
- Chapter 7：`7.5 ActionTest` 将已弃用的 `beginAnimations:context:` / `commitAnimations` 替换为 block 形式的 `animateWithDuration:animations:`。
- Chapter 8：`8.3 AnimationDelegate`、`8.4 ClockFace`、`8.15 StartStopTest` 补充 `CAAnimationDelegate` 协议声明；`8.4` 更新日历 API；`8.12 TabBarTransition` 保留 `UITabBarController` 根控制器、`FirstViewController`/`SecondViewController` 和 `CATransition` 切换动画，使用专用 `SceneDelegate` 并补齐共享 Scheme。
- Chapter 9：`9.1 RepeatTest` 补充 `CAAnimationDelegate` 协议声明；其余工程完成通用迁移。
- Chapter 10：`10.5 EasedClock` 更新日历 API 并补充 `CAAnimationDelegate` 协议声明；`10.6`–`10.8 BouncyBall` 补充 `CAAnimationDelegate` 协议声明。
- Chapter 11：`11.3 PhysicsTest`、`11.4 PhysicsTest`、`11.5 SimulationTime` 将仅含 `i386/armv7/armv7s` 的 Chipmunk 6.1.x 静态库替换为使用上游 Chipmunk 6.1.4 官方源码分别基于 iPhoneOS 27.3 SDK（arm64）与 iPhoneSimulator 27.3 SDK（x86_64/arm64）重编的 `Chipmunk.xcframework`，同时支持真机与模拟器链接，并附带上游 `LICENSE.txt`（MIT）；三个工程的 `viewDidLoad` 同时补齐 `[super viewDidLoad]`，并清理已失效的 `LIBRARY_SEARCH_PATHS`。
- Chapter 11：`11.4 PhysicsTest`、`11.5 SimulationTime` 移除 iOS 27 已废止的 `UIAccelerometer`/`UIAccelerometerDelegate`，迁移到 CoreMotion 的 `CMMotionManager`，保持 `y/-x` 重力映射；仅在加速计可用时启动更新，链接 `CoreMotion.framework`，并保留原横屏配置。
- Chapter 12：`12.2 Performance` 将 `rasterizationScale` 使用的 `UIScreen.mainScreen.scale` 替换为 `tableView.traitCollection.displayScale`。
- Chapter 13：`13.1 DrawingTest`、`13.2 DrawingTest`、`13.3 Chalkboard`、`13.4 Chalkboard` 的 `DrawingView` 在 `awakeFromNib` 中补充 `[super awakeFromNib]`；`13.2` 补齐共享 Scheme。
- Chapter 14：`14.1`、`14.2`、`14.3`、`14.5` 的 `viewDidLoad` 补齐 `[super viewDidLoad]`；`14.4 CarouselTest` 补充 `CALayerDelegate`、`[super viewDidLoad]`，并将 tiled layer 的缩放替换为 `collectionView.traitCollection.displayScale`；`14.6 Benchmark` 使用 `%03li` 与 `(long)` 修正 `NSInteger` 格式串；`14.7 HybridImage` 将 Scheme 更正为 `HybridImage` 并修正 `BuildableName`；`14.8 PVRTCTest` 将 Scheme 更正为 `PVRTCTest`、修正 `BuildableName`，并保留原 OpenGL ES/GLKit 纹理演示同时配置兼容宏。
- Chapter 15：`15.2 RoundedCorners` 将 `UIScreen.mainScreen.scale` 替换为 `layerView.traitCollection.displayScale`；`15.4 Parallax`、`15.5 Parallax` 的 `viewDidLayoutSubviews` 补充 `[super viewDidLayoutSubviews]`，并使用 `%lu`/`%li` 与 `(unsigned long)`/`(long)` 修正 `NSUInteger`/`NSInteger` 日志格式串。

#### 验证

- 使用 Xcode 27.3 对全部 102 个工程执行 Debug 构建（iOS 工程使用 iPhone 18 Pro / iOS 27.3 模拟器），结果 **102/102 通过，编译器警告为 0**；其中 `6.11 TileCutter` 使用 macOS 构建并运行成功，Chapter 01/1.1 另完成 Release 模拟器构建。
- Chapter 11 的 `11.3`、`11.4`、`11.5` 另行通过 `generic/platform=iOS` 真机 arm64 构建，验证 `Chipmunk.xcframework` 的真机切片可正常链接。
- 101 个 iOS 应用逐个安装并启动到 iPhone 18 Pro（iOS 27.3）模拟器，启动日志无崩溃或未捕获异常，截图后应用进程仍存活，101 张截图逐项检查界面正常；101 个 Bundle ID 全部唯一，构建产物的 `MinimumOSVersion` 均为 `27.3`，构建产物及模拟器已安装应用的 `CFBundleDisplayName` 均带示例编号前缀（如 `7.1 AnimationTest`）。修复 `weak CALayer` 后重新构建并运行 `3.4`、`3.5`、`7.1`、`7.2`、`7.3`、`7.6`、`8.5`、`10.3`，8 个示例的蓝色方块均正常显示，并更新保留截图。
- `TileCutter` 以 `Chapter 01/1.1/Images/Default-568h@2x.png` 为输入运行退出码为 0，成功生成 15 张非空 JPEG 切片。
- 全仓库 102/102 个 XIB 均为现代 `version="3.0"` 文档格式和与应用方向匹配的 `retina6_12` 设备画布，无旧版 `<archive>`、`variant="6xAndEarlier"` 或旧模拟屏幕尺寸残留；根视图尺寸与画布一致（393×852 竖屏或 852×393 横屏），39 个 Auto Layout XIB 最大约束残差约 `0.0007`，62 个 autoresizing XIB 及全部根/子视图 frame 已同步迁移；逐个 `ibtool --compile` 无错误或警告，编译和模拟器运行验证确认保留原有界面内容。
- 工程结构审计确认全部 102 个工程均可被 `xcodebuild -list` 正常打开且只有唯一匹配 Scheme；619 个分组与 2137 个文件引用均解析成功、无缺失本地路径，XIB 引用的图片和自定义类和编译阶段源码均完整；全部 UIKit 生命周期重写均调用对应 `super` 方法、101 个 Bundle ID 唯一、所有 `Classes` 分组路径均存在且 Chapter 11 不再包含失效的 `LIBRARY_SEARCH_PATHS`；`git diff --check` 通过。

#### 涉及工程清单

注：工程目录路径为 `Chapter NN/N.x`（章节号补零为两位，例如 `Chapter 01/1.1`），每项名称为 Xcode target。

| 章节 | 工程 |
| --- | --- |
| Chapter 01 | `1.1 — LayerTest` |
| Chapter 02 | `2.1 — ContentsTest`<br>`2.2 — ContentsGravity`<br>`2.3 — LayerSprites`<br>`2.4 — StretchableButtons`<br>`2.5 — DrawingTest` |
| Chapter 03 | `3.1 — ClockFace`<br>`3.2 — ClockFace`<br>`3.3 — OverlapTest`<br>`3.4 — LayerTouchTest`<br>`3.5 — LayerTouchTest` |
| Chapter 04 | `4.1 — ClipTest`<br>`4.2 — ClipTest`<br>`4.3 — ClipTest`<br>`4.4 — ShadowTest`<br>`4.5 — MaskTest`<br>`4.6 — LCDClock`<br>`4.7 — GroupedAlpha` |
| Chapter 05 | `5.1 — LayerTest`<br>`5.2 — LayerTest`<br>`5.3 — LayerTest`<br>`5.4 — LayerTest`<br>`5.5 — LayerTest`<br>`5.6 — LayerTest`<br>`5.7 — LayerTest`<br>`5.8 — LayerTest`<br>`5.9 — CubeTest`<br>`5.10 — LightingTest` |
| Chapter 06 | `6.1 — ShapeLayerTest`<br>`6.2 — TextLayerTest`<br>`6.3 — TextLayerTest`<br>`6.4 — LayerLabel`<br>`6.5 — CubeTest`<br>`6.6 — GradientTest`<br>`6.7 — GradientTest`<br>`6.8 — ReplicatorTest`<br>`6.9 — ReflectionTest`<br>`6.10 — ScrollTest`<br>`6.11 — TileCutter`（macOS 命令行工具）<br>`6.12 — TileTest`<br>`6.13 — ParticleTest`<br>`6.14 — GLTest`<br>`6.15 — VideoTest`<br>`6.16 — VideoTest` |
| Chapter 07 | `7.1 — AnimationTest`<br>`7.2 — TransactionTest`<br>`7.3 — CompletionTest`<br>`7.4 — DurationTest`<br>`7.5 — ActionTest`<br>`7.6 — CustomActionTest`<br>`7.7 — PresentationLayerTest` |
| Chapter 08 | `8.1 — AnimationTest`<br>`8.2 — AnimationTest`<br>`8.3 — AnimationDelegate`<br>`8.4 — ClockFace`<br>`8.5 — KeyframeTest`<br>`8.6 — PathTest`<br>`8.7 — PathTest`<br>`8.8 — RotationTest`<br>`8.9 — RotationTest`<br>`8.10 — GroupTest`<br>`8.11 — TransitionTest`<br>`8.12 — TabBarTransition`<br>`8.13 — UIKitTransitionTest`<br>`8.14 — CustomTransition`<br>`8.15 — StartStopTest` |
| Chapter 09 | `9.1 — RepeatTest`<br>`9.2 — AutoreverseTest`<br>`9.3 — TimeOffsetTest`<br>`9.4 — ManualAnimation` |
| Chapter 10 | `10.1 — EasingTest`<br>`10.2 — UIKitEasing`<br>`10.3 — KeyframeTest`<br>`10.4 — EasingGraph`<br>`10.5 — EasedClock`<br>`10.6 — BouncyBall`<br>`10.7 — BouncyBall`<br>`10.8 — BouncyBall` |
| Chapter 11 | `11.1 — TimerTest`<br>`11.2 — DisplayLinkTest`<br>`11.3 — PhysicsTest`<br>`11.4 — PhysicsTest`<br>`11.5 — SimulationTime` |
| Chapter 12 | `12.1 — Performance`<br>`12.2 — Performance` |
| Chapter 13 | `13.1 — DrawingTest`<br>`13.2 — DrawingTest`<br>`13.3 — Chalkboard`<br>`13.4 — Chalkboard` |
| Chapter 14 | `14.1 — CarouselTest`<br>`14.2 — CarouselTest`<br>`14.3 — CarouselTest`<br>`14.4 — CarouselTest`<br>`14.5 — CarouselTest`<br>`14.6 — Benchmark`<br>`14.7 — HybridImage`<br>`14.8 — PVRTCTest` |
| Chapter 15 | `15.1 — RoundedCorners`<br>`15.2 — RoundedCorners`<br>`15.3 — Parallax`<br>`15.4 — Parallax`<br>`15.5 — Parallax` |
