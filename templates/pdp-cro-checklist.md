# Shopify Mobile PDP & Checkout CRO Checklist (20 Points)

## Above the Fold (Mobile)
- [ ] Primary product image loads fast (LCP < 2.5s) and shows the product clearly.
- [ ] Product title, price, and installment/PIX highlight are visible without scrolling.
- [ ] Variant selector (size/color) is thumb-friendly and clearly marks out-of-stock options.
- [ ] High-contrast primary Add-to-Cart button (with sticky mobile bar on scroll).

## Trust, Clarity & GEO
- [ ] Shipping & delivery estimator (CEP/ZIP) visible before checkout.
- [ ] Clear, 1-click size guide / dimensions table.
- [ ] Real customer reviews visible near the top (no fake timers or fake scarcity).
- [ ] Return and exchange policy summarized in 2 plain lines.
- [ ] Factual specs table + 3-5 buyer FAQs (boosts both conversion and AI search GEO).
- [ ] Valid `Product` + `FAQPage` `JSON-LD` schema verified in Rich Results Test.

## Cart Drawer & AOV
- [ ] Slide-out cart drawer (keeps shopper in flow without full page reload).
- [ ] Dynamic free-shipping progress bar calibrated to 1.2x-1.3x AOV.
- [ ] 1-click relevant complementary upsell (not random bestsellers).
- [ ] Discount code box does not distract buyers into leaving the site to hunt coupons.

## Performance & Tracking
- [ ] Unused Shopify apps and orphan theme scripts removed.
- [ ] Images served in WebP/AVIF via Shopify CDN (`image_url` filter).
- [ ] GA4 e-commerce funnel events firing cleanly (`view_item`, `add_to_cart`, `begin_checkout`, `purchase`).
- [ ] Microsoft Clarity active to inspect rage clicks and scroll drop-offs.
- [ ] Abandoned checkout webhook connected to polite WhatsApp/Email recovery (+30 min).
- [ ] True contribution margin (CM3) verified for every active promo or free-shipping rule.
