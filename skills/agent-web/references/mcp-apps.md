# Human in the loop with MCP Apps

Agents mostly work headless. But some moments need a person: pick a seat, compare options visually,
approve a payment, confirm an irreversible change. **MCP Apps** (an MCP extension that grew out of
MCP-UI, adopted by Anthropic and OpenAI) lets your MCP server return an interactive, branded UI that
the host (Claude, ChatGPT, etc.) renders inside the chat. Build once, render in many hosts.

## How it works
1. User asks; agent calls your MCP tool (e.g. `find_seats`).
2. Server returns the tool result **plus a UI resource** (an HTML template, e.g. a seat map).
3. Host renders it in a **sandboxed iframe**, filled with the tool's data.
4. User interacts. Actions flow back **through the host and agent**, not straight to your app.
5. The view can call a server tool, send a follow-up message, or update model context. The agent can
   continue and the server may return a new view.

## Implementation guidance
- Identify the **exact moments** needing a human decision. Send UI only there; keep the rest headless.
- Design for a chat column (narrow, short, one clear action).
- **Always report the user's choice back** to the agent so later questions ("what's in my cart?") work.
- Provide a **text fallback** for hosts that can't render UI (CLI agents).
- Use the official SDK / `ext-apps` examples (github.com/modelcontextprotocol/ext-apps); check the
  current spec for the resource URI scheme and message API.
- If branding doesn't matter, return structured data and let the host render (generative UI: A2UI, AG-UI).

## Approval pattern for risky actions
```
agent -> prepare_booking(...)       server returns summary + approval view (total, fees, terms)
user  -> clicks Approve in the view
view  -> calls confirm_booking(token)  server re-validates price/limits, executes once (idempotent)
agent <- receives confirmation and tells the user
```
Never let the agent call the irreversible step without a fresh user approval token.
