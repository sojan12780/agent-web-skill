---
name: agent-ready-web
description: Make a web app usable by AI agents (agent experience, AX) - discoverable, readable, operable, trustworthy and payable - and prove it with a score. Use when building or reviewing a web app, landing page, API or SaaS product that AI agents (ChatGPT, Claude, browser agents, coding agents) should find, recommend, use or buy from; when asked to "make my site agent-ready", "improve AX / agent score", "add WebMCP", "add ai-catalog.json / llms.txt", "let agents book/pay/sign up", or "why can't agents use my site". Not for general SEO-only work or for building an AI agent itself.
---

# Agent-Ready Web

Most web apps are built for human eyes and mouse clicks. Agents fail on them: they get blocked, see empty
client-rendered pages, can't find the API, give up at login or checkout, then quietly recommend a competitor.
This skill turns a site into one agents can **find, understand, operate, trust and pay** - and proves the
change with a before/after score and a real agent journey.

Core idea: **agents treat a task as pass/fail.** Making search and seat selection work but not payment
means the agent still failed. Fix the whole journey, not one page.

## The five layers (check them in this order)

| Layer | Question the agent asks | Main fixes | Reference |
|---|---|---|---|
| 1. Discovery | Can I find and choose this product? | robots.txt by bot purpose, SEO, `/.well-known/ai-catalog.json`, ARD, links in `<head>` | `references/discovery.md` |
| 2. Access & understanding | Can I read it cheaply? | Server-side render, no bot walls, docs/API/MCP easy to reach, product skill | `references/discovery.md`, `references/product-skills.md` |
| 3. Usability | Can I actually do the task? | API + MCP server, WebMCP tools in the page, full journey works headless | `references/webmcp.md` |
| 4. Trust & identity | Who are you, who do you act for? | Web Bot Auth, OAuth-scoped delegation, auth.md, poppy.json, human approval UI | `references/trust-and-payments.md`, `references/mcp-apps.md` |
| 5. Payments | Can I pay without a human fighting a CAPTCHA? | x402 / MPP, UCP / ACP, AP2 mandates | `references/trust-and-payments.md` |

Read only the reference file the current step needs.

## Workflow: Measure -> Watch -> Fix -> Re-measure -> Gate

### 1. Measure (baseline)
Run Ora's free, MIT-licensed CLI (no account needed):
```bash
npx ax audit https://your-site.com          # 0-100 score + ranked fixes
npx ax audit https://your-site.com --json   # machine-readable for the loop
```
Record the baseline score and the top fixes. For a local dev server, expose it with a tunnel
(`--tunnel ora` or your own tunnel) - the audit must reach a public URL.
If `npx` cannot run, do the manual checklist below instead and say so.

### 2. Watch a real agent fail
A score is not proof. Pick 1-3 **real user intents** ("book a one-way flight under $400 with a carry-on",
"create an account and send an SMS") and watch an agent try them:
```bash
npx ax deep-journey https://your-site.com          # curated task via Ora
```
or run any browser/coding agent against the site yourself. Write down where it stalled (403, empty
page, 404 on a guessed URL, fell back to web search, stuck at login/CAPTCHA/checkout).

### 3. Fix - highest impact first
Usual order of payoff (the biggest jumps typically come from the first three):
1. **Stop blocking legitimate agents.** No blanket 403 for headless user agents; allow user-initiated
   and search bots in robots.txt and in WAF/bot-protection rules (see discovery.md).
2. **Server-side render** the content that matters (prices, product info, docs). An empty
   `<div id="root">` is an empty page to most agents.
3. **Ship a machine interface**: a documented API (OpenAPI) and/or an MCP server, and link to it.
4. Publish discovery files (`ai-catalog.json`, optional `ard.json`, `llms.txt` linked from docs).
5. Add **WebMCP tools** for in-page journeys (search, select, add to cart, checkout).
6. Write a **product skill** (SKILL.md) for workflows agents get wrong (fees, rules, approvals).
7. Add **human-in-the-loop** UI (MCP Apps) only at the moments a person must choose or approve.
8. Add agent **identity, delegation and payment** paths where the business needs them.

Work in small commits. After each batch, rescan. Coding agents rarely fix everything in one pass -
loop `audit -> fix -> audit` until the score stops climbing. **Stop and ask the user before merging to
main or deploying to production.**

### 4. Re-measure and prove it
- Rescan after deploy and report `baseline -> new score`.
- Re-run the **same** intents from step 2 and confirm the agent now completes them.
- Be honest about what code can't fix quickly: reputation, Wikipedia/press presence, search ranking,
  business decisions about payments. List these as follow-ups, not failures.

### 5. Gate it in CI so it stays fixed
Copy `templates/.github/workflows/agent-readiness.yml`. It fails the build when the score drops:
```bash
npx ax audit https://your-site.com --min-score 70   # exit 1 if below
```
Exit codes: 0 ok, 1 below min score, 2 usage error, 3 API unreachable/rate-limited (treat 3 as a
warning, not a failed deploy). Raise `--min-score` as the site improves.

## Manual checklist (when no audit tool is available)

Discovery
- [ ] `robots.txt` exists; user-initiated agents and search bots allowed; training bots a deliberate choice
- [ ] Not blocking headless requests at CDN/WAF level (`curl -A "ChatGPT-User" -I https://site` is not 403)
- [ ] `sitemap.xml` present; normal SEO basics (title, meta description, canonical)
- [ ] `/.well-known/ai-catalog.json` lists real, working resources (MCP, OpenAPI, docs) and is linked from `<head>`
- [ ] `llms.txt` (optional) is linked from the docs, not just dropped at the root

Access
- [ ] Key content is in the initial HTML (`curl https://site | grep "<price or product text>"`)
- [ ] Docs, pricing and API reference reachable in 1-2 links from the homepage
- [ ] Clean URLs; no important content only behind JS clicks, modals or infinite scroll

Usability
- [ ] Each core user journey can be completed via API, MCP or WebMCP tools - end to end
- [ ] Forms have labels, stable names, clear validation errors returned as text
- [ ] Errors are explicit (4xx with a message), not silent redirects to the homepage

Trust & payments
- [ ] Agent sign-up / sign-in path exists (OAuth with scopes; not "give the agent your password")
- [ ] Irreversible or costly actions require explicit human confirmation
- [ ] Server re-validates every agent action (prompt injection can fool even verified agents)
- [ ] Checkout doesn't depend on a CAPTCHA the agent cannot pass; a protocol path exists if needed

## Guardrails
- Never weaken real security to raise a score. Allowing agents != disabling auth, rate limits or fraud checks.
- Don't publish discovery entries for things that don't exist yet - a catalog is a contract.
- Payment and identity protocols change fast and several are drafts. Check current status
  (ax.guide is a maintained cheat-sheet) before implementing, and prefer the ones "in production"
  unless the user chooses otherwise.
- Ask before: merging to main, deploying, changing robots.txt/WAF rules in production, enabling real payments.

## Gotchas
- Allowing bots in robots.txt does nothing if Cloudflare/Vercel bot protection still returns 403 - check both.
- Agents check `llms.txt` far less than people assume; they read the homepage and docs first. Link it from the docs.
- Not every agent reads `/.well-known/`; also add `<link>` tags in `<head>` for discovery files.
- A WebMCP tool per button is too fine-grained. One tool per user goal ("search_flights", "select_seat").
- Base price shown to agents must make mandatory fees clear, or agents will quote wrong totals.
- Hosts that can't render rich UI (CLI agents) need a plain-text fallback for every MCP App view.

## Report format
End with:
```
Agent readiness: <before> -> <after>  (tool: ax audit, date)
Journeys: <intent> - before: FAIL at <step> / after: PASS
Changes: <bulleted list with files>
Not fixable in code now: <list>
Next: <1-3 highest-impact remaining items>
```

## Credits
Synthesised from the DeepLearning.AI short course "Adapting Web Applications for AI Agents"
(built with Ora, ora.ai) plus public specs (WebMCP, AI Catalog/ARD, MCP Apps, x402). The `ax` CLI is
Ora's open-source tool. This skill is an independent community summary, not an official course artifact.
