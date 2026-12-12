---
'@e2e-dev/bidi': patch
---

Fix `dragTo` and `swipeTo` on `bidi()` targets so pointer-driven cards containing default-draggable `<a>` or `<img>` elements fall back to pointer drag when no HTML5 drop target accepts the drop.
