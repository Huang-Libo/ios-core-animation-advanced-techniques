# ios-core-animation-advanced-techniques <!-- omit in toc -->

[English](../README.md)

- [1.1. 本仓库内容](#11-本仓库内容)
- [1.2. 书籍](#12-书籍)
- [1.3. Core Animation UML 图](#13-core-animation-uml-图)
  - [1.3.1. CALayer 继承体系](#131-calayer-继承体系)
  - [1.3.2. 显示链路、Metal 与渲染器](#132-显示链路metal-与渲染器)
  - [1.3.3. 图表说明](#133-图表说明)
- [1.4. 相关资源](#14-相关资源)

## 1.1. 本仓库内容

本仓库包含《iOS Core Animation: Advanced Techniques》Chapter 1–15 的示例工程，并已适配 Xcode 27.3 与 iOS 27.3 模拟器。示例涵盖图层、绘制、几何、视觉效果、动画、物理模拟和性能调优等内容，另包含 macOS 命令行工具 `TileCutter`。所有工程均已通过构建和运行验证。

## 1.2. 书籍

[iOS Core Animation: Advanced Techniques](https://www.informit.com/store/ios-core-animation-advanced-techniques-9780133440751)，作者 Nick Lockwood（Addison-Wesley Professional，2013 年出版，ISBN 978-0-13-344075-1）：深入讲解 Apple Core Animation 框架的实战指南，通过示例代码、图示和讲解覆盖图层、绘制、几何、视觉效果、隐式与显式动画、物理模拟及性能调优等内容。

## 1.3. Core Animation UML 图

![QuartzCore 主要类关系简图](https://www.plantuml.com/plantuml/proxy?src=https://raw.githubusercontent.com/Huang-Libo/ios-core-animation-advanced-techniques/main/docs/QuartzCore-Summary.puml&fmt=svg)

PlantUML 源文件：[QuartzCore-Summary.puml](QuartzCore-Summary.puml)

### 1.3.1. CALayer 继承体系

![QuartzCore CALayer 继承体系](https://www.plantuml.com/plantuml/proxy?src=https://raw.githubusercontent.com/Huang-Libo/ios-core-animation-advanced-techniques/main/docs/QuartzCore-Layers.puml&fmt=svg)

PlantUML 源文件：[QuartzCore-Layers.puml](QuartzCore-Layers.puml)

### 1.3.2. 显示链路、Metal 与渲染器

![QuartzCore 显示链路、Metal 与渲染器](https://www.plantuml.com/plantuml/proxy?src=https://raw.githubusercontent.com/Huang-Libo/ios-core-animation-advanced-techniques/main/docs/QuartzCore-DisplayMetal.puml&fmt=svg)

PlantUML 源文件：[QuartzCore-DisplayMetal.puml](QuartzCore-DisplayMetal.puml)

### 1.3.3. 图表说明

- 所有图表均依据 [Core Animation — Apple Developer Documentation](https://developer.apple.com/documentation/quartzcore) 整理。
- 所有图均省略 Deprecated 符号，以及 Foundation 的 `NSObject` 和通用基础协议（`NSCoding`、`NSCopying`、`NSSecureCoding` 等）。
- `QuartzCore-Summary.puml` 为简略总览，省略叶子子类；详情见 `QuartzCore-Layers.puml`、`QuartzCore-Animations.puml` 和 `QuartzCore-DisplayMetal.puml`。
- `QuartzCore-Animations.puml` 中的 `CATransaction`、`CACurrentMediaTime()` 和 `CADisplayLink` 是没有对象关联的独立工具。
- 仅 macOS 可用的类型或方法以灰色填充并标注 `«macOS only»`（iOS 不可用）。

## 1.4. 相关资源

- [Core Animation — Apple Developer Documentation](https://developer.apple.com/documentation/quartzcore)：QuartzCore 与 Core Animation 的官方 API 文档。
- [Core Animation Programming Guide（归档版）](https://developer.apple.com/library/archive/documentation/Cocoa/Conceptual/CoreAnimation_guide/Introduction/Introduction.html)：Apple 归档的 Core Animation 概念指南。
- [iOS-Core-Animation-Advanced-Techniques 中文翻译](https://github.com/qunten/iOS-Core-Animation-Advanced-Techniques)：本书的中文翻译版本，按章节整理了图层、动画与性能优化等内容，适合对照阅读。
