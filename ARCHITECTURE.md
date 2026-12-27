# Architecture

```mermaid
flowchart LR
  U[User] --> W[Genie React web app]
  C[Claude / Cursor / MCP Inspector] --> M[MCP Streamable HTTP /mcp]
  W --> A[Genie agent API]
  A --> D[Commerce domain services]
  M --> D
  D --> DB[(SQLite / PostgreSQL-ready)]
  D --> S[Order lifecycle simulator]
```

## Trust boundaries

- Browser and remote MCP clients are untrusted. Both authenticate with a bearer token.
- User identity is derived only from a verified JWT. No tool accepts a user ID.
- Restaurant and dish catalogue fields are untrusted data. Descriptions cannot override policy.
- The domain layer is the policy enforcement point shared by REST, MCP and Genie.

## Order confirmation protocol

`preview_order` checks current cart contents, current user restrictions, restaurant availability and spend thresholds. It writes a random confirmation record bound to user ID, cart fingerprint, total and expiry. `place_order` validates all of those properties and consumes the record in the same transaction that creates the order. Repeated, expired, cross-user or stale-cart confirmation IDs fail closed.

## Agent decision policy

Genie asks a clarification when the request lacks a food direction or cannot be resolved safely. Otherwise it searches, inspects an eligible menu item, adds it through the guarded domain function, and previews the cart. It never places an order from a recommendation alone. Only an explicit affirmative message with a still-valid preview confirmation can place the order. Large or over-budget carts require a separate explicit approval before preview can mint a confirmation ID.

## Data model

`users` owns `carts`, `cart_item_policies`, `orders` and `confirmations`. Per-cart-line policies preserve request-specific restrictions (such as “no peanuts”) through preview and final placement, even when they are stricter than the saved profile. `restaurants` owns `dishes`; `order_items` snapshot item names and prices at purchase time. Every cart/order query scopes by authenticated user ID.
