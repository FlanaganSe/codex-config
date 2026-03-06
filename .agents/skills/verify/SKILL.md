---
name: verify
description: Explicit: run scoped verification checks without fixing failures.
---
Read verification scope from the user context or `.plans/plan.md`.

If the `verifier` role is configured and multi-agent is enabled, delegate to it. Otherwise run checks directly.

Process:
1. Run each listed check.
2. If all pass, report one concise line per check.
3. If any fail, report the exact failing check and relevant error lines.

Rules:
- Do not fix failures.
- Do not run unrelated commands.
