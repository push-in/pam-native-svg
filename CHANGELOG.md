# Changelog

## Unreleased

### Security

- The native parsers (Android and iOS) stop a document whose `<use>` references expand past 50,000
  nodes, and follow `<use>` inside `clipPath` up to the same 8 levels as elsewhere. Before, about 80
  elements that reference each other expanded to 10^7 shapes (out of memory, or a parse that does not
  end), and a `<use>` cycle in a `clipPath` overflowed the stack. An app that shows SVG it does not
  control (`Svg::fromString()` with user content) could be made to crash every time it showed it.
  The document now renders nothing, like malformed markup.

### Documentation

- README: the PAM Native row of the requirements table says 1.53.1 to < 2.0.0, the range of
  `pam-native.plugin.json`. It said 1.0.0 to < 2.0.0, so a project on an older core read that the
  plugin was compatible and Composer and `pam` refused it (push-in/pam-team#147).

## 0.1.1 - 2026-11-17

- Android 7.0/7.1 support: the plugin declares minSdk 24 and every newer Android API it uses has a version check and fallback. Requires PAM Native 1.53.1 or later.

## 0.1.0 - 2026-10-14

- New package: native SVG for PAM Native through the `svg.view` host view.
- Typed builders: `Svg`, `Path` (all path commands incl. arcs), `Circle`, `Ellipse`, `Rect`, `Line`,
  `Polyline`, `Polygon`, `G`, `ClipPath`, `LinearGradient`, `RadialGradient`, `Stop`, `Transform`.
- `Svg::fromString()` / `Svg::fromFile()` with validation cached by content hash (bounded LRU) and
  `tint()`, `color()` (currentColor), `size()`, `fit()`.
- Native animations (`SvgAnimation`) of opacity, dash offset, trim start/end, rotation, scale,
  translation and stroke width; target changes continue from the on-screen value; repeat,
  reverse, delay, pivots and `onAnimationEnd`.
- `ProgressRing` (determinate and indeterminate) with a stable markup hash; `<SvgIcon>` and
  `<ProgressRing>` template tags.
- Android: dependency-free parser, retained Paths/Shaders/Matrices per document, process-wide
  document LRU trimmed on memory pressure, Choreographer frames only while visible, RenderNode
  layers for transform/opacity animations on API 29+.
- iOS: XMLParser-based core and a CAShapeLayer/CAGradientLayer tree animated by Core Animation
  (source included; validation checklist in `docs/ios-validation.md`).
- Tests: 12 PHP contracts, 25 JVM unit tests, emulator instrumentation (rendering, trim, dashes,
  gradients, tint, RenderNode layers, visibility-gated frames, events), iOS core harness.
