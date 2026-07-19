---
title: Give an AnimationController a vsync and dispose it, or leak a ticker
stack: flutter
tags:
  - animation
  - animationcontroller
  - ticker
  - lifecycle
language: dart
file: lib/widgets/pulse.dart
author:
  github: Ahmed-Ibrahim-a-a
  name: Ahmed Ibrahim
source: https://api.flutter.dev/flutter/widgets/SingleTickerProviderStateMixin-mixin.html
publishedAt: 2026-07-19
---

```dart
class _PulseState extends State<Pulse>
    with SingleTickerProviderStateMixin {
  late final _c = AnimationController(
    vsync: this,                          // ticker tied to this widget
    duration: const Duration(seconds: 1),
  )..repeat(reverse: true);

  @override
  void dispose() { _c.dispose(); super.dispose(); } // stop the ticker
}
```

The `vsync` (a `TickerProvider`, supplied by `SingleTickerProviderStateMixin` via `this`) pauses the controller's ticker when the route is off-screen. Omit it and a repeating animation keeps ticking in the background, burning battery and CPU.

And you must `dispose()` the controller, or the ticker leaks and Flutter asserts in debug. Tradeoff: use `SingleTickerProviderStateMixin` for one controller; for several in the same `State`, switch to `TickerProviderStateMixin`.
