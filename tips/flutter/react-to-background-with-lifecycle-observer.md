---
title: Pause work when the app backgrounds with a WidgetsBindingObserver
stack: flutter
tags:
  - lifecycle
  - performance
  - observer
language: dart
file: lib/widgets/video_player.dart
author:
  github: Ahmed-Ibrahim-a-a
  name: Ahmed Ibrahim
source: https://api.flutter.dev/flutter/widgets/WidgetsBindingObserver-mixin.html
publishedAt: 2026-07-19
---

```dart
class _PlayerState extends State<Player> with WidgetsBindingObserver {
  @override
  void initState() {
    super.initState();
    WidgetsBinding.instance.addObserver(this);
  }

  @override
  void dispose() {
    WidgetsBinding.instance.removeObserver(this);
    super.dispose();
  }

  @override
  void didChangeAppLifecycleState(AppLifecycleState state) {
    if (state == AppLifecycleState.paused) _video.pause();
  }
}
```

Widgets aren't told when the whole app goes to the background, so a playing video, camera feed, or location stream keeps running — draining battery and sometimes crashing on resume. A `WidgetsBindingObserver` delivers `didChangeAppLifecycleState`, where you pause on `paused` and resume on `resumed`.

Always `removeObserver` in `dispose`. Tradeoff: `paused` also fires on transient interruptions (a call, the app switcher); use `hidden`/`inactive` for finer control.
