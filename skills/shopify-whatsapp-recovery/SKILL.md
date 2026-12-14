---
name: shopify-whatsapp-recovery
description: Designs Shopify webhook-to-WhatsApp automation flows for abandoned checkout recovery, pre-purchase product Q&A, order tracking updates, and exchange/return triage with anti-ban and anti-hallucination guardrails. Make sure to use this skill whenever a user wants to connect Shopify orders/checkouts to WhatsApp via Make.com, Zapier, Official WABA, or Z-API.
---

# Shopify WhatsApp Recovery & Post-Sale (`shopify-whatsapp-recovery`)

Connect Shopify store events to WhatsApp to recover abandoned checkouts, answer pre-purchase sizing/shipping questions, and automate post-sale tracking without spamming customers or hallucinating order status.

## Core Principles

1. **Trigger on real Shopify webhooks:** Use `checkouts/create` (delayed check against `orders/create`), `orders/paid`, `orders/fulfilled`, and `fulfillments/update`. Never rely on manual CSV exports.
2. **Helpful concierge, not pushy spam:** Abandoned checkout messages should ask if the customer had a question about sizing, shipping, or payment (e.g., PIX/card issue) before throwing a discount code at them.
3. **Deterministic order lookup:** Post-sale bots must query Shopify Admin API by `order_number` or `email/phone` before replying with tracking status. Never guess delivery dates.

## Core Flows Blueprint

| Flow | Shopify Trigger | Timing | Goal | Guardrail |
|---|---|---|---|---|
| **Abandoned Checkout** | `checkouts/create` | +30 min (if no order) | Solve friction (shipping/size/payment) | Check opt-in + business hours (08h-20h) |
| **Order Confirmed** | `orders/paid` | Instant | Reassurance + order summary | Mask sensitive address/CPF data |
| **Tracking Update** | `orders/fulfilled` | Instant | Send tracking link + carrier | Cut "Where is my order?" tickets by 50%+ |
| **Exchange / Return** | Inbound WhatsApp | Instant | Collect order # + reason -> human/portal | Always escalate damaged/refund cases |

## Output Format
1. **Webhook-to-WhatsApp Architecture** (Mermaid `flowchart LR`)
2. **Message Templates** (human, polite, WABA-compliant, PT-BR or EN)
3. **Recovery KPIs:** Checkout recovery rate (%), incremental revenue recovered, and support ticket deflection (%).

## Concrete Example

**User Input:** "Connect our Shopify store to WhatsApp to recover abandoned checkouts and cut 'where is my order?' support tickets."

**Expected Output Summary:**
1. Mermaid webhook architecture (`checkouts/create +30m check`, `orders/paid`, `orders/fulfilled`).
2. Concierge recovery message (asks about sizing/shipping/PIX friction before discounting) + deterministic order tracking lookup via Shopify Admin API.
