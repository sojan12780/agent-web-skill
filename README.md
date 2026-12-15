# /agent-ready-web

**Make your web app usable by AI agents - and prove it.**

AI agents (ChatGPT, Claude, Perplexity, browser and coding agents) now visit websites for people.
Most sites block them, show them an empty JavaScript page, or lose them at login and checkout.
The agent gives up and recommends someone else.

This free skill teaches your coding agent to fix that in one loop:

> **Measure -> Watch an agent fail -> Fix -> Re-measure -> Lock it in CI**

## Install (pick your agent)

**Claude Code**
```bash
claude plugin marketplace add sojan12780/agent-ready-web-skill
claude plugin install agent-ready-web@agent-ready-web
```

**Cursor, Codex, Copilot, Windsurf, Gemini CLI, OpenCode and 40+ more**
```bash
npx skills@latest add sojan12780/agent-ready-web-skill
```

**Claude.ai / Claude desktop app**
Download `agent-ready-web.skill` from [Releases](../../releases) and add it under Settings -> Skills.

**Any other agent**
Copy `skills/agent-ready-web/` into your agent's skills folder. It's plain Markdown.

## Use

Open your web app project and say:

```
/agent-ready-web https://my-site.com
```
or just: *"make my site agent-ready"*, *"why can't ChatGPT book on my site?"*, *"add WebMCP tools to checkout"*.

You get:
```
Agent readiness: 11 -> 84
Tasks: "book a one-way flight" - before: FAIL at 403 / after: PASS
Changed: robots.txt, next.config.js, app/api/..., public/.well-known/ai-catalog.json
Can't fix in code yet: search ranking, press coverage
Next: add WebMCP tools for seat selection
```
*(example output)*

When a business decision comes up (block AI training bots? which payment protocol?), it asks
**one question at a time with a recommended answer** - you can just say "yes".

## What it covers

| Layer | Agent's question | What the skill does |
|---|---|---|
| Discovery | Can I find you? | robots.txt by bot type, CDN/WAF check, `ai-catalog.json`, `llms.txt` |
| Access | Can I read you? | server-side rendering, docs and API easy to reach |
| Usability | Can I do the task? | API / MCP server, WebMCP page tools, product skills |
| Trust | Who are you, who do you act for? | OAuth scopes, Web Bot Auth, approvals (MCP Apps) |
| Payments | Can I pay? | x402, UCP/ACP, AP2 - only if you need them |

Scoring uses Ora's free, MIT-licensed [`ax`](https://www.npmjs.com/package/ax) CLI. No account or API key needed.

## Why a skill?
The SKILL.md is short. The details live in `references/` and load only for the step the agent is
on, so having it installed costs almost nothing until you use it.

```
skills/agent-ready-web/
  SKILL.md              the loop (short)
  references/           discovery, webmcp, mcp-apps, trust-and-payments, product-skills, checklist
  templates/            robots.txt, ai-catalog.json, CI workflow
```

## Credits
- Based on what I learned in the DeepLearning.AI short course
  [Adapting Web Applications for AI Agents](https://www.deeplearning.ai/courses/adapting-web-applications-for-ai-agents/)
  (made with [Ora](https://ora.ai)). Take it - the demos are worth it.
- Format inspired by Matt Pocock's [grill-me](https://github.com/mattpocock/skills) skill.
- Independent community project written in my own words. Not affiliated with DeepLearning.AI or Ora;
  contains no course videos, transcripts or lab code.
- Agent standards change fast. PRs welcome.

## License
MIT - free for everyone, including commercial use.
