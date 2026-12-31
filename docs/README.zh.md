# ios-core-animation-advanced-techniques <!-- omit in toc -->

[English](../README.md)

- [1.1. 本仓库内容](#11-本仓库内容)
- [1.2. 书籍](#12-书籍)
- [1.3. 示例一览](#13-示例一览)
- [1.4. Core Animation UML 图](#14-core-animation-uml-图)
  - [1.4.1. CALayer 继承体系](#141-calayer-继承体系)
  - [1.4.2. 显示链路、Metal 与渲染器](#142-显示链路metal-与渲染器)
  - [1.4.3. 图表说明](#143-图表说明)
- [1.5. 相关资源](#15-相关资源)

## 1.1. 本仓库内容

本仓库包含《iOS Core Animation: Advanced Techniques》Chapter 1–15 的示例工程，并已适配 Xcode 27.3 与 iOS 27.3 模拟器。示例涵盖图层、绘制、几何、视觉效果、动画、物理模拟和性能调优等内容，另包含 macOS 命令行工具 `TileCutter`。所有工程均已通过构建和运行验证。

## 1.2. 书籍

[iOS Core Animation: Advanced Techniques](https://www.informit.com/store/ios-core-animation-advanced-techniques-9780133440751)，作者 Nick Lockwood（Addison-Wesley Professional，2013 年出版，ISBN 978-0-13-344075-1）：深入讲解 Apple Core Animation 框架的实战指南，通过示例代码、图示和讲解覆盖图层、绘制、几何、视觉效果、隐式与显式动画、物理模拟及性能调优等内容。

## 1.3. 示例一览

每个示例位于 `Chapter NN/N.x` 目录。以下按章节列出仓库中的 102 个示例工程。

**Chapter 1：**

> 介绍图层树：CALayer backing layer 的工作原理以及图层层级的组织方式。

| 示例 | 说明 |
| --- | --- |
| 1.1 LayerTest | 创建蓝色 CALayer 子图层并添加到视图的 backing layer。 |

**Chapter 2：**

> 介绍图层内容：contentsGravity、contentsScale、contentsRect、contentsCenter 以及自定义绘制。

| 示例 | 说明 |
| --- | --- |
| 2.1 ContentsTest | 将图片设为图层 contents 并按比例适配显示。 |
| 2.2 ContentsGravity | 演示 contentsGravity、contentsScale 与 masksToBounds 裁剪。 |
| 2.3 LayerSprites | 使用 contentsRect 从精灵表中裁剪各个精灵。 |
| 2.4 StretchableButtons | 使用 contentsCenter 拉伸按钮图片并保持边角不变形。 |
| 2.5 DrawingTest | 实现 CALayerDelegate，在 drawLayer:inContext: 中绘制红色圆圈。 |

**Chapter 3：**

> 讲解图层几何：frame、bounds、position、anchorPoint、坐标转换、点击测试与 zPosition。

| 示例 | 说明 |
| --- | --- |
| 3.1 ClockFace | 通过定时器旋转图层指针实现模拟时钟。 |
| 3.2 ClockFace | 调整图层 anchorPoint，使时钟指针绕正确支点旋转。 |
| 3.3 OverlapTest | 使用 zPosition 改变图层叠放顺序。 |
| 3.4 LayerTouchTest | 使用 containsPoint: 判断触摸点所属图层。 |
| 3.5 LayerTouchTest | 使用 hitTest: 获取最上层被触摸图层。 |

**Chapter 4：**

> 介绍视觉效果：圆角、边框、阴影、蒙版与组透明度。

| 示例 | 说明 |
| --- | --- |
| 4.1 ClipTest | 设置 cornerRadius 并用 masksToBounds 裁剪内容。 |
| 4.2 ClipTest | 为圆角图层添加边框并进行裁剪。 |
| 4.3 ClipTest | 演示 masksToBounds 对阴影的裁剪，并用独立视图绘制阴影。 |
| 4.4 ShadowTest | 使用 shadowPath 为方形和圆形图层创建阴影。 |
| 4.5 MaskTest | 将图片图层作为 mask 应用到另一图层。 |
| 4.6 LCDClock | 使用 contentsRect 和最近邻缩放从数字精灵表拼出 LCD 时钟。 |
| 4.7 GroupedAlpha | 演示半透明复合按钮的组透明度及可选的光栅化。 |

**Chapter 5：**

> 介绍仿射变换与 3D 变换、透视投影、sublayerTransform 以及 3D 场景构建。

| 示例 | 说明 |
| --- | --- |
| 5.1 LayerTest | 使用仿射变换将图层旋转 45 度。 |
| 5.2 LayerTest | 在同一个变换中组合缩放、旋转和平移。 |
| 5.3 LayerTest | 对图层应用错切（shear）变换。 |
| 5.4 LayerTest | 绕 Y 轴将图层旋转 45 度。 |
| 5.5 LayerTest | 通过 m34 变换分量添加透视效果。 |
| 5.6 LayerTest | 使用 sublayerTransform 为两个图层应用统一透视。 |
| 5.7 LayerTest | 在二维平面中反向旋转外层旋转图层里的内层图层。 |
| 5.8 LayerTest | 在带透视的三维空间中反向旋转内外图层。 |
| 5.9 CubeTest | 用六个 UIView 图层表面构建三维立方体。 |
| 5.10 LightingTest | 根据表面法线与光照方向计算漫反射光照。 |

**Chapter 6：**

> 介绍专用图层：形状、文本、渐变、复制、滚动、平铺、粒子、OpenGL 与视频图层。

| 示例 | 说明 |
| --- | --- |
| 6.1 ShapeLayerTest | 使用 CAShapeLayer 绘制自定义路径。 |
| 6.2 TextLayerTest | 使用 CATextLayer 显示普通文本。 |
| 6.3 TextLayerTest | 使用 CATextLayer 和 Core Text 属性显示富文本。 |
| 6.4 LayerLabel | 继承 UILabel 并以 CATextLayer 作为 backing layer。 |
| 6.5 CubeTest | 在 CATransformLayer 中用纯 CALayer 面构建三维立方体。 |
| 6.6 GradientTest | 创建基本线性渐变图层。 |
| 6.7 GradientTest | 通过 locations 控制渐变色标位置。 |
| 6.8 ReplicatorTest | 使用 CAReplicatorLayer 按旋转变换和颜色偏移复制图层。 |
| 6.9 ReflectionTest | 通过复制、翻转并降低透明度为图层添加倒影。 |
| 6.10 ScrollTest | 使用 CAScrollLayer 作为视图 backing layer 并通过拖动手势滚动。 |
| 6.11 TileCutter | macOS 命令行工具，将输入图片切分为 256×256 JPEG 瓦片。 |
| 6.12 TileTest | 使用 CATiledLayer 按需分块绘制大图。 |
| 6.13 ParticleTest | 使用 CAEmitterLayer 与 CAEmitterCell 发射火花粒子。 |
| 6.14 GLTest | 在 CAEAGLLayer 中使用 OpenGL ES 2 绘制彩色三角形。 |
| 6.15 VideoTest | 使用 AVPlayerLayer 播放内置视频。 |
| 6.16 VideoTest | 为 AVPlayerLayer 应用三维变换、圆角和边框。 |

**Chapter 7：**

> 介绍隐式动画、事务、action 查找以及动画完成回调。

| 示例 | 说明 |
| --- | --- |
| 7.1 AnimationTest | 修改图层 backgroundColor 触发隐式动画。 |
| 7.2 TransactionTest | 在 CATransaction 中设置隐式动画时长。 |
| 7.3 CompletionTest | 为 CATransaction 添加完成回调并在动画结束后旋转图层。 |
| 7.4 DurationTest | 直接修改视图 backing layer 属性以测试隐式动画时长。 |
| 7.5 ActionTest | 对比 UIView 动画块内外触发的图层 action。 |
| 7.6 CustomActionTest | 为 backgroundColor 变化注册自定义 CAAction。 |
| 7.7 PresentationLayerTest | 使用 presentationLayer 对移动中的图层进行点击检测。 |

**Chapter 8：**

> 介绍显式动画：基础动画、关键帧动画、动画组与转场动画，以及动画的启动与停止。

| 示例 | 说明 |
| --- | --- |
| 8.1 AnimationTest | 使用 CABasicAnimation 动画 backgroundColor 并展示回弹问题。 |
| 8.2 AnimationTest | 设置 fromValue/toValue 并同步更新模型属性以避免回弹。 |
| 8.3 AnimationDelegate | 在动画结束时通过 CAAnimationDelegate 应用最终属性值。 |
| 8.4 ClockFace | 基于 presentationLayer 用显式 CABasicAnimation 驱动时钟指针。 |
| 8.5 KeyframeTest | 使用 CAKeyframeAnimation 在多个颜色间过渡 backgroundColor。 |
| 8.6 PathTest | 使用 CAKeyframeAnimation.path 让飞船沿贝塞尔路径运动。 |
| 8.7 PathTest | 设置 rotationMode 使飞船朝向跟随路径切线。 |
| 8.8 RotationTest | 使用基础 transform 动画让飞船旋转 2π。 |
| 8.9 RotationTest | 使用 transform.rotation 与 byValue 实现连续旋转。 |
| 8.10 GroupTest | 使用 CAAnimationGroup 组合位置与颜色动画。 |
| 8.11 TransitionTest | 使用 CATransition 在图片间交叉淡入淡出。 |
| 8.12 TabBarTransition | 在 UITabBarController 切换标签时添加 CATransition 淡入效果。 |
| 8.13 UIKitTransitionTest | 使用 UIView transitionWithView:options: 翻转切换图片视图。 |
| 8.14 CustomTransition | 截取视图快照、更新视图并让快照动画消失。 |
| 8.15 StartStopTest | 启动/停止动画，并在 animationDidStop: 中观察 finished 标志。 |

**Chapter 9：**

> 介绍图层时间控制：重复、自动反转、速度、timeOffset 与手动时间控制。

| 示例 | 说明 |
| --- | --- |
| 9.1 RepeatTest | 使用 repeatCount 重复旋转动画。 |
| 9.2 AutoreverseTest | 使用 autoreverses 和 repeatDuration 让仓门往复摆动。 |
| 9.3 TimeOffsetTest | 通过滑块调整动画 speed 与 timeOffset。 |
| 9.4 ManualAnimation | 暂停图层并通过拖动手势修改 timeOffset 手动控制动画进度。 |

**Chapter 10：**

> 介绍缓动效果：时间函数、三次贝塞尔曲线、逐关键帧缓动与自定义插值。

| 示例 | 说明 |
| --- | --- |
| 10.1 EasingTest | 通过 CATransaction 为位置动画设置缓动函数。 |
| 10.2 UIKitEasing | 使用 UIView 动画曲线选项实现缓动。 |
| 10.3 KeyframeTest | 为关键帧动画的每一段设置 timingFunctions。 |
| 10.4 EasingGraph | 绘制 CAMediaTimingFunction 控制点对应的三次贝塞尔曲线。 |
| 10.5 EasedClock | 使用自定义三次贝塞尔缓动函数驱动时钟指针动画。 |
| 10.6 BouncyBall | 使用关键帧和分段缓动函数模拟小球弹跳。 |
| 10.7 BouncyBall | 通过自定义插值函数生成 60 帧关键帧。 |
| 10.8 BouncyBall | 对生成的关键帧应用自定义 bounceEaseOut 缓动函数。 |

**Chapter 11：**

> 介绍基于定时器的动画：NSTimer、CADisplayLink 以及 Chipmunk 物理模拟与固定时间步长。

| 示例 | 说明 |
| --- | --- |
| 11.1 TimerTest | 使用 NSTimer 以 60 Hz 手动驱动小球弹跳动画。 |
| 11.2 DisplayLinkTest | 使用 CADisplayLink 并根据实际帧间隔驱动动画。 |
| 11.3 PhysicsTest | 使用 Chipmunk 物理引擎模拟木箱下落。 |
| 11.4 PhysicsTest | 增加边界墙、多个木箱以及 CoreMotion 重力控制。 |
| 11.5 SimulationTime | 使用固定 1/120 秒时间步长实现稳定物理模拟。 |

**Chapter 12：**

> 介绍渲染性能调优与图层光栅化。

| 示例 | 说明 |
| --- | --- |
| 12.1 Performance | 渲染带阴影的 1000 行表格作为性能基准。 |
| 12.2 Performance | 开启表格单元格图层光栅化以减少离屏渲染开销。 |

**Chapter 13：**

> 介绍高效绘制：drawRect:、CAShapeLayer 与脏矩形重绘。

| 示例 | 说明 |
| --- | --- |
| 13.1 DrawingTest | 在 drawRect: 中使用 Core Graphics 绘制手指轨迹。 |
| 13.2 DrawingTest | 用 CAShapeLayer backing layer 替代 drawRect: 并实时更新路径。 |
| 13.3 Chalkboard | 保存笔触并在每次触摸时重绘整个画板。 |
| 13.4 Chalkboard | 使用脏矩形并只重绘与脏区域相交的笔触。 |

**Chapter 14：**

> 介绍图片的加载与 I/O：异步加载、解压、分块渲染、缓存、蒙版与 PVRTC 纹理。

| 示例 | 说明 |
| --- | --- |
| 14.1 CarouselTest | 在主线程同步加载列表图片。 |
| 14.2 CarouselTest | 在后台 GCD 队列加载图片并防止单元格复用错图。 |
| 14.3 CarouselTest | 在后台上下文中重绘图片以完成解压。 |
| 14.4 CarouselTest | 为每个单元格使用 CATiledLayer 分块渲染大图。 |
| 14.5 CarouselTest | 使用 NSCache 并预加载前后图片。 |
| 14.6 Benchmark | 统计不同图片目录的加载与解压耗时。 |
| 14.7 HybridImage | 使用 CGImageCreateWithMask 将彩色图片与灰度蒙版合成。 |
| 14.8 PVRTCTest | 使用 OpenGL ES 2 与 GLKit 渲染 PVRTC `.pvr` 纹理。 |

**Chapter 15：**

> 介绍图层性能优化技巧：高效圆角绘制与带裁剪、复用池的视差滚动。

| 示例 | 说明 |
| --- | --- |
| 15.1 RoundedCorners | 使用 CAShapeLayer 路径绘制圆角。 |
| 15.2 RoundedCorners | 使用 contentsCenter 拉伸小图绘制圆角。 |
| 15.3 Parallax | 在滚动视图中创建带透视变换的图层实现视差效果。 |
| 15.4 Parallax | 增加可见图层裁剪并仅在滚动时更新图层。 |
| 15.5 Parallax | 通过复用池回收离屏图层。 |

## 1.4. Core Animation UML 图

![QuartzCore 主要类关系简图](https://www.plantuml.com/plantuml/proxy?src=https://raw.githubusercontent.com/Huang-Libo/ios-core-animation-advanced-techniques/main/docs/QuartzCore-Summary.puml&fmt=svg)

PlantUML 源文件：[QuartzCore-Summary.puml](QuartzCore-Summary.puml)

### 1.4.1. CALayer 继承体系

![QuartzCore CALayer 继承体系](https://www.plantuml.com/plantuml/proxy?src=https://raw.githubusercontent.com/Huang-Libo/ios-core-animation-advanced-techniques/main/docs/QuartzCore-Layers.puml&fmt=svg)

PlantUML 源文件：[QuartzCore-Layers.puml](QuartzCore-Layers.puml)

### 1.4.2. 显示链路、Metal 与渲染器

![QuartzCore 显示链路、Metal 与渲染器](https://www.plantuml.com/plantuml/proxy?src=https://raw.githubusercontent.com/Huang-Libo/ios-core-animation-advanced-techniques/main/docs/QuartzCore-DisplayMetal.puml&fmt=svg)

PlantUML 源文件：[QuartzCore-DisplayMetal.puml](QuartzCore-DisplayMetal.puml)

### 1.4.3. 图表说明

- 所有图表均依据 [Core Animation — Apple Developer Documentation](https://developer.apple.com/documentation/quartzcore) 整理。
- 所有图均省略 Deprecated 符号，以及 Foundation 的 `NSObject` 和通用基础协议（`NSCoding`、`NSCopying`、`NSSecureCoding` 等）。
- `QuartzCore-Summary.puml` 为简略总览，省略叶子子类；详情见 `QuartzCore-Layers.puml`、`QuartzCore-Animations.puml` 和 `QuartzCore-DisplayMetal.puml`。
- `QuartzCore-Animations.puml` 中的 `CATransaction`、`CACurrentMediaTime()` 和 `CADisplayLink` 是没有对象关联的独立工具。
- 仅 macOS 可用的类型或方法以灰色填充并标注 `«macOS only»`（iOS 不可用）。

## 1.5. 相关资源

- [Core Animation — Apple Developer Documentation](https://developer.apple.com/documentation/quartzcore)：QuartzCore 与 Core Animation 的官方 API 文档。
- [Core Animation Programming Guide（归档版）](https://developer.apple.com/library/archive/documentation/Cocoa/Conceptual/CoreAnimation_guide/Introduction/Introduction.html)：Apple 归档的 Core Animation 概念指南。
- [iOS-Core-Animation-Advanced-Techniques 中文翻译](https://github.com/qunten/iOS-Core-Animation-Advanced-Techniques)：本书的中文翻译版本，按章节整理了图层、动画与性能优化等内容，适合对照阅读。
