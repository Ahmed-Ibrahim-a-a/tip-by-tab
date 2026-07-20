---
title: Set cacheWidth so a thumbnail image doesn't decode at full resolution
stack: flutter
tags:
  - images
  - performance
  - memory
language: dart
file: lib/widgets/avatar.dart
author:
  github: Ahmed-Ibrahim-a-a
  name: Ahmed Ibrahim
source: https://api.flutter.dev/flutter/widgets/Image/Image.network.html
publishedAt: 2026-07-19
---

```dart
Image.network(
  url,
  width: 48,
  height: 48,
  cacheWidth: 96, // decode at ~2x display px, not the source's size
);
```

By default Flutter decodes an image at its full pixel dimensions and holds that bitmap in memory. A 3000×3000 photo shown as a 48px avatar still costs ~36 MB of RAM and a large GPU upload — do that across a list and you jank or OOM.

`cacheWidth`/`cacheHeight` decode the image smaller up front; set them to roughly the display size times `devicePixelRatio`. Tradeoff: resizing happens once at decode, and scaling the widget *up* later looks soft — size for the largest spot the image appears. For non-`Image` providers, wrap with `ResizeImage`.
