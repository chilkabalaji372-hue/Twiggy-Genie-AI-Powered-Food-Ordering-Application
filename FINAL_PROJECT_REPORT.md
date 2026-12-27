# Project report

## Added in this round
Gemini tool-calling loop with streamed text and live tool events, an MCP client connection to `/mcp`, and approval rules enforced in code.

## Verified
- 5 unit tests passed (`node:test` standing in for Vitest). The agent tests stub the model and tools.
- Keyword baseline eval: 100% on lenient checks, 0 violations. It does not evaluate the LLM agent.

## Not verified
Dependency install, type check of the whole project, build, server start, the live Gemini call, the live MCP connection, browser UI.

## Known limits
- Conversation approvals are held in memory and reset on restart.
- A spoken budget such as "under ₹300" is checked against the latest message only.
- UI redesign, restaurant/menu/checkout/tracking screens, Playwright and MCP tests, 40-intent evaluation and most requested documents are not done.
