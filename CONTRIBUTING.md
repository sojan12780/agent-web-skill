# Contributing

Thanks for helping. Agent standards move fast, so corrections are the most valuable PRs.

## Good PRs

- **A standard changed.** A bot was renamed, a spec moved, or a protocol shipped or died. Link the
  primary source (vendor docs, spec, RFC) in the PR description.
- **The skill got something wrong on a real site.** Describe the site type, what the agent did, and
  what it should have done.
- **A new fix that moves real agents.** Show a before/after: an `ax audit` score or a task that went
  from FAIL to PASS.

## House rules

1. **Keep `SKILL.md` short.** It loads every time the skill runs. Details go in `references/`, which
   load only for the step that needs them.
2. **One reference per step.** If a reference grows past ~100 lines, split it.
3. **Facts need sources.** Claims about bot names, specs or protocols need a link to a primary source.
4. **Facts vs decisions.** The skill looks up facts itself and only asks the user about business
   decisions, in grilling rounds with a recommended answer. Keep it that way.
5. **No security trade-offs for score.** Never suggest weakening real security to raise a number.
6. **Plain Markdown, any agent.** No vendor-specific syntax in `SKILL.md` or the references.

## Testing a change locally

```bash
# Claude Code: install from your local checkout
claude plugin marketplace add ./
claude plugin install agent-ready-web@agent-ready-web
```

Then run `/agent-ready-web <a site you own>` and check the final report.

Add a line to [CHANGELOG.md](./CHANGELOG.md) under **Unreleased**.
