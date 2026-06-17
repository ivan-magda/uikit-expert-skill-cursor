# UIKit Expert

A Cursor plugin that helps you write, review, and improve UIKit code following Apple's documented best practices and modern iOS APIs (iOS 13–26+).

## Table of Contents

- [Background](#background)
- [Philosophy](#philosophy)
- [Features](#features)
- [Installation](#installation)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [Contributing](#contributing)
- [License](#license)

## Background

UIKit has decades of accumulated API surface. Patterns that worked on iOS 9 now leak memory, break under Swift concurrency, or trip newer runtime assertions. Apple keeps adding modern replacements (`viewIsAppearing`, diffable data sources, `UIContentConfiguration`, `UIKeyboardLayoutGuide`, `registerForTraitChanges`), but the old habits persist in tutorials and codebases.

This plugin packages a UIKit expert skill for Cursor. It routes the agent to the right guidance based on whether you are reviewing existing code, refactoring a view, or building something new, then grounds each suggestion in correct and incorrect Swift examples.

## Philosophy

The skill sticks to facts and best practices, not architectural opinions:

- No mandated architecture (MVVM, VIPER, Coordinator). You keep your own structure.
- Separating business logic for testability is encouraged, not enforced.
- Correctness comes first, then performance.
- Guidance follows Apple's documented APIs and Human Interface Guidelines.
- "Suggest" and "consider" mark optional optimizations; "always" and "never" mark correctness issues.

## Features

The skill covers fourteen areas of UIKit, each backed by a deep-dive reference:

- **View controller lifecycle** — `viewIsAppearing` for geometry, `viewDidLoad` for one-time setup, child VC containment order
- **Auto Layout** — batch activation, eliminating constraint churn, priority traps, constraint animation
- **Modern collection views** — diffable data sources, compositional layout, `CellRegistration`, stable identity
- **Cell configuration** — `UIContentConfiguration`, `UIBackgroundConfiguration`, `configurationUpdateHandler`
- **List scroll performance** — prefetching, `reconfigureItems`, cell reuse cleanup
- **Navigation** — the 4-slot `UINavigationBarAppearance` pattern, concurrent-transition guards, large titles, deep links
- **Animation** — `UIView.animate`, `UIViewPropertyAnimator` state machine, `CAAnimation`, iOS 17 springs
- **Memory management** — retain cycles, `[weak self]`, Timer and CADisplayLink traps, delegate ownership
- **Concurrency** — `@MainActor`, Task lifecycle and cancellation, Swift 6 migration
- **UIKit–SwiftUI interop** — `UIHostingController` containment, `UIViewRepresentable`, `UIHostingConfiguration`
- **Image loading** — downsampling with ImageIO, decoded bitmap math, the cell-reuse race condition
- **Keyboard handling** — `UIKeyboardLayoutGuide`, scroll insets, iPad floating keyboard
- **Adaptive appearance** — trait changes, Dynamic Type, dark mode, VoiceOver
- **Modern APIs** — Observation framework, `updateProperties()`, `.flushUpdates`, `UIScene`, Liquid Glass

## Installation

Open the Cursor chat, run `/add-plugin`, and search for **UIKit Expert**. You can also browse the [Cursor Marketplace](https://cursor.com/marketplace).

## Usage

Once installed, the skill activates when you build new UIKit features, refactor existing views or view controllers, review code quality, adopt modern UIKit patterns, or bridge UIKit with SwiftUI. It does not cover SwiftUI-only code.

`SKILL.md` works as a decision tree with three entry points:

- **Review existing UIKit code** — walks lifecycle, Auto Layout, collection views, navigation, animation, memory, concurrency, and accessibility
- **Improve existing UIKit code** — maps legacy patterns to modern replacements (for example, `reloadItems` to `reconfigureItems`, GCD to Swift concurrency)
- **Implement a new UIKit feature** — sets up lifecycle, layout, the modern collection view stack, and accessibility from the start

Each branch points to a self-contained reference document with correct and incorrect Swift examples plus a review checklist.

## Project Structure

```
.cursor-plugin/
  plugin.json                      Plugin manifest (name, version, logo)
skills/
  uikit-expert/
    SKILL.md                       Workflow decision tree and core guidelines
    references/
      view-controller-lifecycle.md
      auto-layout.md
      modern-collection-views.md
      cell-configuration.md
      list-performance.md
      navigation-patterns.md
      animation-patterns.md
      memory-management.md
      concurrency-main-thread.md
      uikit-swiftui-interop.md
      image-loading.md
      keyboard-scroll.md
      adaptive-appearance.md
      modern-uikit-apis.md
assets/
  logo.svg
```

## Contributing

Issues and pull requests are welcome. When adding or revising reference material, keep each document self-contained, pair correct examples with the incorrect patterns they replace, and cite the iOS version that introduced the modern API.

## License

MIT, as declared in [`.cursor-plugin/plugin.json`](.cursor-plugin/plugin.json).
