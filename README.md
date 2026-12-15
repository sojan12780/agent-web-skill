# agent-ready-web - an open Agent Skill for making web apps usable by AI agents

AI agents (ChatGPT, Claude, browser agents, coding agents) are becoming a big share of web users.
Most sites are built for humans, so agents get blocked, see empty pages, can't find the API, and give
up at login or checkout - then recommend a competitor.

This repo packages the **agent experience (AX)** playbook into a reusable
[Agent Skill](https://agentskills.io) so your coding agent applies it every time you build a web app:

**Measure -> Watch a real agent -> Fix -> Re-measure -> Gate in CI**

across five layers: **Discovery, Access, Usability, Trust, Payments.**

## What's inside
```
skills/agent-ready-web/
  SKILL.md                         workflow, checklist, guardrails, report format
  references/
    discovery.md                   robots.txt by bot type, SSR, ai-catalog.json, ARD, llms.txt
    product-skills.md              writing a SKILL.md for your own product
    webmcp.md                      exposing in-page tools with WebMCP
    trust-and-payments.md          Web Bot Auth, OAuth/Poppy, auth.md, x402, MPP, UCP/ACP, AP2
    mcp-apps.md                    human-in-the-loop UI with MCP Apps
  templates/
    robots.txt
    ai-catalog.json
    .github/workflows/agent-readiness.yml   CI score gate
```

## Install
**Any agent that supports skills (Claude Code, Codex, Cursor, Copilot, Gemini CLI, ...):**
```bash
npx skills add <your-github-user>/agent-ready-web-skill
```
**Claude Code, manually:**
```bash
git clone https://github.com/<your-github-user>/agent-ready-web-skill
cp -r agent-ready-web-skill/skills/agent-ready-web ~/.claude/skills/
```
**Claude.ai / Claude desktop:** zip the `skills/agent-ready-web` folder and upload it under Skills.

## Use
Just ask your agent, e.g.:
- "Make my site agent-ready and show me the before/after score."
- "Add WebMCP tools for the checkout flow."
- "Why can't ChatGPT book on our site?"

The skill uses Ora's open-source, MIT-licensed [`ax` CLI](https://www.npmjs.com/package/ax)
(`npx ax audit <url>`) for scoring when available, and falls back to a manual checklist.

## Credits & disclaimer
- Built from my notes on the DeepLearning.AI short course
  [Adapting Web Applications for AI Agents](https://www.deeplearning.ai/courses/adapting-web-applications-for-ai-agents/),
  created with [Ora](https://ora.ai). Take the course - it has demos and labs this summary can't replace.
- Protocol details checked against public specs: Chrome WebMCP docs, AI Catalog / ARD (Linux Foundation),
  MCP Apps, x402, and [ax.guide](https://ax.guide).
- This is an independent community resource written in my own words. It is not affiliated with or
  endorsed by DeepLearning.AI or Ora and contains no course videos, transcripts or lab code.
- Agent standards move fast; several here are drafts. PRs to keep it current are welcome.

## License
MIT - see [LICENSE](LICENSE).
