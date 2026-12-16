---
name: shopify-unit-economics
description: Calculates true Shopify contribution margin (CM1, CM2, CM3) including COGS, PIX/installment fees, shipping, taxes, returns, and CAC. Use for SKU profitability, discount ceilings, and break-even ROAS.
---

# Shopify Unit Economics (`shopify-unit-economics`)

Calculate true contribution margin (CM1, CM2, CM3) for Shopify D2C brands so founders stop scaling unprofitable SKUs or giving away margin in discounts and free shipping.

## Core Principles

1. **Revenue is vanity, Contribution Margin 3 (CM3) is sanity:** Always separate Gross Revenue, Net Revenue (after discounts, returns, and taxes), CM1 (after COGS), CM2 (after payment fees, shipping, packaging, and fulfillment), and CM3 (after paid media CAC).
2. **Include local payment & logistics reality:** In Brazil/LATAM, account for PIX discount vs. 6x-12x credit card installment MDR/antecipação fees, Nota Fiscal taxes (Simples Nacional / Lucro Presumido), and reverse logistics cost on returns/exchanges.
3. **Set hard discount & free-shipping thresholds:** Output the exact minimum order value (AOV) required for free shipping and the maximum safe coupon percentage before an order loses money.

## Output Structure

### 1. Order P&L Breakdown Table

| Line Item | Formula / Assumption | Value | % of Net Rev |
|---|---|---|---|
| Gross Order Value (AOV) | Input | $X | - |
| Discounts + Returns Reserve | Coupon + return % | -$X | - |
| **Net Revenue** | Gross - Discounts - Returns | **$X** | **100%** |
| COGS (CMV) + Packaging | Product cost | -$X | -% |
| **CM1 (Gross Margin)** | Net Rev - COGS | **$X** | **-%** |
| Payment Gateway + Installment Fee | Blended PIX/Card MDR | -$X | -% |
| Shipping Subsidy + Taxes | Net freight + tax % | -$X | -% |
| **CM2 (Pre-Marketing Margin)** | CM1 - Variable Ops | **$X** | **-%** |
| Paid Media CAC | Blended or Paid CAC | -$X | -% |
| **CM3 (True Contribution Margin)** | CM2 - CAC | **$X** | **-%** |

### 2. Strategic Guardrails
- **Break-even ROAS:** `1 / CM2_%`
- **Maximum Safe Discount %** before CM3 hits zero
- **Recommended Free-Shipping Threshold** (`1.2x` to `1.3x` current AOV)

## Concrete Example

**User Input:** "Our AOV is R$ 280, COGS is R$ 85, shipping subsidy is R$ 22, taxes 8%, blended card/PIX fee 5%, returns 6%, and CAC is R$ 70. Can we offer 15% off?"

**Expected Output Summary:**
1. Full Order P&L table (Net Rev -> CM1 -> CM2 -> CM3) showing true net profit per order.
2. Break-even ROAS, max safe coupon % before CM3 goes negative, and recommended free-shipping threshold (R$ 340-360).

## Definition of Done

Full Order P&L table (Gross -> Net -> CM1 -> CM2 -> CM3), break-even ROAS, maximum safe discount %, and recommended free-shipping threshold are all calculated.
