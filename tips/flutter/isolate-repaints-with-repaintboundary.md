---
title: Wrap an animating subtree in RepaintBoundary to isolate its repaints
stack: flutter
tags:
  - performance
  - rendering
  - repaintboundary
language: dart
file: lib/widgets/dashboard.dart
author:
  github: Ahmed-Ibrahim-a-a
  name: Ahmed Ibrahim
source: https://api.flutter.dev/flutter/widgets/RepaintBoundary-class.html
publishedAt: 2026-07-19
---

```dart
Stack(children: [
  RepaintBoundary(child: AnimatedBackground()), // repaints alone
  const ExpensiveStaticChart(),                 // not re-rasterized
]);
```

When a widget repaints — say, one frame of an animation — Flutter re-rasterizes everything sharing its layer, including static siblings that never changed. A `RepaintBoundary` gives the animating subtree its own layer, so its per-frame repaints stop dragging the rest of the screen along.

Reach for it around a continuously animating widget sitting next to expensive static content. Tradeoff: each boundary costs a little memory and compositing overhead, so scattering them everywhere backfires — confirm the win with the repaint-rainbow overlay in DevTools first.
