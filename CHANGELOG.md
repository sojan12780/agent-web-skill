# Changelog

## Unreleased

## 2.0.2

- **Security:** CI template sets `permissions: {}` so the third-party `ax` package gets no GitHub
  token rights.
- **Security:** localhost tunnel step warns that it makes the dev server public; ask first and close it after.
- Bug report form reminds people to remove API keys and private data (issues are public).

## 2.0.1

- **Fix:** robots.txt template let named AI bots crawl `/admin/` and `/api/internal/` (named groups
  ignore `*`). Private paths are now repeated in every group.
- **Fix:** re-measure step now uses `--force` (audits are cached 6h, 6 forced rescans a day) and
  notes the audit only sees deployed changes.
- **Fix:** replaced deprecated `ax deep-journey`; custom tasks now run with a browser agent
  (`ax journey` only runs Ora's preset tasks).
- Localhost audits: `--tunnel-cmd` (no account) or `--tunnel ora` (needs `ax login`).
- Pinned `ax@0.21.0` in the skill and the CI template.
- `generate-files`: preview with `--json`, write with `--out`; warns it edits robots.txt.
- Spoofed-user-agent curl check is labelled a smoke test, not proof.
- `ai-catalog` npm validator labelled third-party.
- WebMCP: declarative form API, `consequentialHint` / `untrustedContentHint`, testing flag,
  `allow="tools"` for iframes; `execute` returns the value directly.
- Task selection moved into the first grilling round (step 2).

## 2.0.0

- **Renamed** repo, plugin and skill from `agent-ready-web` to `agent-web`. The command is now
  `/agent-web`. Old GitHub URLs redirect; reinstall the plugin under the new name.

## 1.1.0

- Business decisions are asked in grilling rounds: numbered questions, each with a recommended answer
  that "yes" accepts.
- Added a **Decide** step to the loop, between watching the agent fail and fixing.
- README restructured: install per agent, "Why this skill exists", reference list.
- Added CONTRIBUTING, CHANGELOG and issue templates.
- Plugin manifest now lists homepage, repository and skills.

## 1.0.0

- Initial release: the measure → watch → fix → re-measure → gate loop, six references and three
  templates.
