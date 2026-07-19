---
title: Dispose every controller you create in a State, never one passed in
stack: flutter
tags:
  - dispose
  - controllers
  - memory
  - lifecycle
language: dart
file: lib/widgets/search_field.dart
author:
  github: Ahmed-Ibrahim-a-a
  name: Ahmed Ibrahim
source: https://api.flutter.dev/flutter/widgets/State/dispose.html
publishedAt: 2026-07-19
---

```dart
final _controller = TextEditingController();

@override
void dispose() {
  _controller.dispose(); // release listeners + native resources
  super.dispose();
}
```

`TextEditingController`, `ScrollController`, `AnimationController`, and `FocusNode` all retain listeners and platform resources. Create one in a `State` and skip `dispose()`, and it leaks each time the widget is rebuilt into existence — memory climbs and stale listeners keep firing against dead state.

Rule of thumb: anything you construct in a `State`, you dispose. Tradeoff: never dispose a controller *passed in* from a parent — the owner disposes it, and disposing it twice throws once the parent tries to use it.
