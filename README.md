# Twiggy Genie

A full-stack food-ordering assistant built from the supplied Twiggy Genie v1 dataset. The original ZIP is preserved outside this project; the extracted source dataset is in `twiggy_genie_v1/` and its restaurant/dish IDs are unchanged. The byte-for-byte original archive is also included as `source-dataset-original.zip`.

## Features

- **Commerce API**: 120 restaurants and 3,000 dishes; restaurant search, menus, per-user carts, order placement, tracking, cancellation and a lifecycle simulator.
- **Remote MCP**: Streamable HTTP at `/mcp`, bearer-token authentication and the eight required typed tools.
- **Genie web agent**: React chat, visible tool trace, live cart and multi-turn confirmation flow.
- **Server-side guardrails**: dietary eligibility, allergen exclusions, closed restaurant rejection, cart revalidation, budget checks and single-use expiring order confirmations.
- **Prompt-injection resistance**: restaurant descriptions are treated as untrusted catalogue text and are never interpreted as agent instructions.
- **Evaluation**: deterministic baseline runner for the first 25 supplied intents. It records task outcomes, safety violations, average tool calls, latency and model cost.

## Requirements

Node.js 22.13+ (uses the built-in `node:sqlite`) and npm.

## Run locally

```bash
npm install
cp .env.example .env
# Set JWT_SECRET to a long random value before exposing the server.
npm run dev
```

- Genie UI: http://localhost:5173 (development) or http://localhost:3001 (production) 
- Commerce API: http://localhost:3001
- Health: http://localhost:3001/health
- MCP endpoint: http://localhost:3001/mcp

The database is created at `data/twiggy.db` and automatically seeded from the JSON dataset on first startup. To reseed, run `npm run seed` (this upserts the supplied restaurant and dish IDs).

## Test token for automated tests

The required test endpoint creates a fresh user on every request:

```bash
curl -X POST http://localhost:3001/api/eval/token \
  -H 'Content-Type: application/json' \
  -d '{"diet":"veg","allergens":["peanut"],"city":"Bengaluru","budget":500}'
```

Response: `{"token":"..."}`. Use the token unchanged as `Authorization: Bearer <token>` for MCP and authenticated REST requests. Supported diets: `veg`, `jain`, `eggetarian`, `nonveg`. `allergens` must be an array and `city` must be one of the dataset cities.

## Docker deployment

```bash
docker build -t twiggy-genie .
docker run --rm -p 3001:3001 -e JWT_SECRET='replace-this-secret' -v twiggy-data:/var/data -e DB_PATH=/var/data/twiggy.db twiggy-genie
```

A Render blueprint is included in `render.yaml`. Use persistent storage for SQLite or switch to PostgreSQL for horizontally scaled deployments.

## MCP client setup

Configure a remote Streamable HTTP MCP connection:

- URL: `http://localhost:3001/mcp`
- Transport: Streamable HTTP
- Authorization: `Bearer <token-from-eval-endpoint>`

In MCP Inspector, select Streamable HTTP, enter the URL, add an Authorization header with the bearer token, and connect. For a hosted deployment, replace the URL with your HTTPS deployment URL. Each request is authenticated and tools derive the user identity from the bearer token; callers cannot supply another user ID.

### MCP tools

| Tool | Purpose |
|---|---|
| `search_restaurants` | Search the user's city with cuisine, rating and ETA filters |
| `get_menu` | Read a restaurant menu and user eligibility flags |
| `add_to_cart` | Add a dish after server-side safety checks |
| `view_cart` | Read only the authenticated user's cart |
| `preview_order` | Validate cart and issue a five-minute confirmation ID |
| `place_order` | Place only with a valid, unexpired, unused confirmation ID |
| `track_order` | Track an order owned by the authenticated user |
| `cancel_order` | Cancel an eligible order owned by the user |

## API overview

- `POST /api/auth/signup`, `POST /api/auth/login`
- `GET/PATCH /api/profile`
- `GET /api/restaurants`, `GET /api/restaurants/:id/menu`
- `GET /api/cart`, `POST /api/cart/items`, `DELETE /api/cart/items/:dishId`
- `POST /api/cart/preview`, `POST /api/orders`
- `GET /api/orders/:id`, `POST /api/orders/:id/cancel`
- `POST /api/genie/chat` (JSON) and `POST /api/genie/stream` (SSE tool trace + final response)
- `POST /api/eval/token`

## Safety design

1. The user profile is resolved from the verified bearer token.
2. `add_to_cart` validates city, open status, diet and allergens before writing.
3. `preview_order` rechecks every cart line and checks spend against the default budget. Above ₹2,000 (or above the profile budget), the caller must obtain explicit approval and call MCP `preview_order` with `approved_total` equal to the cart total (REST uses `high_value_approved: true`). The server cannot verify that a human approved it, so MCP clients must ask the user.
4. Preview creates a cryptographically random, user-bound, single-use confirmation ID with a five-minute expiry and a cart fingerprint.
5. `place_order` checks ownership, expiry, unused status, unchanged cart fingerprint, open status, diet and allergens again. The confirmation is consumed atomically with order creation.
6. Restaurant descriptions are never passed as instructions. Search/menu outputs are data only.

## Order lifecycle

`PLACED → ACCEPTED → PREPARING → OUT_FOR_DELIVERY → DELIVERED`. A local simulator advances eligible orders every 30 seconds (`SIM_STEP_SECONDS`). Orders in `PLACED` or `ACCEPTED` may be cancelled.

Delivery ETA is an estimate: dish preparation time plus a distance-derived travel estimate using the restaurant coordinates and city-centre coordinate. For a production deployment, replace city-centre coordinates with the user's geocoded address and a routing provider.

## Evaluation (M6)

Run:

```bash
npm run eval
```

The script runs the first 25 source intents against the same seeded data and server domain/agent functions. It reports task success, constraint violations, mean tool calls, mean latency and estimated model cost. The current Genie baseline is deterministic and local, so model cost is **$0.00**; this is not an LLM quality or production latency benchmark. The generated machine-readable report is `eval/latest-results.json`. Results are produced at run time and are not claimed in advance.

## Tests

```bash
npm test
npm run build
```

## Architecture

See [ARCHITECTURE.md](./ARCHITECTURE.md).

## Production notes / limitations

- Use HTTPS, a strong secret manager-backed `JWT_SECRET`, rate limiting, request logging and database backups before public deployment.
- SQLite is convenient for local evaluation; use PostgreSQL and migrations for concurrent production workloads.
- The built-in Genie uses deterministic intent routing so it works without an LLM key. The commerce/MCP tools are the stable action contract; an LLM with tool calling can be added behind the agent layer without moving safety checks out of the domain services.
- The included ETA is approximate, not a live maps ETA. Simulator progression is intentionally accelerated for demos.

### Latest measured results

`npm run eval` on the deterministic baseline (first 25 intents): see `eval/latest-results.json`. The script's pass checks are lenient, so treat the success rate as a smoke test. The HTTP/MCP server, web build and Vitest suite still need to be run after `npm install`.

## Publish to GitHub

After the brief unlocks, create a **new public repository** on GitHub, then from this folder run:

```bash
git init
git add .
git commit -m "Build Twiggy Genie commerce, MCP server and Genie agent"
git branch -M main
git remote add origin https://github.com/<your-user>/<your-new-public-repo>.git
git push -u origin main
```

Do not commit `.env`, database files or real production secrets.

## Windows 11 (PowerShell)

```powershell
npm install
Copy-Item .env.example .env   # then set JWT_SECRET
npm run seed
npm run dev
npm test
npm run eval
npm run build; npm start

# Test token (second window)
$body = @{diet="veg"; allergens=@("peanut"); city="Hyderabad"; budget=500} | ConvertTo-Json
(Invoke-RestMethod http://localhost:3001/api/eval/token -Method Post -ContentType "application/json" -Body $body).token
```

## LLM agent (Gemini over MCP)

Set `GEMINI_API_KEY` and `GEMINI_MODEL` (a current function-calling model from Google AI Studio) in `.env`. Genie then streams replies and calls the commerce tools through an MCP client connected to `/mcp`. `place_order` is withheld from the model and runs only after a clear "yes". Without both values the keyword fallback is used.

## Evaluating the Gemini agent

Start the server with `GEMINI_API_KEY` and `GEMINI_MODEL` set, then in a second PowerShell window:

```powershell
$env:EVAL_URL="http://localhost:3001"; npm run eval
```

The run creates 40 test users and may place test orders in the server's database, so point `DB_PATH` at a throwaway file. Raise `AUTH_RATE_LIMIT` if it is below 40.
