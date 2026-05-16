# Evilhead Skills

Agent skills for coding agents (Claude Code, Codex, Cursor, OpenCode, and [50+ others](https://github.com/vercel-labs/skills#supported-agents)). Each skill is a `SKILL.md` workflow your agent can load for a specific task.

## Install

List skills in this repo:

```bash
npx skills add theevilhead/skills --list
```

Install one skill:

```bash
npx skills add theevilhead/skills --skill generate-design-md-file
```

Install everything:

```bash
npx skills add theevilhead/skills --all
```

See the [skills CLI](https://github.com/vercel-labs/skills) for agents, global install (`-g`), and other options.

## Skills

| Skill | Description |
| ----- | ----------- |
| [generate-design-md-file](skills/generate-design-md-file/) | Create or update a repo-specific `DESIGN.md` (Google DESIGN.md spec: YAML tokens + markdown rationale). |

## Structure

```
skills/
  <skill-name>/
    SKILL.md      # Agent instructions (required)
    README.md     # Human docs (optional)
```

Skills follow the [Agent Skills specification](https://agentskills.io).

## Related

- [skills.sh](https://skills.sh) - skill directory
- [vercel-labs/skills](https://github.com/vercel-labs/skills) - install CLI
