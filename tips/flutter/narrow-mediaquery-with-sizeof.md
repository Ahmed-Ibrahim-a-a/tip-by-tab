---
title: Use MediaQuery.sizeOf to rebuild on size only, not every MediaQuery change
stack: flutter
tags:
  - mediaquery
  - performance
  - rebuilds
language: dart
file: lib/widgets/adaptive_card.dart
author:
  github: Ahmed-Ibrahim-a-a
  name: Ahmed Ibrahim
source: https://api.flutter.dev/flutter/widgets/MediaQuery/sizeOf.html
publishedAt: 2026-07-19
---

```dart
// Rebuilds only when the SIZE changes:
final width = MediaQuery.sizeOf(context).width;

// vs this, which also rebuilds on keyboard, brightness, textScale...
// final width = MediaQuery.of(context).size.width;
```

`MediaQuery.of(context)` subscribes your widget to the entire `MediaQueryData`, so it rebuilds when the keyboard slides up (`viewInsets`), brightness flips, or text scale changes — even if you only read `.size`.

The aspect accessors `sizeOf`, `paddingOf`, and `viewInsetsOf` (Flutter 3.10+) subscribe to just one field, so you rebuild only when that value actually moves. Prefer them on frequently rebuilt widgets. Tradeoff: none worth noting — they are strictly narrower subscriptions than `.of`.
