# Completion report (v5)

## Implemented
Restaurant search and filters, menus, cart quantity controls, checkout with approval, order history, timeline, cancel and reorder, profile editing. Chat approvals are stored in SQLite with a 5-minute expiry.

Files: src/shop.tsx, src/main.tsx, src/style.css, server/{pending,llm,genie-llm,domain,index}.ts, tests/unit/reorder.test.ts.

## Results
- 10 unit tests passed with `node:test` standing in for Vitest.
- Keyword baseline eval (25 intents, lenient checks): 100%, 0 violations. Not a Gemini result.
- New screens: syntax check only.

## Not run
npm install, project type check, build, server, browser, live Gemini, live MCP.

## Remaining
- Playwright, integration, MCP and security test suites.
- 40-intent Gemini evaluation and REPORT.md.
- Chat history is lost on page reload.
- The dataset has no images or dish descriptions, and no fee or tax data.
- One saved address; no name field in the profile.
- Other documentation updates and deployment hardening (CORS, graceful shutdown).

## Commands (PowerShell)
    npm install
    npm run seed
    npm run dev
    npm run build
    npm test
    npm run eval

## v6
- Evaluator rewritten: all 40 intents, strict outcome checks, REPORT.md and history. Can target a running server with EVAL_URL (that path is untested).
- Keyword fallback result: see eval/REPORT.md. Its rules suit these fixed sentences, so this does not show Gemini or free-text quality.
- Production CORS restriction and graceful shutdown added (untested).
- This supersedes the earlier "40-intent evaluation" gap for the keyword agent only.
