---
name: review
description: Explicit: run a fresh-context bug-focused review.
---
If the `reviewer` role is configured and multi-agent is enabled, delegate to it. Otherwise review directly.

Scope:
- If the user gave scope, use it.
- Otherwise review uncommitted changes via `git diff`.

Output:
- Must fix
- Should fix
- Looks good

Avoid style-only nits and refactors that do not fix a defect.
