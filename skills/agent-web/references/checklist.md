# Manual agent-readiness checklist

Use when `npx ax audit` can't run (offline, private network, CI without npm). Check each item with curl or a browser.


Discovery
*Last checked: 2026-12.*

- [ ] `robots.txt` exists; user-initiated agents and search bots allowed; training bots a deliberate choice
- [ ] Every named `User-agent` group repeats the private-path `Disallow` lines (named groups ignore `*`)
- [ ] Not blocking real agents at CDN/WAF level: check the WAF's bot settings, not only
      `curl -A "ChatGPT-User" -I https://site` (a spoofed UA is a smoke test - WAFs verify real bots by IP/signature)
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

