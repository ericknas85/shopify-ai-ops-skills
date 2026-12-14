---
name: shopify-seo-geo-optimizer
description: Optimizes Shopify product pages (PDPs) and collections for both traditional Google SEO and GEO (Generative Engine Optimization for ChatGPT, Perplexity, and Google AI Overviews) using structured Product JSON-LD, intent-driven copy, and zero AI cliches. Make sure to use this skill whenever a user wants to rewrite Shopify product descriptions, improve organic search traffic, or add structured JSON-LD schema.
---

# Shopify SEO & GEO Optimizer (`shopify-seo-geo-optimizer`)

Optimize Shopify product pages and collections so they rank on Google AND get cited accurately by AI shopping engines (ChatGPT, Perplexity, Google AI Overviews).

## Core Principles

1. **GEO requires structured facts, not fluff:** AI search engines extract concrete specifications (material, dimensions, sizing fit, use cases, care instructions, shipping/returns, price/availability). Vague marketing adjectives get ignored.
2. **Clean `JSON-LD` Product Schema:** Every PDP should expose complete `Product`, `Offer`, `Brand`, `SKU`, `AggregateRating` (when real reviews exist), and `FAQPage` structured data.
3. **Human copy only:** Zero robotic AI clichés, zero em-dashes, scannable bullets, and natural language matching how real shoppers search.

## Workflow

### Step 1: Audit Current PDP / Collection
Check:
- Meta title (50-60 chars, primary keyword + brand/differentiator)
- Meta description (140-155 chars, clear benefit + CTA)
- URL handle (clean, lowercase, hyphenated, no random IDs)
- Missing factual attributes (material, measurements, compatibility, FAQ)

### Step 2: Generate SEO + GEO Product Copy
Output:
- **SEO Title & Meta Description**
- **Above-the-Fold Value Hook** (2 crisp lines)
- **Factual Specs Table** (structured for both humans and AI crawlers)
- **3 to 5 Real Buyer FAQs** (sizing, delivery, care, returns)
- **Image Alt-Text** (descriptive, natural, non-spammy)

### Step 3: `JSON-LD` Schema Blueprint
Provide a clean, valid `application/ld+json` `Product` + `FAQPage` snippet ready for Shopify Liquid (`product.liquid` / `main-product.liquid`).

## Anti-Patterns to Avoid
- Keyword stuffing product titles (`"Camiseta Masculina Barata Preta Algodão Promoção"`).
- Fabricating review ratings or fake scarcity in `JSON-LD` (violates Google Rich Results guidelines).
- Writing 4-paragraph generic walls of text that hide sizing, material, and shipping info.

## Concrete Example

**User Input:** "Rewrite our linen shirt PDP on Shopify so it ranks on Google and gets recommended by ChatGPT."

**Expected Output Summary:**
1. Clean 58-char SEO title + 150-char meta description + 2-line value hook.
2. Factual specs table (100% linen, GSM weight, fit, care) + 4 real buyer FAQs.
3. Valid `Product` + `FAQPage` `application/ld+json` Liquid snippet.
