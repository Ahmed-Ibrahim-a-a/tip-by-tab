---
title: Dismissible needs a unique key and you must remove the item yourself
stack: flutter
tags:
  - dismissible
  - keys
  - lists
  - gotcha
language: dart
file: lib/widgets/inbox_list.dart
author:
  github: Ahmed-Ibrahim-a-a
  name: Ahmed Ibrahim
source: https://api.flutter.dev/flutter/widgets/Dismissible-class.html
publishedAt: 2026-07-19
---

```dart
Dismissible(
  key: ValueKey(message.id),      // unique + stable, never the index
  onDismissed: (_) => setState(() => messages.remove(message)),
  background: const ColoredBox(color: Colors.red),
  child: MessageTile(message),
);
```

`Dismissible` removes its child on swipe, but Flutter still reconciles the surviving rows by key. With no key — or a reused one — it loses track of which row went and throws "A dismissed Dismissible widget is still part of the tree," or animates away the wrong item.

Tie the key to the data's identity, never the list index. Tradeoff: `onDismissed` only removes the *widget* — you must also delete the item from your data source there, or it reappears on the next rebuild.
