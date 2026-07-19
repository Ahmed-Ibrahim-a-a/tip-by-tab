---
title: Reach for addPostFrameCallback when you need sizes right after first build
stack: flutter
tags:
  - lifecycle
  - layout
  - scheduler
  - gotcha
language: dart
file: lib/pages/chat_page.dart
author:
  github: Ahmed-Ibrahim-a-a
  name: Ahmed Ibrahim
source: https://api.flutter.dev/flutter/scheduler/SchedulerBinding/addPostFrameCallback.html
publishedAt: 2026-07-19
---

```dart
@override
void initState() {
  super.initState();
  WidgetsBinding.instance.addPostFrameCallback((_) {
    // after layout: sizes, scroll extents, showDialog are all safe here
    _scroll.jumpTo(_scroll.position.maxScrollExtent);
  });
}
```

Inside `initState` the widget isn't laid out yet — render sizes and scroll extents read as zero, and overlay work like `showDialog` or `SnackBar` throws. `addPostFrameCallback` defers your code to just after the current frame paints, when the geometry exists.

Classic uses: jump a list to the bottom, measure a widget, auto-open a dialog on first build. Tradeoff: it fires once — for continuous size tracking use `LayoutBuilder` instead.
