# Agent-Ready Web

[![skills.sh](https://skills.sh/b/sojan12780/agent-ready-web-skill)](https://skills.sh/sojan12780/agent-ready-web-skill)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)

**Make your web app usable by AI agents - and prove it.**

AI agents (ChatGPT, Claude, Perplexity, browser agents, coding agents) now visit websites on behalf of
people. Most sites block them, serve them an empty JavaScript shell, or lose them at login and
checkout. The agent gives up and recommends someone else.

This skill teaches your coding agent to fix that in one loop:

> **Measure → Watch an agent fail → Decide → Fix → Re-measure → Lock it in CI**

It's small, plain Markdown, works with any model, and is free for anyone to use, fork and adapt.

## Installation (30-second setup)

Pick one install per agent. Installing it two ways gives you the skill twice.

<details>
<summary><strong>Claude Code</strong></summary>

```bash
claude plugin marketplace add sojan12780/agent-ready-web-skill
claude plugin install agent-ready-web@agent-ready-web
```

Update with `claude plugin marketplace update agent-ready-web`.

</details>

<details>
<summary><strong>Codex</strong></summary>

```bash
codex plugin marketplace add sojan12780/agent-ready-web-skill
codex plugin add agent-ready-web@agent-ready-web
```

</details>

<details>
<summary><strong>GitHub Copilot</strong> (CLI)</summary>

```bash
copilot plugin marketplace add sojan12780/agent-ready-web-skill
copilot plugin install agent-ready-web@agent-ready-web
```

</details>

<details>
<summary><strong>Gemini CLI</strong></summary>

```bash
gemini skills install https://github.com/sojan12780/agent-ready-web-skill.git --path skills/agent-ready-web
```

Re-run to update.

</details>

<details>
<summary><strong>Cursor, Windsurf, OpenCode, Amp and other agents</strong></summary>

```bash
npx skills@latest add sojan12780/agent-ready-web-skill        # add -a <agent> to skip the prompt
```

Update with `npx skills@latest update`.

</details>

<details>
<summary><strong>Claude.ai / Claude desktop app</strong></summary>

Download this repo as a ZIP, zip the `skills/agent-ready-web/` folder on its own, and upload it under
**Settings → Capabilities → Skills**.

</details>

<details>
<summary><strong>Anything else</strong></summary>

Copy `skills/agent-ready-web/` into your agent's skills folder. It's plain Markdown.

</details>

## Usage

Open your web app's repo and say:

```
/agent-ready-web https://my-site.com
```

or just *"make my site agent-ready"*, *"why can't ChatGPT book on my site?"*, *"add WebMCP tools to
checkout"*.

When a business decision comes up, it grills you in rounds, grill-me style. Every question comes with
a recommended answer, so you can just say "yes":

```
❓ Q1 - Block AI training crawlers?: GPTBot, ClaudeBot and CCBot train models on your content.
Blocking them doesn't affect search or user-initiated agents like ChatGPT-User.

➡️ Yes - block training crawlers, allow search and user-initiated agents.

---

❓ Q2 - Which task should an agent be able to finish end to end?: ...
```

You finish with a report like this *(example output)*:

```
Agent readiness: 11 -> 84
Tasks: "book a one-way flight" - before: FAIL at 403 / after: PASS
Changed: robots.txt, next.config.js, app/api/..., public/.well-known/ai-catalog.json
Can't fix in code yet: search ranking, press coverage
Next: add WebMCP tools for seat selection
```

## Why this skill exists

Agents treat every task as pass/fail. Being 80% usable is the same as being unusable. These are the
failure modes I kept seeing, and what the skill does about each.

### #1: The agent can't get in

**The Problem**: `robots.txt` blocks every AI bot, or the CDN/WAF (Cloudflare bot fight mode, Vercel
firewall) returns 403 to anything headless. Blocking user-initiated agents doesn't stop the answer.
The agent just answers from somewhere else, often a competitor.

**The Fix**: Rules for each bot type (training vs search vs user-initiated), plus a `curl` check
against the edge, not just `robots.txt`. See [discovery.md](./skills/agent-ready-web/references/discovery.md).

### #2: The agent sees an empty page

**The Problem**: Prices, products and docs only appear after JavaScript runs. Many agents read the raw
HTML.

**The Fix**: Server-render the content that matters, publish `/.well-known/ai-catalog.json` and link
`llms.txt` from your docs, so agents can find your API, MCP server and docs.

### #3: The agent can read, but can't *do*

**The Problem**: The agent finds the product but stalls at a date picker, a modal or a multi-step form.

**The Fix**: Give it a machine interface: a documented API, an MCP server, or
[WebMCP](./skills/agent-ready-web/references/webmcp.md) tools on the page itself. Where your business
has rules agents get wrong (fees, eligibility), write a
[product skill](./skills/agent-ready-web/references/product-skills.md).

### #4: The agent can't log in, get approval, or pay

**The Problem**: "Give the agent your password" isn't a login strategy, and CAPTCHAs end every checkout.

**The Fix**: OAuth with scopes, human approval where a person must decide
([MCP Apps](./skills/agent-ready-web/references/mcp-apps.md)), and an agent payment protocol only if
the business needs one. See [trust-and-payments.md](./skills/agent-ready-web/references/trust-and-payments.md).

### #5: It worked last month

**The Problem**: A redesign or a new WAF rule quietly breaks agents, and nobody notices.

**The Fix**: A [CI gate](./skills/agent-ready-web/templates/.github/workflows/agent-readiness.yml)
that fails the build when the agent-readiness score drops.

## Reference

The `SKILL.md` is short. The details live in `references/` and load only for the step the agent is
on, so having the skill installed costs almost nothing until you use it.

**Skill**

- **[agent-ready-web](./skills/agent-ready-web/SKILL.md)**: The loop. Measure, watch an agent fail,
  grill you on the business decisions, fix the biggest win first, re-measure, gate in CI.

**References** (loaded on demand)

- **[discovery.md](./skills/agent-ready-web/references/discovery.md)**: Bot types, `robots.txt`,
  CDN/WAF checks, server rendering, `ai-catalog.json`, `llms.txt`.
- **[webmcp.md](./skills/agent-ready-web/references/webmcp.md)**: Exposing in-page actions as tools
  for browser agents.
- **[product-skills.md](./skills/agent-ready-web/references/product-skills.md)**: Shipping a skill
  that teaches agents your product's rules.
- **[mcp-apps.md](./skills/agent-ready-web/references/mcp-apps.md)**: Human-approval UI inside the
  agent conversation.
- **[trust-and-payments.md](./skills/agent-ready-web/references/trust-and-payments.md)**: Agent
  sign-in, Web Bot Auth, and payment protocols (x402, ACP/UCP, AP2).
- **[checklist.md](./skills/agent-ready-web/references/checklist.md)**: Manual checklist for when
  the scanner can't run.

**Templates**

- **[robots.txt](./skills/agent-ready-web/templates/robots.txt)**: Starter rules for each bot type.
- **[ai-catalog.json](./skills/agent-ready-web/templates/ai-catalog.json)**: Starter discovery file.
- **[agent-readiness.yml](./skills/agent-ready-web/templates/.github/workflows/agent-readiness.yml)**:
  GitHub Actions gate.

Scoring uses the free, MIT-licensed [`ax`](https://www.npmjs.com/package/ax) CLI from Ora. It needs
no account or API key.

## Contributing

Agent standards change fast, and PRs are welcome. See [CONTRIBUTING.md](./CONTRIBUTING.md). The short
version: keep `SKILL.md` short, put details in `references/`, and cite a primary source for any claim
about a standard.

## Credits

- Based on what I learned in the DeepLearning.AI short course
  [Adapting Web Applications for AI Agents](https://www.deeplearning.ai/courses/adapting-web-applications-for-ai-agents/)
  (made with [Ora](https://ora.ai)). Take it. The demos are worth it.
- Format and grilling style inspired by Matt Pocock's [skills](https://github.com/mattpocock/skills)
  (`grill-me`).
- An independent community project, written in my own words. Not affiliated with DeepLearning.AI, Ora
  or Matt Pocock. Contains no course videos, transcripts or lab code.

## License

[MIT](./LICENSE). Free for everyone, including commercial use.
