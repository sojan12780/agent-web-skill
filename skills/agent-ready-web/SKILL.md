---
name: agent-ready-web
description: Make a website or web app usable by AI agents, then prove it with a before/after score and a real agent run. Use when the user says "make it agent-ready", "agent-ready my site", "improve my AX / agent score", "why can't ChatGPT/Claude use my site", or asks to add robots.txt rules for AI bots, ai-catalog.json, llms.txt, WebMCP tools, MCP Apps, or agent login/payments. Not for building an AI agent itself.
---

Agents treat a task as pass/fail. If they can search the site but can't check out, they failed - and
next time they recommend someone else. Make the **whole journey** work for agents, and prove it.

## The loop

1. **Measure.** Run `npx ax audit <url>` (free, no account). Note the score and top fixes.
   For localhost, add `--tunnel ora`. If it can't run, use `references/checklist.md`.
2. **Watch.** Get 1-3 real tasks from the user ("book a flight under $400"). Run an agent on them
   (`npx ax deep-journey <url>` or any browser agent). Note exactly where it stalls.
3. **Decide.** Grill the user on the business decisions the fixes depend on (see below).
4. **Fix, biggest win first.**
   1. Stop blocking real agents (robots.txt **and** CDN/WAF rules)
   2. Server-render key content (prices, products, docs)
   3. Offer a machine interface: documented API and/or MCP server
   4. Publish `/.well-known/ai-catalog.json`, link it in `<head>`; link `llms.txt` from docs
   5. Add WebMCP tools for in-page journeys
   6. Write a product skill for workflows agents get wrong (fees, rules)
   7. Human-approval UI only where a person must decide (MCP Apps)
   8. Agent sign-in and payments if the business needs them
5. **Re-measure.** Rescan after each batch; loop until the score stops rising. Re-run the same tasks.
6. **Gate.** Copy `templates/.github/workflows/agent-readiness.yml` so CI fails if the score drops.

Read the reference for the step you're on: `references/discovery.md` (fixes 1-4),
`references/webmcp.md` (5), `references/product-skills.md` (6), `references/mcp-apps.md` (7),
`references/trust-and-payments.md` (8).

## Grilling the user

Facts are your job: if the code, the site or a command can answer it, look it up. **Decisions** are
the user's: block AI training bots? allow agent sign-up? which payment protocol? which tasks matter?

Ask decisions in **rounds**. A round is every decision you can ask now without guessing an answer you
haven't heard yet. Number each question and give your recommended answer, worded so "yes" accepts it:

```
❓ **Q1** - **<title>**: <question, with the options and what each one costs>

➡️ <your recommended answer>

---

❓ **Q2** - ...
```

Wait for the answers, then ask the next round. Stop when nothing the fixes depend on is left assumed.

## Rules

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
