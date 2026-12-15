# Discovery & access: getting found, read and chosen

Agents ground their answers in live search and tool calls, not just training data. If they can't
reach you, they answer from other sources (often stale, often a competitor). When two products are
similar, agents tend to pick the one with the least friction: a clear API, an MCP server, readable docs.

## Four ways agents reach a product
1. A human browsing your UI (classic web)
2. A human's **browser agent** clicking through your UI on their behalf
3. A human's **assistant** calling your API or MCP server directly
4. A **personal agent talking to your own app agent** (A2A)

Be discoverable and usable on all four.

## Bot types and robots.txt
| Bot purpose | Examples (check vendor docs for current names) | Default |
|---|---|---|
| Training crawlers | GPTBot, ClaudeBot, Google-Extended, CCBot | Business decision - often blocked |
| Search / index bots | OAI-SearchBot, Claude-SearchBot, PerplexityBot, Bingbot | Usually allow |
| User-initiated agents (fetch because a user asked) | ChatGPT-User, Claude-User, Perplexity-User | **Allow** |

Blocking user-initiated agents doesn't stop the answer - it just makes the agent answer from somewhere else.

Template: `../templates/robots.txt`. Then also check your CDN/WAF:
```bash
for ua in "ChatGPT-User" "Claude-User" "OAI-SearchBot" "Mozilla/5.0 (headless)"; do
  printf "%-28s " "$ua"; curl -s -o /dev/null -w "%{http_code}\n" -A "$ua" https://your-site.com/
done
```
Anything other than 200/30x for allowed bots = blocked at the edge (Cloudflare bot fight mode, Vercel
firewall, etc.). Fix that rule, not just robots.txt.

## Server-side rendering
Many agents fetch raw HTML and never run JavaScript. If `curl https://your-site.com/product/123`
doesn't contain the product name and price, the agent sees nothing.
- Next.js / Nuxt / SvelteKit / Remix: render key pages on the server (SSR/SSG/ISR), not client-only.
- Plain React SPA: pre-render public pages, or add SSR for marketing, pricing, docs and product pages.
- Keep structured data (schema.org JSON-LD for Product, Offer, Organization, FAQ) - it is cheap and helps.

## Discovery files

### `/.well-known/ai-catalog.json` (AI Catalog, Linux Foundation working group) - the main one
One fetch tells an agent every agentic resource you offer: MCP servers, OpenAPI APIs, A2A agents,
skills, docs. Each entry has a URN identifier, display name, media type and either inline data or a URL.
Template: `../templates/ai-catalog.json` (illustrative - validate against the current spec:
`npx ai-catalog validate ./.well-known/ai-catalog.json`). Serve with `Content-Type: application/json`
over HTTPS, and only list resources that actually work.

### ARD - Agentic Resource Discovery
Builds on the catalog for registries/search. Key addition: **representative queries** - the plain
language tasks a resource solves ("text a customer", "book a flight"), so registries can match intent.
Publish alongside the catalog (`/.well-known/ard.json` per ax.guide; check current spec).

### Poppy / Personal Agent Protocol (`/.well-known/poppy.json`) - draft
Describes how an agent authenticates and acts for a user. See trust-and-payments.md.

### `llms.txt`
A Markdown overview of your product/docs for LLMs. Fine to have, but agents rarely look for it on
their own. **Link it from your docs** so agents that read docs find it.

### Linking
Not every agent checks `/.well-known/`. Also add to `<head>`:
```html
<link rel="alternate" type="application/json" href="/.well-known/ai-catalog.json" title="AI catalog">
<link rel="alternate" type="text/markdown" href="/llms.txt" title="LLM-readable overview">
```

### Generate drafts
```bash
npx ax generate-files your-site.com   # drafts ai-catalog.json, ard.json, poppy.json - you must review and serve them
```

## Directories and registries
- List your MCP server / connector / plugin in the registries agents use (MCP registry, ChatGPT apps,
  Claude connectors, skills directories). Per-platform listings don't scale, but they still matter today.
- ARD registries (e.g. Ora Directory) rank resources by agent-readiness and support free-text search.

## Keep classic SEO
Many agents ground through Bing/Brave/Google results. Normal SEO (titles, descriptions, sitemap,
fast pages, links) is still the first gate for discovery.
