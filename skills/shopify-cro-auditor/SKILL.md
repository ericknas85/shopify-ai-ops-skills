---
name: shopify-cro-auditor
description: Audits Shopify product pages (PDPs), cart drawers, and mobile checkout funnels using behavioral signals (GA4, Microsoft Clarity, Core Web Vitals, payment/shipping friction) and outputs a prioritized Impact vs. Effort CRO backlog. Make sure to use this skill whenever a user diagnoses low Shopify conversion rates, high cart abandonment, or mobile PDP friction.
---

# Shopify CRO Auditor (`shopify-cro-auditor`)

Diagnose why traffic is not converting on a Shopify store and turn findings into a prioritized, testable Conversion Rate Optimization (CRO) backlog focused on mobile-first revenue.

## Core Principles

1. **Mobile-first reality:** 75% to 85% of D2C Shopify traffic is mobile. Audit above-the-fold layout, sticky Add-to-Cart, image load speed (LCP), and thumb-zone usability on mobile first.
2. **Eliminate checkout surprises early:** Hidden shipping costs, unclear delivery dates, missing PIX/installment visibility (in Brazil/LATAM), and vague return policies are the top killers of conversion.
3. **Prioritize by ICE (Impact x Confidence x Ease):** Never hand a merchant a flat list of 40 nitpicks. Rank the top 5 high-impact quick wins first.

## Audit Dimensions

1. **Above-the-Fold PDP (Mobile):** Clear photo, title, price, installment/PIX highlight, variant selector, and primary CTA visible without scrolling 3 screens.
2. **Trust & Risk Reversal:** Real reviews, shipping estimator (CEP/ZIP calculator), clear return/exchange policy, authentic trust badges (no fake countdown timers).
3. **Cart Drawer & AOV:** Free-shipping progress bar, 1-click complementary upsell, clear subtotal, zero dead-end redirects.
4. **Performance & App Bloat:** Flag heavy third-party Shopify apps injecting blocking JS/CSS (hurting LCP/INP).
5. **Analytics Instrumentation:** Verify GA4 e-commerce events (`view_item`, `add_to_cart`, `begin_checkout`, `purchase`) + Microsoft Clarity session recordings.

## Output Format
1. **Top 5 Quick Wins (Implement This Week)**
2. **Prioritized CRO Backlog Table** (`Area` | `Friction Found` | `Hypothesis` | `Impact (1-5)` | `Effort (1-5)` | `Metric to Track`)
3. **A/B Test Plan** for the top 2 hypotheses.

## Bundled Templates

Use `../../templates/pdp-cro-checklist.md` as the 20-point mobile PDP and checkout audit baseline.

## Concrete Example

**User Input:** "Our Shopify store gets 20,000 mobile visits/month but conversion is stuck at 0.7% with high cart drop-off."

**Expected Output Summary:**
1. Top 5 Quick Wins (above-the-fold PIX/installment visibility, CEP shipping calculator before checkout, sticky mobile Add-to-Cart, removing 4 blocking apps, free-shipping progress bar).
2. Prioritized ICE backlog table + 2 A/B test hypotheses tracked in GA4 & Clarity.
