# Project Name

One-line description.

## Default
- Implement directly unless the task is ambiguous, high-risk, cross-cutting, or the user asks for planning.
- Use `$prd/$research/$plan/$milestone/$verify/$review` only when that extra structure is useful.
- Put subsystem-specific guidance in nested `AGENTS.md` files near the code.

## Commands
```bash
pnpm dev              # Local dev
pnpm test             # Unit tests
pnpm ci               # Full CI: typecheck, lint, test
```

## Docs
- Rules: `.agents/rules/immutable.md`, `.agents/rules/conventions.md`, `.agents/rules/stack.md`
- Architecture: `docs/architecture.md`
- Decisions: `docs/decisions.md`
- References: `docs/`, `.claude/`, `.plans/`
- Placeholder or template markdown is non-authoritative.

## Constraints
- Respect `.codex/rules/*.rules` for out-of-sandbox execution.
- Do not read `.env*` or `**/secrets/**` unless asked.
- Treat `.agents/` and `.codex/` as config, not source.
- Write workflow artifacts to `.plans/`.
- Ask if a plan step is ambiguous.
- Stop after 3 failed fix attempts on tests or typechecks and report what you tried.

## OpenAI
- For OpenAI API, Codex, or Apps SDK work, use the OpenAI Docs MCP server first.
