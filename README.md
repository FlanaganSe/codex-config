# codex-config

Reusable Codex boilerplate for March 2026-era Codex CLI and IDE workflows.

This template is intentionally Codex-native: thin root instructions, explicit workflow skills, OpenAI Docs MCP, and template files that stay non-authoritative until you fill them in.

## What this gives you

- A thin root `AGENTS.md` focused on commands, constraints, and documentation hotspots
- Explicit workflow skills for optional PRD/research/plan/milestone/verify/review flows
- Specialist agents for research, review, and verification
- Project-level Codex defaults for approvals, sandboxing, fallback instruction filenames, and multi-agent limits
- OpenAI Docs MCP wiring for current OpenAI/Codex/API questions

## Directory structure

```text
.codex/
├── config.toml                    # Team defaults: model, sandbox, agents, MCP
├── config.local.toml.example      # Personal override example
├── rules/
│   └── default.rules              # Command gating rules with inline tests
└── agents/
    ├── researcher.toml            # Research-focused role
    ├── reviewer.toml              # Fresh-context reviewer role
    └── verifier.toml              # Verification-only role
.agents/
├── skills/
│   ├── prd/
│   ├── research/
│   ├── plan/
│   ├── milestone/
│   ├── verify/
│   └── review/
├── rules/
│   ├── immutable.md               # Non-negotiable rules template
│   ├── conventions.md             # Code conventions template
│   └── stack.md                   # Stack template
.plans/
└── *.md                           # Ephemeral workflow artifacts
AGENTS.md                          # Root instructions auto-loaded by Codex
```

## Best-practice defaults in this version

- `gpt-5.3-codex` as the default coding model
- `personality = "pragmatic"` for concise coding-oriented interaction
- `project_doc_fallback_filenames = ["CLAUDE.md"]` for mixed-agent repos
- `agents.max_depth = 1` and `agents.max_threads = 4` to constrain multi-agent fan-out
- Repo workflow skills marked explicit-only
- Root `AGENTS.md` tells Codex to use OpenAI Docs MCP automatically for OpenAI-related work

## Setup in a new project

1. Copy `.codex/`, `.agents/`, and `AGENTS.md` into the target repo.
2. Replace the placeholder project name, description, commands, and real constraints in `AGENTS.md`.
3. Fill in `.agents/rules/immutable.md`, `.agents/rules/stack.md`, and any real conventions.
4. Add real architecture notes to `docs/architecture.md` and ADRs to `docs/decisions.md`.
5. Add these entries to `.gitignore`:
   ```gitignore
   .plans/*.md
   .codex/config.local.toml
   ```
6. Trust the project in Codex so `.codex/config.toml` is applied.
7. If you use subsystem-specific rules, place them in nested `AGENTS.md` files close to the relevant code instead of expanding the root file.

## Workflow philosophy

This boilerplate does not force every task through a PRD/research/plan pipeline.

Use the workflow skills only when they add value:
- ambiguous feature work
- cross-cutting or high-risk changes
- tasks that need explicit review checkpoints
- tasks where you want durable plan artifacts in `.plans/`

For straightforward coding work, modern Codex best practice is to implement directly and keep the instruction surface small.

## OpenAI Docs MCP

This template configures the public OpenAI Docs MCP server:
- `openaiDeveloperDocs` -> `https://developers.openai.com/mcp`

The root `AGENTS.md` instructs Codex to use the Docs MCP automatically for OpenAI-related questions. If you want an explicit docs-first command, install the curated `openai-docs` skill in user scope.

## Notes on `CLAUDE.md`, `.claude/`, and `docs/`

- `CLAUDE.md` is configured as a fallback instruction filename if `AGENTS.md` is absent.
- Nested `.claude/**/*.md` files are treated as supporting references, not auto-loaded instruction files.
- `docs/` and `.claude/` are still useful documentation hotspots; mention them in `AGENTS.md` and link them from skills when they are relevant.

## Personal overrides

Use `~/.codex/config.toml` or user profiles for personal defaults. Keep repo-local overrides uncommitted.
