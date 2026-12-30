# ios-core-animation-advanced-techniques <!-- omit in toc -->

[中文](docs/README.zh.md)

- [1.1. About This Repository](#11-about-this-repository)
- [1.2. Book](#12-book)
- [1.3. Core Animation UML Diagram](#13-core-animation-uml-diagram)
  - [1.3.1. CALayer Hierarchy](#131-calayer-hierarchy)
  - [1.3.2. Display Links, Metal \& Renderers](#132-display-links-metal--renderers)
  - [1.3.3. Diagram Notes](#133-diagram-notes)
- [1.4. Related Resources](#14-related-resources)

## 1.1. About This Repository

This repository contains the sample projects for *iOS Core Animation: Advanced Techniques* (Chapters 1–15), updated to build with Xcode 27.3 and run on the iOS 27.3 simulator. The examples cover layers, drawing, geometry, visual effects, animations, physics, and performance tuning, along with the macOS `TileCutter` utility. All projects have been verified to build and run successfully.

## 1.2. Book

[iOS Core Animation: Advanced Techniques](https://www.informit.com/store/ios-core-animation-advanced-techniques-9780133440751) by Nick Lockwood (Addison-Wesley Professional, published 2013, ISBN 978-0-13-344075-1): An in-depth practical guide to Apple's Core Animation framework, covering layers, drawing, geometry, visual effects, implicit and explicit animations, physics, and performance tuning through sample code, diagrams, and explanations.

## 1.3. Core Animation UML Diagram

![QuartzCore simplified class relationships](https://www.plantuml.com/plantuml/proxy?src=https://raw.githubusercontent.com/Huang-Libo/ios-core-animation-advanced-techniques/main/docs/QuartzCore-Summary.puml&fmt=svg)

PlantUML source: [QuartzCore-Summary.puml](docs/QuartzCore-Summary.puml)

### 1.3.1. CALayer Hierarchy

![QuartzCore CALayer hierarchy](https://www.plantuml.com/plantuml/proxy?src=https://raw.githubusercontent.com/Huang-Libo/ios-core-animation-advanced-techniques/main/docs/QuartzCore-Layers.puml&fmt=svg)

PlantUML source: [QuartzCore-Layers.puml](docs/QuartzCore-Layers.puml)

### 1.3.2. Display Links, Metal & Renderers

![QuartzCore Display Links, Metal & Renderers](https://www.plantuml.com/plantuml/proxy?src=https://raw.githubusercontent.com/Huang-Libo/ios-core-animation-advanced-techniques/main/docs/QuartzCore-DisplayMetal.puml&fmt=svg)

PlantUML source: [QuartzCore-DisplayMetal.puml](docs/QuartzCore-DisplayMetal.puml)

### 1.3.3. Diagram Notes

- All diagrams are based on [Core Animation — Apple Developer Documentation](https://developer.apple.com/documentation/quartzcore).
- Deprecated symbols are omitted, along with Foundation's `NSObject` and generic Foundation protocols (`NSCoding`, `NSCopying`, `NSSecureCoding`, etc.).
- `QuartzCore-Summary.puml` is a simplified overview that omits leaf subclasses; see `QuartzCore-Layers.puml`, `QuartzCore-Animations.puml`, and `QuartzCore-DisplayMetal.puml` for details.
- In `QuartzCore-Animations.puml`, `CATransaction`, `CACurrentMediaTime()`, and `CADisplayLink` are intentionally standalone utilities with no object relationships.
- Types and members available on macOS only are filled in gray and marked `«macOS only»` (unavailable on iOS).

## 1.4. Related Resources

- [Core Animation — Apple Developer Documentation](https://developer.apple.com/documentation/quartzcore): Official API reference for QuartzCore and Core Animation.
- [Core Animation Programming Guide (Archived)](https://developer.apple.com/library/archive/documentation/Cocoa/Conceptual/CoreAnimation_guide/Introduction/Introduction.html): Apple's archived conceptual guide to Core Animation.
- [iOS Core Animation: Advanced Techniques — Chinese Translation](https://github.com/qunten/iOS-Core-Animation-Advanced-Techniques): A Chinese translation of the book, organized by chapter and covering layers, animations, performance optimization, and related topics; suitable for side-by-side reading.
