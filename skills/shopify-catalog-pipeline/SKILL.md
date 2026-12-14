---
name: shopify-catalog-pipeline
description: Architects end-to-end AI product cataloging pipelines for Shopify using the Admin GraphQL API (productSet mutation), multimodal LLMs (Gemini/Claude), strict JSON schemas, and validation gates. Make sure to use this skill whenever a user wants to automate Shopify product creation, catalog unique SKUs (fashion, thrift, luxury, multi-variant), or replace slow manual Shopify uploads.
---

# Shopify Catalog Pipeline (`shopify-catalog-pipeline`)

Design reliable, high-speed AI product cataloging pipelines for Shopify that cut manual product creation from 30-40 minutes down to 1-2 minutes per item without broken variants, missing metafields, or GraphQL errors.

## Core Principles

1. **Use `productSet` (Shopify Admin GraphQL API):** Prefer the modern `productSet` mutation over deprecated REST endpoints so product fields, options, variants, and metafields are created/updated atomically.
2. **Strict JSON before GraphQL:** Never pass free-text LLM output into a Shopify mutation. Enforce a strict JSON schema, validate required fields (`title`, `sku`, `price`, `options`, `tags`, `seo`), and route failures to a human review queue.
3. **Human-in-the-loop on price & publish status:** Default new automated products to `DRAFT` status until validated (or auto-publish only when all deterministic checks pass and `confidence >= 0.9`).

## Workflow

### Step 1: Catalog & Input Discovery
Clarify:
- Catalog type: unique 1-of-1 items (circular fashion, vintage, art) vs. multi-variant grids (size/color/flavor).
- Input source: photos + raw notes (AppSheet, Airtable, Google Sheets, supplier CSV/PDF).
- Required Shopify fields: `productType`, `vendor`, `tags`, `metafields`, `collections`, `inventoryQuantity`, `weight`.

### Step 2: End-to-End Pipeline Architecture
Produce a Mermaid `flowchart LR` covering:
`Input (Photos/Sheet/ERP)` -> `Multimodal LLM (Strict JSON)` -> `Deterministic Validator` -> `Shopify Admin GraphQL (productSet)` -> `Status Log & Human Alert`.

### Step 3: Strict JSON Output Contract
Define the exact JSON payload the LLM must return (title, descriptionHtml, seoTitle, seoDescription, tags, productType, metafields, confidence, needs_review).

### Step 4: GraphQL Mapping & Error Handling
- Map each JSON key to the `productSet` input object.
- Handle Shopify API rate limits (cost-based throttling) with backoff/retry (`Break` in Make.com).
- Check `userErrors` in every GraphQL response (HTTP 200 can still contain `userErrors`!).

## Anti-Patterns to Avoid
- Using deprecated Shopify REST Product APIs for new automation builds.
- Ignoring GraphQL `userErrors` arrays and assuming HTTP 200 means the product was created.
- Auto-publishing AI-guessed prices without a deterministic price rule or human sign-off.

## Bundled Templates

Use `../../templates/productSet-graphql-mutation.graphql`, `../../templates/product-json-schema.json`, and `../../templates/catalog-pipeline-flow.mermaid` as production reference artifacts.

## Concrete Example

**User Input:** "We list 200 unique circular-fashion pieces/month on Shopify and each product takes 35 minutes manually."

**Expected Output Summary:**
1. Pipeline diagram (`AppSheet Photos -> Make.com -> Gemini Strict JSON -> Validator -> Shopify productSet GraphQL`).
2. Validation rule checking both HTTP 200 and empty `userErrors`, defaulting low-confidence items (`< 0.9`) to `DRAFT`.
