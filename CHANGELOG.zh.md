# Changelog

[English](CHANGELOG.en.md)

## 2026-12-26

### Chapter 1/1.1 — LayerTest

#### 修复与调整

- 将 Debug 和 Release 配置的最低支持版本从 iOS 6.1 提升至 iOS 27.3，与本机 Xcode 27.3 的最高 SDK 版本保持一致。
- 使用 `UIWindowScene` 生命周期替换已弃用的 `UIScreen.mainScreen` 和 `UIWindow.initWithFrame:`，修复弃用警告被作为错误处理导致的构建失败。
- 新增 `SceneDelegate.h` 和 `SceneDelegate.m`，负责创建应用窗口及根视图控制器，并在工程编译目标中注册。
- 更新 `AppDelegate` 和 `LayerTest-Info.plist`，接入 Scene 配置。
- 使用 `PRODUCT_BUNDLE_IDENTIFIER` 管理 Bundle ID，消除新版 Xcode 的配置警告。
- 移除过时的 `armv7` 设备能力要求。

#### 用户手动补充

- 用户在 Xcode 中打开工程时收到旧版 XIB 转换提示，随后手动将 `Chapter 1/1.1/Classes/ViewController.xib` 从旧版 Interface Builder 归档格式转换为现代 XIB 文档格式（version 3.0，Xcode 8+ 格式），保留原有视图层级、颜色、outlet 和 Auto Layout 约束。此项为模型最初遗漏的问题；后续兼容性检查必须由模型主动完成旧格式 XIB 的转换。

#### 验证

- Debug 干净构建通过，无编译警告。
- Release 模拟器构建通过。
- 已在 iPhone 18 Pro（iOS 27.3）模拟器上安装并启动，界面正常显示灰色背景、白色容器及蓝色 `CALayer`。
- 启动日志中未发现应用崩溃，`git diff --check` 通过。
