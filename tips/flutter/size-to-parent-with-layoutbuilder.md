---
title: Branch on parent constraints with LayoutBuilder, not the screen size
stack: flutter
tags:
  - responsive
  - layout
  - layoutbuilder
language: dart
file: lib/widgets/responsive_pane.dart
author:
  github: Ahmed-Ibrahim-a-a
  name: Ahmed Ibrahim
source: https://api.flutter.dev/flutter/widgets/LayoutBuilder-class.html
publishedAt: 2026-07-19
---

```dart
LayoutBuilder(
  builder: (context, constraints) => constraints.maxWidth > 600
      ? const TwoPaneLayout()     // wide slot
      : const SinglePaneLayout(), // narrow slot
);
```

`MediaQuery` reports the whole *screen*, but a widget usually cares about the space *it* was actually handed — inside a `Row`, a card, or a split view. `LayoutBuilder` gives you the parent's `constraints` at build time, so you branch on real available width, not device width.

This is what makes a component responsive anywhere it's dropped, not just at the page root. Tradeoff: it rebuilds when constraints change, and you can't use the constraints to size something that would itself alter those constraints — that's a circular layout error.
