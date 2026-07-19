---
title: Move heavy parsing off the UI thread with compute() and an isolate
stack: flutter
tags:
  - isolates
  - performance
  - async
  - compute
language: dart
file: lib/data/feed_repository.dart
author:
  github: Ahmed-Ibrahim-a-a
  name: Ahmed Ibrahim
source: https://api.flutter.dev/flutter/foundation/compute-constant.html
publishedAt: 2026-07-19
---

```dart
// A big synchronous parse would jank the UI; run it on an isolate:
final items = await compute(_parseItems, jsonString);

List<Item> _parseItems(String raw) => // top-level or static function
    (jsonDecode(raw) as List).cast<Map<String, dynamic>>()
        .map(Item.fromJson)
        .toList();
```

Flutter's UI runs on one isolate; a synchronous parse or decode over a few MB blocks it and drops frames. `compute()` spins up a background isolate, runs the function there, and returns the result — your animations stay smooth.

Tradeoff: the callback must be top-level or `static` (an isolate can't close over your `State`), and arguments and results are *copied* across the boundary — so it's a net loss for tiny payloads where the copy costs more than the work saved.
