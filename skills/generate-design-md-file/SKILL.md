---
name: generate-design-md-file
description: >-
  Create or update a repo-specific DESIGN.md per google-labs-code/design.md
  (YAML tokens + markdown rationale). Use when the user asks to generate,
  create, update, or improve design.md / DESIGN.md for a site or app.
---

# Generate DESIGN.md

## Constraints

- **Spec only:** Follow <https://github.com/google-labs-code/design.md> — no extra sections or fields.
- **Repo-specific:** Derive tokens and prose from this codebase; do not invent brand facts unless clearly implied.
- **Prefer evidence:** Document existing patterns; if inconsistent, propose one coherent direction and note assumptions.

## Workflow

1. **Scan repo** (as available):
   - `README.md`, `package.json`
   - Routes: `app/`, `pages/`, `src/routes/`
   - UI: `components/`, styling (`globals.css`, `tailwind.config.*`, `theme.*`, `tokens.*`)
   - Assets: logos, screenshots, public/
   - Any other relevant files or folders that are relevant to the design of the project.
2. **Infer:** product type, users, main flows, visual language, design system maturity, stack constraints.
3. **Write/update** `DESIGN.md` at repo root (or user path): YAML front matter (tokens) + `##` sections in spec order.
4. **Validate:** `npx @google/design.md lint DESIGN.md` — fix until `errors` is 0; address warnings when practical.
5. **If spec unclear:** `npx @google/design.md spec` (optional `--rules`).

## Output

Valid `DESIGN.md`: machine-readable tokens in front matter; human rationale in body. Section order per spec (Overview → ... → Do's and Don'ts).

## Do not

- Generic design essays unrelated to this repo.
- Fabricate colors, fonts, or brand story without repo evidence.
- Do not use emdashes anywhere in the file. Use hyphens instead
