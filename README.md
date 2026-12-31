# ios-core-animation-advanced-techniques <!-- omit in toc -->

[中文](docs/README.zh.md)

- [1.1. About This Repository](#11-about-this-repository)
- [1.2. Book](#12-book)
- [1.3. Examples](#13-examples)
- [1.4. Core Animation UML Diagram](#14-core-animation-uml-diagram)
  - [1.4.1. CALayer Hierarchy](#141-calayer-hierarchy)
  - [1.4.2. Display Links, Metal \& Renderers](#142-display-links-metal--renderers)
  - [1.4.3. Diagram Notes](#143-diagram-notes)
- [1.5. Related Resources](#15-related-resources)

## 1.1. About This Repository

This repository contains the sample projects for *iOS Core Animation: Advanced Techniques* (Chapters 1–15), updated to build with Xcode 27.3 and run on the iOS 27.3 simulator. The examples cover layers, drawing, geometry, visual effects, animations, physics, and performance tuning, along with the macOS `TileCutter` utility. All projects have been verified to build and run successfully.

## 1.2. Book

[iOS Core Animation: Advanced Techniques](https://www.informit.com/store/ios-core-animation-advanced-techniques-9780133440751) by Nick Lockwood (Addison-Wesley Professional, published 2013, ISBN 978-0-13-344075-1): An in-depth practical guide to Apple's Core Animation framework, covering layers, drawing, geometry, visual effects, implicit and explicit animations, physics, and performance tuning through sample code, diagrams, and explanations.

## 1.3. Examples

Each example is located in `Chapter NN/N.x`. The tables below briefly describe the 102 sample projects in this repository, organized by chapter.

**Chapter 1:**

> Introduces the layer tree: how `CALayer` backing layers work and how layer hierarchies are organized.

| Example | Description |
| --- | --- |
| 1.1 LayerTest | Adds a blue `CALayer` sublayer to the view's backing layer. |

**Chapter 2:**

> Covers layer contents: `contentsGravity`, `contentsScale`, `contentsRect`, `contentsCenter`, and custom drawing.

| Example | Description |
| --- | --- |
| 2.1 ContentsTest | Sets an image as layer contents and scales it with aspect-fit gravity. |
| 2.2 ContentsGravity | Demonstrates contents gravity, contentsScale, and masksToBounds clipping. |
| 2.3 LayerSprites | Crops sprites from a sprite sheet with contentsRect. |
| 2.4 StretchableButtons | Stretches a button image with contentsCenter while keeping corners fixed. |
| 2.5 DrawingTest | Implements CALayerDelegate and draws a red circle in drawLayer:inContext:. |

**Chapter 3:**

> Explains layer geometry: `frame`, `bounds`, `position`, `anchorPoint`, coordinate conversion, hit testing, and `zPosition`.

| Example | Description |
| --- | --- |
| 3.1 ClockFace | Builds an analog clock by rotating layer hands on a timer. |
| 3.2 ClockFace | Adjusts layer anchor points so clock hands rotate around their pivots. |
| 3.3 OverlapTest | Changes layer stacking order with zPosition. |
| 3.4 LayerTouchTest | Finds the touched layer with containsPoint:. |
| 3.5 LayerTouchTest | Finds the topmost touched layer with hitTest:. |

**Chapter 4:**

> Explores visual effects: rounded corners, borders, shadows, masks, and group opacity.

| Example | Description |
| --- | --- |
| 4.1 ClipTest | Sets cornerRadius and clips content with masksToBounds. |
| 4.2 ClipTest | Adds borders to rounded layers and clips them. |
| 4.3 ClipTest | Shows how masksToBounds clips shadows and uses a separate view for the shadow. |
| 4.4 ShadowTest | Uses shadowPath to draw square and circular layer shadows. |
| 4.5 MaskTest | Applies an image-backed layer as a mask to another layer. |
| 4.6 LCDClock | Builds an LCD clock from a digit sprite sheet using contentsRect and nearest-neighbor scaling. |
| 4.7 GroupedAlpha | Shows group opacity on a translucent composite button and optional rasterization. |

**Chapter 5:**

> Covers affine and 3D transforms, perspective, `sublayerTransform`, and building 3D scenes.

| Example | Description |
| --- | --- |
| 5.1 LayerTest | Rotates a layer by 45 degrees with an affine transform. |
| 5.2 LayerTest | Combines scale, rotation, and translation in one transform. |
| 5.3 LayerTest | Applies a shear transform to a layer. |
| 5.4 LayerTest | Rotates a layer 45 degrees around the Y axis. |
| 5.5 LayerTest | Adds perspective with the m34 transform component. |
| 5.6 LayerTest | Applies shared perspective to two layers with sublayerTransform. |
| 5.7 LayerTest | Counter-rotates an inner layer inside a rotated outer layer in 2D. |
| 5.8 LayerTest | Counter-rotates inner and outer layers in 3D with perspective. |
| 5.9 CubeTest | Builds a 3D cube from six UIView-backed layer faces. |
| 5.10 LightingTest | Computes diffuse lighting from face normals and light direction. |

**Chapter 6:**

> Surveys specialized layers: shape, text, gradient, replicator, scroll, tiled, emitter, OpenGL, and video layers.

| Example | Description |
| --- | --- |
| 6.1 ShapeLayerTest | Draws a custom path with CAShapeLayer. |
| 6.2 TextLayerTest | Displays plain text with CATextLayer. |
| 6.3 TextLayerTest | Displays attributed text with CATextLayer and Core Text attributes. |
| 6.4 LayerLabel | Subclasses UILabel with a CATextLayer backing layer. |
| 6.5 CubeTest | Builds a 3D cube from CALayer faces inside a CATransformLayer. |
| 6.6 GradientTest | Creates a basic linear gradient layer. |
| 6.7 GradientTest | Controls gradient color stop positions with locations. |
| 6.8 ReplicatorTest | Repeats a layer with rotation and color offsets using CAReplicatorLayer. |
| 6.9 ReflectionTest | Creates a reflection by replicating, flipping, and fading a layer. |
| 6.10 ScrollTest | Uses CAScrollLayer as a view's backing layer and scrolls it with pan gestures. |
| 6.11 TileCutter | macOS command-line tool that splits an image into 256×256 JPEG tiles. |
| 6.12 TileTest | Draws a large image tile by tile with CATiledLayer. |
| 6.13 ParticleTest | Emits spark particles with CAEmitterLayer and CAEmitterCell. |
| 6.14 GLTest | Draws a colored triangle with OpenGL ES 2 in a CAEAGLLayer. |
| 6.15 VideoTest | Plays a bundled video with AVPlayerLayer. |
| 6.16 VideoTest | Applies a 3D transform, rounded corners, and a border to AVPlayerLayer. |

**Chapter 7:**

> Explains implicit animations, transactions, actions, and completion handling.

| Example | Description |
| --- | --- |
| 7.1 AnimationTest | Changes a layer's backgroundColor to trigger implicit animation. |
| 7.2 TransactionTest | Sets implicit animation duration inside a CATransaction. |
| 7.3 CompletionTest | Adds a CATransaction completion block that rotates the layer. |
| 7.4 DurationTest | Modifies a view's backing layer directly to test implicit animation duration. |
| 7.5 ActionTest | Compares layer actions triggered inside and outside a UIView animation block. |
| 7.6 CustomActionTest | Registers a custom CAAction for backgroundColor changes. |
| 7.7 PresentationLayerTest | Uses presentationLayer to hit-test a moving layer. |

**Chapter 8:**

> Covers explicit animations: basic, keyframe, group, and transition animations, plus start/stop control.

| Example | Description |
| --- | --- |
| 8.1 AnimationTest | Animates backgroundColor with CABasicAnimation and shows the snap-back issue. |
| 8.2 AnimationTest | Sets fromValue/toValue and updates the model property to avoid snap-back. |
| 8.3 AnimationDelegate | Uses CAAnimationDelegate to apply the final property value when animation ends. |
| 8.4 ClockFace | Animates clock hands with explicit CABasicAnimation from the presentation layer. |
| 8.5 KeyframeTest | Animates backgroundColor through multiple colors with CAKeyframeAnimation. |
| 8.6 PathTest | Moves a ship along a Bezier path with CAKeyframeAnimation.path. |
| 8.7 PathTest | Adds rotationMode so the ship follows the path tangent. |
| 8.8 RotationTest | Rotates a ship by 2π with a basic transform animation. |
| 8.9 RotationTest | Uses transform.rotation and byValue for continuous rotation. |
| 8.10 GroupTest | Combines position and color animations in a CAAnimationGroup. |
| 8.11 TransitionTest | Crossfades images with CATransition. |
| 8.12 TabBarTransition | Adds a CATransition fade when switching tabs in a UITabBarController. |
| 8.13 UIKitTransitionTest | Flips an image view with UIView transitionWithView:options:. |
| 8.14 CustomTransition | Snapshots a view, updates it, and animates the snapshot away. |
| 8.15 StartStopTest | Starts and stops an animation and observes the finished flag in animationDidStop:. |

**Chapter 9:**

> Describes layer time control: repeat, autoreverse, speed, `timeOffset`, and manual animation.

| Example | Description |
| --- | --- |
| 9.1 RepeatTest | Repeats a rotation animation with repeatCount. |
| 9.2 AutoreverseTest | Swings a door with autoreverses and repeatDuration. |
| 9.3 TimeOffsetTest | Adjusts animation speed and timeOffset with sliders. |
| 9.4 ManualAnimation | Pauses a layer and scrubs animation progress with timeOffset via pan. |

**Chapter 10:**

> Covers easing: timing functions, cubic Bezier curves, per-keyframe easing, and custom interpolation.

| Example | Description |
| --- | --- |
| 10.1 EasingTest | Sets a CATransaction timing function for a position animation. |
| 10.2 UIKitEasing | Uses UIView animation curve options for easing. |
| 10.3 KeyframeTest | Assigns timing functions to each segment of a keyframe animation. |
| 10.4 EasingGraph | Plots the cubic Bezier curve of CAMediaTimingFunction control points. |
| 10.5 EasedClock | Animates clock hands with a custom cubic Bezier timing function. |
| 10.6 BouncyBall | Bounces a ball with keyframes and per-segment timing functions. |
| 10.7 BouncyBall | Generates 60 keyframes with a custom interpolation function. |
| 10.8 BouncyBall | Applies a custom bounceEaseOut easing to generated keyframes. |

**Chapter 11:**

> Explores timer-based animation with `NSTimer`, `CADisplayLink`, and Chipmunk physics simulation.

| Example | Description |
| --- | --- |
| 11.1 TimerTest | Drives a bouncing ball manually with NSTimer at 60 Hz. |
| 11.2 DisplayLinkTest | Uses CADisplayLink and actual elapsed frame time to drive the animation. |
| 11.3 PhysicsTest | Simulates a falling crate with the Chipmunk physics engine. |
| 11.4 PhysicsTest | Adds walls, multiple crates, and CoreMotion-driven gravity. |
| 11.5 SimulationTime | Uses a fixed 1/120 s simulation step for stable physics. |

**Chapter 12:**

> Covers rendering performance tuning and layer rasterization.

| Example | Description |
| --- | --- |
| 12.1 Performance | Renders 1000 shadowed table cells as a performance baseline. |
| 12.2 Performance | Rasterizes table cell layers to reduce offscreen rendering cost. |

**Chapter 13:**

> Explains efficient drawing with `drawRect:`, `CAShapeLayer`, and dirty-rect redrawing.

| Example | Description |
| --- | --- |
| 13.1 DrawingTest | Draws freehand touch paths with Core Graphics in drawRect:. |
| 13.2 DrawingTest | Replaces drawRect: with a CAShapeLayer backing layer and updates its path. |
| 13.3 Chalkboard | Stores brush strokes and redraws the whole board on each touch. |
| 13.4 Chalkboard | Uses dirty rects and redraws only strokes intersecting the dirty area. |

**Chapter 14:**

> Covers image loading and I/O: async loading, decompression, tiled rendering, caching, masks, and PVRTC textures.

| Example | Description |
| --- | --- |
| 14.1 CarouselTest | Loads table images synchronously on the main thread. |
| 14.2 CarouselTest | Loads images on a background GCD queue and guards against cell reuse. |
| 14.3 CarouselTest | Decompresses images by redrawing them in a background context. |
| 14.4 CarouselTest | Uses CATiledLayer per cell to render large images tile by tile. |
| 14.5 CarouselTest | Adds NSCache and preloads previous and next images. |
| 14.6 Benchmark | Measures image loading and decompression times across folders. |
| 14.7 HybridImage | Combines a color image with a grayscale mask using CGImageCreateWithMask. |
| 14.8 PVRTCTest | Renders a PVRTC `.pvr` texture with OpenGL ES 2 and GLKit. |

**Chapter 15:**

> Covers layer performance techniques: efficient rounded corners and parallax scrolling with culling and reuse.

| Example | Description |
| --- | --- |
| 15.1 RoundedCorners | Draws rounded corners with a CAShapeLayer path. |
| 15.2 RoundedCorners | Draws rounded corners by stretching a small image with contentsCenter. |
| 15.3 Parallax | Creates perspective-transformed layers in a scroll view for parallax scrolling. |
| 15.4 Parallax | Adds visible-layer culling and updates layers only while scrolling. |
| 15.5 Parallax | Recycles off-screen layers through a reuse pool. |

## 1.4. Core Animation UML Diagram

![QuartzCore simplified class relationships](https://www.plantuml.com/plantuml/proxy?src=https://raw.githubusercontent.com/Huang-Libo/ios-core-animation-advanced-techniques/main/docs/QuartzCore-Summary.puml&fmt=svg)

PlantUML source: [QuartzCore-Summary.puml](docs/QuartzCore-Summary.puml)

### 1.4.1. CALayer Hierarchy

![QuartzCore CALayer hierarchy](https://www.plantuml.com/plantuml/proxy?src=https://raw.githubusercontent.com/Huang-Libo/ios-core-animation-advanced-techniques/main/docs/QuartzCore-Layers.puml&fmt=svg)

PlantUML source: [QuartzCore-Layers.puml](docs/QuartzCore-Layers.puml)

### 1.4.2. Display Links, Metal & Renderers

![QuartzCore Display Links, Metal & Renderers](https://www.plantuml.com/plantuml/proxy?src=https://raw.githubusercontent.com/Huang-Libo/ios-core-animation-advanced-techniques/main/docs/QuartzCore-DisplayMetal.puml&fmt=svg)

PlantUML source: [QuartzCore-DisplayMetal.puml](docs/QuartzCore-DisplayMetal.puml)

### 1.4.3. Diagram Notes

- All diagrams are based on [Core Animation — Apple Developer Documentation](https://developer.apple.com/documentation/quartzcore).
- Deprecated symbols are omitted, along with Foundation's `NSObject` and generic Foundation protocols (`NSCoding`, `NSCopying`, `NSSecureCoding`, etc.).
- `QuartzCore-Summary.puml` is a simplified overview that omits leaf subclasses; see `QuartzCore-Layers.puml`, `QuartzCore-Animations.puml`, and `QuartzCore-DisplayMetal.puml` for details.
- In `QuartzCore-Animations.puml`, `CATransaction`, `CACurrentMediaTime()`, and `CADisplayLink` are intentionally standalone utilities with no object relationships.
- Types and members available on macOS only are filled in gray and marked `«macOS only»` (unavailable on iOS).

## 1.5. Related Resources

- [Core Animation — Apple Developer Documentation](https://developer.apple.com/documentation/quartzcore): Official API reference for QuartzCore and Core Animation.
- [Core Animation Programming Guide (Archived)](https://developer.apple.com/library/archive/documentation/Cocoa/Conceptual/CoreAnimation_guide/Introduction/Introduction.html): Apple's archived conceptual guide to Core Animation.
- [iOS Core Animation: Advanced Techniques — Chinese Translation](https://github.com/qunten/iOS-Core-Animation-Advanced-Techniques): A Chinese translation of the book, organized by chapter and covering layers, animations, performance optimization, and related topics; suitable for side-by-side reading.
