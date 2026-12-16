---
name: shopify-metafields-architect
description: Designs typed Shopify Metafields, Metaobjects, clean tag taxonomies, and smart collections. Use when fixing messy tags, broken storefront filters, or preparing catalogs for ERP/AI automation.
---

# Shopify Metafields Architect (`shopify-metafields-architect`)

Turn messy Shopify catalogs (hundreds of inconsistent tags and manual collections) into clean, structured data architectures using native Metafields, Metaobjects, and Search & Discovery filters.

## Core Principles

1. **Metafields for structured attributes, Tags only for ops/automation:** Never mix customer-facing filters (fabric, skin type, color family, size fit) with internal operational tags (`erp-synced`, `no-discount`, `pre-order`).
2. **Metaobjects for reusable entities:** Use Metaobjects for brands, size charts, ingredient glossaries, or lookbooks so updating once updates every linked product.
3. **Standardize namespaces and keys:** Use predictable `namespace.key` conventions (e.g., `specs.material`, `specs.color_family`, `ops.sync_status`, `geo.faq_json`) so Make.com, GraphQL, and themes stay maintainable.

## Workflow

### Step 1: Catalog Taxonomy Audit
Group all product attributes into 4 buckets:
- **Core Shopify Fields:** Title, Vendor, Product Type, Options (max 3).
- **Customer-Facing Metafields:** Filterable attributes (material, skin type, finish, dimensions, fit).
- **Reusable Metaobjects:** Size guides, ingredients, designers/brands, care icons.
- **Operational Tags/Metafields:** ERP sync status, margin tier, promo exclusions.

### Step 2: Metafield Definition Table
Output a ready-to-create schema table:

| Namespace.Key | Shopify Type | Pin to Admin? | Storefront Filter? | Example Value |
|---|---|---|---|---|
| `specs.material` | `single_line_text_field` (list) | Yes | Yes | `100% Organic Cotton` |
| `ops.ai_confidence` | `number_decimal` | No | No | `0.94` |

### Step 3: Smart Collection & Migration Plan
- Define automated collection rules based on `productType` + Metafields/Tags.
- Provide a safe 3-step cleanup sequence (backup CSV -> bulk populate metafields -> switch theme filters -> remove legacy tags).

## Anti-Patterns to Avoid
- Creating 200+ inconsistent free-text tags (`verao26`, `Verão 2026`, `verao-2026`) that break filters.
- Putting unstructured HTML inside metafields meant for storefront filtering.
- Exceeding Shopify's variant limits without planning product-splitting or Metaobject links.

## Concrete Example

**User Input:** "Our beauty Shopify store has 300 messy tags like 'pele_oleosa', 'Pele Oleosa', and 'promo-off' breaking our collection filters."

**Expected Output Summary:**
1. Clean separation: move `skin_type`, `finish`, and `ingredients` to typed Metafields (`specs.skin_type`) and Metaobjects; keep Tags strictly for ops (`ops:no-discount`).
2. Safe 3-step migration plan with CSV backup before switching Search & Discovery filters.

## Definition of Done

Every attribute is placed in its single home (Core Field, typed Metafield, Metaobject, or Ops Tag) with namespace/key definitions and a safe 3-step migration order.
