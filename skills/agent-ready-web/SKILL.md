---
name: agent-ready-web
description: Make a website or web app usable by AI agents, then prove it with a before/after score and a real agent run. Use when the user says "make it agent-ready", "agent-ready my site", "improve my AX / agent score", "why can't ChatGPT/Claude use my site", or asks to add robots.txt rules for AI bots, ai-catalog.json, llms.txt, WebMCP tools, MCP Apps, or agent login/payments. Not for building an AI agent itself.
---

# Agent-Ready Web

Agents treat a task as pass/fail. If they can search your site but can't check out, they failed - and
next time they recommend someone else. Make the **whole journey** work for agents, and prove it.

## The loop

1. **Measure.** Run `npx ax audit <url>` (free, no account). Note the score and top fixes.
   For localhost, add `--tunnel ora`. If it can't run, use `references/checklist.md`.
2. **Watch.** Ask the user for 1-3 real tasks ("book a flight under $400"). Run an agent on them
   (`npx ax deep-journey <url>` or any browser agent). Note exactly where it stalls.
3. **Fix, biggest win first.**
   1. Stop blocking real agents (robots.txt **and** CDN/WAF rules)
   2. Server-render key content (prices, products, docs)
   3. Offer a machine interface: documented API and/or MCP server
   4. Publish `/.well-known/ai-catalog.json`, link it in `<head>`; link `llms.txt` from docs
   5. Add WebMCP tools for in-page journeys
   6. Write a product skill for workflows agents get wrong (fees, rules)
   7. Human-approval UI only where a person must decide (MCP Apps)
   8. Agent sign-in and payments if the business needs them
4. **Re-measure.** Rescan after each batch, loop until the score stops rising. Re-run the same tasks.
5. **Gate.** Add `templates/.github/workflows/agent-readiness.yml` so CI fails if the score drops.

Read the reference for the step you're on: `references/discovery.md` (1-4),
`references/product-skills.md` (6), `references/webmcp.md` (5), `references/mcp-apps.md` (7),
`references/trust-and-payments.md` (8).

## How to work with the user

- For business decisions (block training bots? which payment protocol? allow agent sign-up?) ask
  **one question at a time** and give your **recommended answer**, so they can just say "yes".
- If the code or site can answer a question, look it up instead of asking.
- Ask before merging to main, deploying, changing production bot/WAF rules, or enabling real payments.
- Never weaken real security to raise a score.

## Finish with

```
Agent readiness: <before> -> <after>
Tasks: <task> - before: FAIL at <step> / after: PASS
Changed: <files>
Can't fix in code yet: <reputation, search ranking, business decisions...>
Next: <top 1-3 items>
```
