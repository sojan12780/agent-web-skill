# Teaching agents your product with a skill

A skill is a folder with a `SKILL.md`: YAML front-matter (`name`, `description`) plus Markdown
instructions. It gives an agent **procedure**, not permissions - it can only use tools it already has.
Supported by most coding agents (Claude Code, Codex, Cursor, Copilot, Gemini CLI, ...).

## How agents load skills (why many skills are cheap)
1. At session start only `name` + `description` of each installed skill enter context (~50-100 tokens each).
2. When a request fits a description, the model decides to read the full SKILL.md (no keyword matching).
3. `references/` and `scripts/` files load only when a step points to them.

So the **description decides everything**: say what it does, when to use it, and when NOT to.

## Why a skill instead of...
- a longer system prompt - costs tokens on every request and can break tasks that already worked
- AGENTS.md / CLAUDE.md - good for rules that apply everywhere; a booking procedure applies to one task
- a new tool / MCP server - adds actions, not the know-how of using them correctly
- fine-tuning - slow, expensive, tied to one model; a skill is an editable text file that works across models

## Writing one for your product
1. **Pick the workflow** agents get wrong on your site: many rules, hidden fees, approvals, new features.
2. **Description**: when it applies and when it doesn't.
3. **Procedure**: numbered steps (gather constraints -> search -> compute all-in cost -> filter -> rank -> present a few options).
4. **Guardrails**: where the agent must stop and ask (before any hold, booking, payment; never silently drop a user constraint).
5. **Gotchas**: the specific mistakes (e.g. "base fare never includes the mandatory carry-on fee").
6. **Scripts** for anything deterministic - totals, ranking, date math. Don't make the model do arithmetic.
7. **Test with vs. without** the skill on the same model, tools and data. Keep a line only if the agent fails without it.
8. **Publish**: serve it at a stable URL on your site, list it in your ai-catalog.json and in a skills
   directory (e.g. skills.sh) so it installs with one command (`npx skills add <repo>`).

## Skeleton
```markdown
---
name: acme-booking
description: Book flights on Acme Air for a user. Use when the user wants to search, compare or book Acme flights. Not for general travel advice.
---
# Booking on Acme Air
## Procedure
1. Confirm origin, destination, dates, passengers, bags, budget.
2. Search with `search_flights`. 3. Compute all-in price with `scripts/total.py`.
4. Drop options over budget or with self-transfers. 5. Show the best 3 with all-in prices.
## Guardrails
- Ask before holding, booking or paying.
## Gotchas
- Base fare excludes the carry-on fee. Always add it.
```

Security note: skills can include scripts. Read a third-party skill before installing it.
