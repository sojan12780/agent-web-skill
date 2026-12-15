# WebMCP: give agents tools instead of clicks

WebMCP lets a web page register **tools** (name, description, JSON-Schema input, JS `execute`
function) that an in-browser agent can call directly. MCP wraps your server; WebMCP wraps your
**front end**. The tool runs through the same code paths a human uses (your existing fetch calls,
form submits, state store), so no new backend is needed.

Without it, agents screenshot, scrape the DOM and click - slow, expensive and brittle. Ora's
benchmarks reported roughly half the time and a large cut in cost per journey with WebMCP tools.

Status: early, browser support still evolving (Chrome ships it behind its WebMCP rollout; DevTools
has a WebMCP panel listing registered tools). Feature-detect and check the current Chrome docs
(developer.chrome.com/docs/ai/webmcp) before relying on exact API shapes.

## Imperative API (current Chrome shape)
```js
if ("modelContext" in document) {
  const controller = new AbortController();

  await document.modelContext.registerTool({
    name: "search_flights",
    description: "Search one-way or return flights. Returns options with all-in price including mandatory fees.",
    inputSchema: {
      type: "object",
      properties: {
        from: { type: "string", description: "IATA code, e.g. ICN" },
        to:   { type: "string", description: "IATA code, e.g. NRT" },
        date: { type: "string", format: "date" },
        passengers: { type: "integer", minimum: 1, maximum: 9 }
      },
      required: ["from", "to", "date"]
    },
    annotations: { readOnlyHint: true },
    async execute({ from, to, date, passengers = 1 }, { signal } = {}) {
      const results = await flightService.search({ from, to, date, passengers, signal }); // reuse existing app logic
      ui.showResults(results);               // keep the visible UI in sync
      return JSON.stringify(results);
    }
  }, { signal: controller.signal });          // controller.abort() unregisters (e.g. on route change)
}
```
In SPAs, register tools per route/state and unregister when they no longer apply.

## Design principles
1. **Verb-based, specific names**: `search_flights`, `select_seat`, `add_passenger`, `start_checkout`.
2. **Precise input schemas**: types, enums, formats, required fields, descriptions with examples.
3. **Right granularity**: one tool per user goal, not per button or field.
4. **Security**: mark read-only tools (`readOnlyHint`), flag untrusted user-generated content in
   results so the agent doesn't treat it as instructions, and keep server-side validation.
   Destructive or paying actions still need human confirmation.
5. **Shared experience**: update the visible page as the tool runs, so a human can see progress and take over.

## Building it with a coding agent
- Ask the agent to: inventory the core journeys, wrap **existing** handlers (don't duplicate logic),
  register tools per route, then open the page and verify each tool in the DevTools WebMCP panel.
- Audit: `npx ax webmcp-audit https://your-site.com` (runs checks in a local headless Chrome).
- Final test: a fresh agent session must complete the full journey using only the tools.
