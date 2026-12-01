---
'@mastra/evals': patch
---

Fail invalid vitest matcher input regardless of negation. The matchers now throw on a non-`RunEvalsResult` value (with an await hint when it is a promise), on an unknown scorer name, and when no gates or thresholds were configured, instead of returning `pass: false` that `.not` inverted into a silent pass. Scorer ids containing dots now resolve as exact keys before falling back to dot paths.

Fixes #32170.
