---
title: Wrap in a Builder to get a context below the Scaffold you just built
stack: flutter
tags:
  - context
  - scaffold
  - inheritedwidget
  - gotcha
language: dart
file: lib/pages/home_page.dart
author:
  github: Ahmed-Ibrahim-a-a
  name: Ahmed Ibrahim
source: https://api.flutter.dev/flutter/widgets/Builder-class.html
publishedAt: 2026-07-19
---

```dart
Scaffold(
  body: Builder(
    builder: (context) => ElevatedButton(   // context BELOW Scaffold
      onPressed: () => Scaffold.of(context).openDrawer(),
      child: const Text('Menu'),
    ),
  ),
);
```

`Scaffold.of(context)` — like `Theme.of` and `ScaffoldMessenger.of` — walks *up* from the given context to find its ancestor. Call it with the same context that built the `Scaffold` and that ancestor doesn't exist yet: you get "No Scaffold widget found."

A `Builder` inserts a child context sitting below the `Scaffold`, so the lookup climbs to it and succeeds. Tradeoff: a separate child widget already has a lower context and needs no `Builder` — this is only for staying inside one `build` method.
