---
title: Create the future once, not inside build, or FutureBuilder refetches forever
stack: flutter
tags:
  - futurebuilder
  - async
  - rebuilds
  - gotcha
language: dart
file: lib/pages/profile_page.dart
author:
  github: Ahmed-Ibrahim-a-a
  name: Ahmed Ibrahim
source: https://api.flutter.dev/flutter/widgets/FutureBuilder-class.html
publishedAt: 2026-07-19
---

```dart
late final Future<User> _user = api.fetchUser(id); // created once

@override
Widget build(BuildContext context) {
  return FutureBuilder<User>(
    future: _user,                    // NOT api.fetchUser(id) inline
    builder: (_, snap) => snap.hasData
        ? Text(snap.data!.name)
        : const CircularProgressIndicator(),
  );
}
```

Passing `api.fetchUser(id)` straight into `future:` re-runs the request on every rebuild — each parent `setState`, keyboard open, or theme change fires a fresh network call and flashes the spinner.

Build the future once, in a field or `initState`, so `FutureBuilder` keeps the same instance across rebuilds and holds its resolved data. Tradeoff: a cached future never re-runs — to refetch on demand, reassign the field inside `setState`.
