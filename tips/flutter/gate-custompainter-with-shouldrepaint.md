---
title: Gate CustomPainter repaints with an honest shouldRepaint comparison
stack: flutter
tags:
  - custompainter
  - rendering
  - performance
language: dart
file: lib/widgets/sparkline.dart
author:
  github: Ahmed-Ibrahim-a-a
  name: Ahmed Ibrahim
source: https://api.flutter.dev/flutter/rendering/CustomPainter/shouldRepaint.html
publishedAt: 2026-07-19
---

```dart
class Sparkline extends CustomPainter {
  Sparkline(this.points);
  final List<double> points;

  @override
  void paint(Canvas canvas, Size size) { /* draw the line */ }

  @override
  bool shouldRepaint(Sparkline old) =>
      !listEquals(old.points, points); // repaint only on real change
}
```

`shouldRepaint` decides whether `paint` re-runs when the widget rebuilds. Returning `true` — as many copy-paste snippets do — repaints on every parent rebuild, wasteful for a chart whose data rarely moves. Compare the inputs and repaint only when they differ.

Tradeoff: the comparison must be honest — return `false` while the data changed and stale pixels stay on screen. For `List` fields use `listEquals`, since `!=` on lists compares identity, not contents.
