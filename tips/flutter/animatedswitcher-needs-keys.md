---
title: AnimatedSwitcher compares keys, so give each child a distinct Key
stack: flutter
tags:
  - animation
  - animatedswitcher
  - keys
  - gotcha
language: dart
file: lib/widgets/status_view.dart
author:
  github: Ahmed-Ibrahim-a-a
  name: Ahmed Ibrahim
source: https://api.flutter.dev/flutter/widgets/AnimatedSwitcher-class.html
publishedAt: 2026-07-19
---

```dart
AnimatedSwitcher(
  duration: const Duration(milliseconds: 300),
  child: loading
      ? const Spinner(key: ValueKey('spin'))
      : Text(data, key: ValueKey(data)), // key drives the swap
);
```

`AnimatedSwitcher` cross-fades between its old and new `child` with no `AnimationController` to wire up. The catch that bites everyone: it decides whether the child *changed* by comparing widget **keys**, not content.

Two `Text` widgets with no key look identical to it, so the transition never fires and the text just snaps. Give each state a distinct `Key` and it animates. Tradeoff: it only animates a direct child swap — for list insertions and removals reach for `AnimatedList` instead.
