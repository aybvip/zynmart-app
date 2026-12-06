# Public API and LLM Info

- LLM info: `https://zynmart.pages.dev/llms.txt`
- Public API base: `https://zynmart.pages.dev/api/public/v1`
- Type: Public machine-readable marketplace information.

## Purpose

ZynMart exposes public, read-safe information for discovery and AI/LLM understanding of the marketplace.

## Public endpoints (from `llms.txt`)

- `GET /market-stats` — marketplace stats (products, boutiques, sellers)
- `GET /products` — product catalog (supports `limit`, `offset`, `category`)
- `GET /products/:id` — product detail
- `GET /categories` — category list
- `GET /stores` — boutiques/stores (supports `limit`, `offset`)
- `GET /stores/:id` — store detail
- `GET /search?q=term` — search products

## What this enables

- Public marketplace snapshots (counts, categories, listings).
- Shareable product/boutique discovery.
- Better AI assistant answers about ZynMart using official public info.

## Safety boundary

This public surface is intended for read-only marketplace information. Sensitive operations (authentication, payments, order actions, private account data) are not part of this public concept doc and belong to the protected app/backend.
