# Audit report

## Fixed
- Simulator jumped orders to DELIVERED in one tick.
- "ok, but ..." was treated as order approval.
- Allergens such as "Peanuts" did not block dishes.
- Restaurant descriptions (some contain injections) were returned to clients.
- MCP output schemas were untyped; large-cart approval was a bare boolean.
- Confirmation is now checked and consumed inside one write transaction.
- Carts allow one restaurant only; preview and placement recheck the city.
- Added quantity update, order history and rate limiting on auth and eval routes (60/min per IP).

## Open
- Genie is keyword-based: no LLM, no MCP client, weak substitutions, no real streaming.
- Web UI: no quantity controls, profile settings, fee breakdown or order status.
- No fees exist in the data model, so total equals subtotal.
- No Playwright, integration or MCP tests.
- Evaluation covers 25 intents with lenient checks; no REPORT.md or history.
- ETA uses the city centre, not the user's address.
- TESTING_GUIDE.md, SECURITY.md, EVALUATION_REPORT.md not written.

## Verification
- `tests/unit/confirmation.test.ts`: 3 passed, run with `node:test` standing in for Vitest.
- Baseline eval: rerun after the fixes, 100% on its lenient checks, 0 violations.
- Dataset matches the bundled original archive.
- Not run (packages unavailable offline): install, type check, build, Vitest, server, MCP.
