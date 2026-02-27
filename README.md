# UIKit Expert — Cursor Plugin

A Cursor plugin that provides a UIKit expert skill for writing, reviewing, and improving UIKit code following Apple's best practices and modern iOS APIs (iOS 13–26+).

## What's included

- **Skill** (`skills/uikit-expert/SKILL.md`) — workflow-driven guidance for building, reviewing, and improving UIKit features
- **References** (`skills/uikit-expert/references/`) — 14 deep-dive documents covering lifecycle, Auto Layout, collection views, navigation, animation, memory management, concurrency, interop, and more

## How it works

`SKILL.md` acts as a decision tree. Based on what you're doing — reviewing code, improving existing views, or building something new — it routes the agent to the relevant reference documents. Each reference is self-contained with correct/incorrect Swift examples and a summary checklist.

## Install

Use `/add-plugin` in Cursor chat and search for **UIKit Expert**, or browse the [Cursor Marketplace](https://cursor.com/marketplace).

## Topics covered

- View controller lifecycle (`viewIsAppearing`, child containment)
- Auto Layout (batch activation, constraint churn, animation)
- Modern collection views (diffable data sources, compositional layout, CellRegistration)
- Cell configuration (`UIContentConfiguration`, `configurationUpdateHandler`)
- List scroll performance (prefetching, `reconfigureItems`, cell reuse)
- Navigation (bar appearance 4-slot pattern, concurrent transitions)
- Animation (UIView.animate, PropertyAnimator, CAAnimation, springs)
- Memory management (retain cycles, `[weak self]`, Timer/CADisplayLink traps)
- Concurrency (`@MainActor`, Task lifecycle, Swift 6 migration)
- UIKit–SwiftUI interop (UIHostingController, UIViewRepresentable, UIHostingConfiguration)
- Image loading (downsampling, cell reuse race condition)
- Keyboard handling (`UIKeyboardLayoutGuide`)
- Adaptive appearance (trait changes, Dynamic Type, dark mode, VoiceOver)
- Modern APIs (Observation, `updateProperties()`, `.flushUpdates`, Liquid Glass)

## Plugin structure

```
.cursor-plugin/
  plugin.json
skills/
  uikit-expert/
    SKILL.md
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
