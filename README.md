# PR #4008 terminal evidence

Captured with the built e2e CLI before and after the fix for #4006.

The top 200 pixels have been removed from every video frame to hide local user and workspace paths. The images are frames extracted from those cropped videos. Diagnostic text below that region is unchanged. Leading blank footage has been trimmed, and the final frame is held for five extra seconds for readability; this does not represent the test execution time. The videos have no audio and their original metadata has been removed.

Both runs intentionally refuse a localhost connection and exit with a failed test. Before: the error message is blank. After: the individual connection-refusal errors are shown.

Base: e76621d8b9f7e02dc7197e9a11de07e6a51e177d
Fix: c01d899be305e967ab57ea80d03bc6a7f9a07b2a
