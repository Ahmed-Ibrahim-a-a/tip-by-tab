---
title: Keep scrolled-off tab state alive with AutomaticKeepAliveClientMixin
stack: flutter
tags:
  - state
  - keepalive
  - lists
  - performance
language: dart
file: lib/pages/feed_tab.dart
author:
  github: Ahmed-Ibrahim-a-a
  name: Ahmed Ibrahim
source: https://api.flutter.dev/flutter/widgets/AutomaticKeepAliveClientMixin-mixin.html
publishedAt: 2026-07-19
---

```dart
class _FeedTabState extends State<FeedTab>
    with AutomaticKeepAliveClientMixin {
  @override
  bool get wantKeepAlive => true; // survive tab switch / scroll-off

  @override
  Widget build(BuildContext context) {
    super.build(context);         // required by the mixin
    return ListView(/* ... */);
  }
}
```

Lazy viewports — `TabBarView`, `PageView`, `ListView` — destroy children that scroll out of view, wiping their `State`: scroll position, form input, in-flight loads. The mixin with `wantKeepAlive => true` tells the viewport to retain this child.

Don't forget `super.build(context)` — omitting it silently breaks the mixin. Tradeoff: kept-alive children stay in memory, so keeping dozens defeats the purpose of a lazy list.
