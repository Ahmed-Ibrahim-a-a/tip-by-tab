---
title: Rebuild one widget instead of the whole tree with ValueListenableBuilder
stack: flutter
tags:
  - performance
  - rebuilds
  - state
  - valuenotifier
language: dart
file: lib/widgets/counter_panel.dart
author:
  github: Ahmed-Ibrahim-a-a
  name: Ahmed Ibrahim
source: https://api.flutter.dev/flutter/widgets/ValueListenableBuilder-class.html
publishedAt: 2026-07-19
---

```dart
final _count = ValueNotifier(0);

@override
Widget build(BuildContext context) {
  return Column(children: [
    const ExpensiveHeader(),              // never rebuilds
    ValueListenableBuilder<int>(
      valueListenable: _count,
      builder: (_, value, __) => Text('$value'),
    ),
  ]);
}

void _inc() => _count.value++;           // no setState

@override
void dispose() { _count.dispose(); super.dispose(); }
```

`setState` re-runs the entire `build` method, rebuilding every child that isn't `const`. A `ValueNotifier` plus `ValueListenableBuilder` scopes the rebuild to just the builder's subtree, so `ExpensiveHeader` and its siblings are skipped when the value changes.

Reach for it on hot paths — counters, scroll progress, per-field validity — where one value updates often. Tradeoff: it's built for a single value; for derived or multi-field state prefer a real state-management solution. Always `dispose()` the notifier to avoid a leak.
