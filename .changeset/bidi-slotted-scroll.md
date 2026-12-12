---
'@e2e-dev/bidi': patch
---

Fix `viewportIntersection` (`toBeInViewport`), `scrollIntoView`, `scrollBy`, and `scrollTo` on `bidi()` targets to follow `assignedSlot` (and closed shadow slots) into Shadow DOM scroll containers.
