---
name: research
description: Explicit: investigate code and official docs, then write .plans/research.md.
---
Read `.plans/prd.md` first.

If `.plans/research.md` already exists, preserve covered areas and fill only the gaps.

If the `researcher` role is configured and multi-agent is enabled, delegate to it. Otherwise perform the work directly.

Write `.plans/research.md` with:
1. Current state - cite `file:line`
2. Constraints
3. Options
4. Recommendation

Rules:
- No source edits.
- Cite code claims with `file:line`.
- Cite external references with URLs.
- Prefer official documentation when external research is required.
