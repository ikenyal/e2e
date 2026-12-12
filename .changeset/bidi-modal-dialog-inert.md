---
'@e2e-dev/bidi': patch
---

Fix `bidi()` node actions so controls behind an open modal `<dialog>` (including lower stacked modals) are treated as inert instead of accepting `selectOption()`, `setInputFiles()`, or failing `fill()` with a focus error.
