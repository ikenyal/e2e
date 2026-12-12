---
'@e2e-dev/bidi': patch
---

Fix `hitTest` on `bidi()` targets to walk down from `document.elementFromPoint` through open and closed shadow roots so light-DOM overlays covering Shadow DOM controls are rejected on Firefox as well as Chromium.
