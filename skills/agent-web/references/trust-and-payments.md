# Trust, identity, delegation and payments

Agents usually fail at the last step: sign-in or checkout. CAPTCHAs block honest agents and don't stop
determined bots. A site needs three answers:
1. **Which agent is this?** (identity)
2. **Who is it acting for, and with what permission?** (delegation)
3. **How does it pay, and is it allowed to?** (payment + mandate)

Standards here change monthly and several are drafts. Check status before building (ax.guide keeps
a maintained table: In production / Early use / Draft).

## Decision guide
| Need | Use | Status (late 2026, verify) |
|---|---|---|
| Know which bot is calling, block unverified ones | **Web Bot Auth** - requests signed per HTTP Message Signatures (RFC 9421), agent publishes keys on its domain; supported by Cloudflare, Vercel; card-network agent IDs build on it | In production |
| Let an agent sign up a new user | **auth.md** at `yourapp.com/auth.md` (WorkOS-originated) | Early |
| Agent acts for an existing customer with scoped rights | **OAuth** with fine-grained scopes; **Poppy / Personal Agent Protocol** (`/.well-known/poppy.json`) extends it with signed calls, guest-to-account sessions, one-time approvals | OAuth: production; Poppy: early |
| Pay-per-request API / data | **x402** (HTTP 402 -> pay, typically USDC -> retry with proof) | In production |
| Pay-as-you-go sessions, cards or crypto | **MPP** (Stripe + Tempo), builds on 402 | Early |
| Product catalog + checkout in agents | **UCP** (Google + Shopify, `/.well-known/ucp`) or **ACP** (OpenAI + Stripe, `/.well-known/acp.json`, product feeds) | In production |
| Bank-verifiable "this agent may spend X for this user" | **AP2** mandates (Google) / Mastercard **Verifiable Intent** | Early |

Rule of thumb: commerce stores -> UCP/ACP; developer/agent tools and per-call data -> x402;
anything acting on a user's account -> OAuth scopes (+ Poppy as it matures).

## Rules that don't change
- **Never ask users to give an agent their password.** Use consent screens and scoped tokens.
- API keys identify an account, not a user, and carry no per-user consent - not enough for delegation.
- **Payment proves money, not identity.** Ongoing account actions still need real sign-in.
- **Re-validate every action server-side.** A verified agent can still be prompt-injected.
- **Large or irreversible actions need explicit human confirmation** (see mcp-apps.md).
- Make repeated payment requests idempotent (same seat/order -> don't charge twice).
- Keep `ai-catalog.json`, `auth.md` and `poppy.json` consistent - one source of truth, generated to each file.

## x402 flow (sketch)
```
Agent  GET /api/fares?from=ICN&to=NRT
Server 402 Payment Required + payment requirements (amount, asset, pay-to, network)
Agent  pays from its wallet, retries with payment proof header
Server verifies (directly or via a facilitator), returns 200 + data (+ receipt)
```
Use an existing x402 middleware/SDK for your framework rather than hand-rolling verification.

## Audit
`npx ax audit` probes these files and endpoints and checks they agree; payment checks can be
skipped when payments don't apply to the site.
