---
title: Pass the static subtree as AnimatedBuilder's child so it builds once
stack: flutter
tags:
  - animation
  - performance
  - animatedbuilder
  - rebuilds
language: dart
file: lib/widgets/spinner_badge.dart
author:
  github: Ahmed-Ibrahim-a-a
  name: Ahmed Ibrahim
source: https://api.flutter.dev/flutter/widgets/AnimatedBuilder-class.html
publishedAt: 2026-07-19
---

```dart
AnimatedBuilder(
  animation: _controller,
  child: const ExpensiveContent(),   // built ONCE
  builder: (_, child) => Transform.scale(
    scale: _controller.value,
    child: child,                    // reused every frame
  ),
);
```

`AnimatedBuilder` runs its `builder` on every tick — up to 60 times a second. Build the animated widget's content *inside* that builder and the entire subtree rebuilds each frame. Pass the parts that don't depend on the animation as the `child` argument: Flutter builds them once and hands the same instance back, so only the cheap `Transform` wrapper rebuilds.

The same `child` hatch exists on `ListenableBuilder` and `TweenAnimationBuilder`. Tradeoff: only widgets independent of the animation value can be hoisted — anything reading `_controller.value` stays in the builder.
