---
name: milestone
description: Explicit: execute an approved plan in small milestones.
---
Read `.plans/plan.md`.

Split the work into milestones that are independently verifiable, committable, and small.
Update `.plans/plan.md` with a `## Milestones` section, then begin M1.

After each milestone:
1. Check off completed steps in `.plans/plan.md`.
2. Run verification commands.
3. Use `verifier` for pass/fail if configured.
4. Use `reviewer` for bug-focused review if configured.
5. Fix must-fix review issues before continuing.
6. Commit only if the user asked for commits.
