---
title: Give stateful list rows a ValueKey so state follows the data, not the slot
stack: flutter
tags:
  - keys
  - lists
  - state
  - gotcha
language: dart
file: lib/widgets/todo_list.dart
author:
  github: Ahmed-Ibrahim-a-a
  name: Ahmed Ibrahim
source: https://api.flutter.dev/flutter/foundation/ValueKey-class.html
publishedAt: 2026-07-19
---

```dart
ReorderableListView(
  onReorder: _swap,
  children: [
    for (final item in items)
      TodoTile(key: ValueKey(item.id), item: item), // stable identity
  ],
);
```

Without a key, Flutter matches widgets to their `Element`/`State` by position. Reorder, insert, or delete a row and a `StatefulWidget` adopts its neighbor's `State` — wrong controller, wrong scroll offset, a checkbox that ticks the adjacent item.

A `ValueKey` ties the element to the item's identity instead of its slot, so `State` travels with the data. Reach for it whenever list children are stateful or the list can reorder. Tradeoff: the key must be stable and unique — `ValueKey(index)` defeats the purpose, because indices shift on every mutation.
