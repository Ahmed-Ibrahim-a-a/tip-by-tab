---
title: Animate fades with FadeTransition, not a rebuilt Opacity widget
stack: flutter
tags:
  - performance
  - animation
  - opacity
  - rendering
language: dart
file: lib/widgets/fade_card.dart
author:
  github: Ahmed-Ibrahim-a-a
  name: Ahmed Ibrahim
source: https://api.flutter.dev/flutter/widgets/FadeTransition-class.html
publishedAt: 2026-07-19
---

```dart
FadeTransition(
  opacity: _controller,        // an Animation<double>
  child: const ExpensiveCard(),
);
// not: Opacity(opacity: _controller.value, child: ...)
```

The `Opacity` widget pushes its subtree into an offscreen buffer to blend it. Cheap once — but animating its value rebuilds and re-composites that buffer every single frame. `FadeTransition` (and `AnimatedOpacity`) drive the alpha at the compositor layer, skipping the per-frame rebuild.

Prefer them for any *animated* fade. Tradeoff: a static, never-changing opacity is fine with plain `Opacity`; and even fully transparent still costs to composite — to truly skip a child, use `Visibility` or don't build it.
