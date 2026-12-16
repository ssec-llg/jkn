---
'@ssecd/jkn': patch
---

Fix async config function being called multiple times when `send()`/`getConfig()` are called concurrently before the first config load finishes. The in-flight load is now cached and shared, matching the documented "only called once" behavior; a failed load can still be retried, and `invalidateConfig()` re-reads as before.
