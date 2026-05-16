# generate-design-md-file

Agent skill for coding agents (Claude Code, Codex, Cursor, OpenCode, and [50+ others](https://github.com/vercel-labs/skills#supported-agents)) that creates or updates a **repo-specific** [`DESIGN.md`](https://github.com/google-labs-code/design.md): YAML design tokens for machines, markdown rationale for humans and agents.

## What it does

When you ask to generate, create, or update a design system doc, the agent will:

1. Inspect your repo (README, package.json, routes, components, styling, assets)
2. Infer product context and existing visual patterns
3. Write `DESIGN.md` following the [Google DESIGN.md spec](https://github.com/google-labs-code/design.md)
4. Validate with `npx @google/design.md lint DESIGN.md` until there are no errors

Output is grounded in your codebase, not generic design advice.

## Install

```bash
npx skills add theevilhead/skills --skill generate-design-md-file
```

The CLI detects installed agents and installs to each agent's skills directory (project or global). Examples:

```bash
# Specific agents
npx skills add theevilhead/skills --skill generate-design-md-file -a claude-code -a codex -a cursor

# Global (all your projects)
npx skills add theevilhead/skills --skill generate-design-md-file -g -y
```

**Manual install:** copy this folder into your agent's skills path (e.g. `.claude/skills/`, `.agents/skills/`, `~/.codex/skills/`). See [supported agents](https://github.com/vercel-labs/skills#supported-agents) for paths.

## Usage

Invoke the skill in your agent (slash command, `@skill`, or however your tool exposes skills), or ask in natural language:

- "Generate a DESIGN.md for this repo"
- "Update design.md from our Tailwind theme and components"
- "Create a design system doc for AI agents working on this app"

The agent loads `SKILL.md` for the workflow and constraints.

## What you get

A `DESIGN.md` at the repo root (or a path you specify) with:

- **Front matter** - colors, typography, spacing, rounded corners, component tokens
- **Body sections** - Overview, Colors, Typography, Layout, and other spec-ordered sections with implementation guidance

## Validate locally

```bash
npx @google/design.md lint DESIGN.md
```

Fix errors before committing. Warnings (contrast, orphaned tokens, section order) are worth addressing when practical.

Other useful commands:

```bash
npx @google/design.md spec          # full format spec
npx @google/design.md spec --rules  # lint rules reference
npx @google/design.md diff DESIGN.md DESIGN-v2.md
```

## Related

- [DESIGN.md specification](https://github.com/google-labs-code/design.md)
- [@google/design.md on npm](https://www.npmjs.com/package/@google/design.md)
- [Agent Skills spec](https://agentskills.io)
- [skills CLI](https://github.com/vercel-labs/skills)
