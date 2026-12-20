<div align="center">

# shopify-ai-ops-skills

**The Open-Source Agent Skills Pack for Production Shopify & D2C Operations (GraphQL AI Cataloging, SEO/GEO, Metafields, Mobile CRO, WhatsApp Recovery & Unit Economics)**

[![Agent Skills Standard](https://img.shields.io/badge/Standard-agentskills.io-95BF47?style=flat-square)](https://agentskills.io)
[![Compatible](https://img.shields.io/badge/Works%20with-Claude%20Code%20%7C%20Antigravity%20%7C%20Cursor%20%7C%20Gemini%20CLI%20%7C%20Codex-1e293b?style=flat-square)](#-installation)
[![API](https://img.shields.io/badge/Shopify-Admin%20GraphQL%20productSet-5E8E3E?style=flat-square)](#-included-skills-6)
[![License: MIT](https://img.shields.io/badge/License-MIT-34d399?style=flat-square)](LICENSE)
[![Language](https://img.shields.io/badge/Docs-EN%20%7C%20PT--BR-a78bfa?style=flat-square)](README.pt-BR.md)

**[English](README.md) | [Português (Brasil)](README.pt-BR.md)**

</div>

<p align="center">
  <img src="assets/before-after.png" alt="Before and after Shopify cataloging: 35 to 40 minutes down to 1 to 2 minutes" width="900" />
</p>

---

## Why This Repository Exists

Most Shopify repositories on GitHub are either **Liquid theme snippets for developers** or **generic copywriting prompts**.

Meanwhile, **D2C Founders, Heads of E-commerce, Shopify Plus Agencies, and Ops Builders** face real operational bottlenecks every single day:
1. **Manual cataloging drag:** Spending 30-40 minutes per product writing specs, SEO, tags, and metafields (especially in fashion, beauty, luxury, and circular commerce).
2. **Invisible to AI search (GEO):** Product pages stuffed with vague marketing fluff instead of structured facts and `JSON-LD` for Google, ChatGPT, and Perplexity.
3. **Messy tags & broken filters:** Hundreds of inconsistent legacy tags instead of clean Shopify Metafields and Metaobjects.
4. **Mobile conversion leaks & abandoned checkouts:** Slow PDPs, hidden shipping/payment terms, and zero WhatsApp recovery.
5. **Blind unit economics:** Scaling revenue while losing margin to payment fees, shipping subsidies, returns, and CAC.

**`shopify-ai-ops-skills`** is a battle-tested collection of **6 production-ready `SKILL.md` playbooks + 4 copy-paste templates** built from real Shopify GraphQL + AI operations in production.

---

## Reference AI Cataloging Architecture

```mermaid
flowchart LR
    A[Photos + Raw Item Data in AppSheet / Sheet] --> B[Webhook Trigger in Make.com]
    B --> C[Multimodal LLM: Gemini / Claude Strict JSON]
    C --> D{Valid JSON & Confidence >= 0.9?}
    D -- Yes --> E[Shopify Admin GraphQL: productSet]
    E --> F{userErrors Empty?}
    F -- Yes --> G[Log Success + Product URL in ERP]
    F -- No --> H[Log Error + Alert Ops Team]
    D -- No --> I[Create as DRAFT + Flag Human Review]
```

---

## Included Skills (6)

| Skill | Folder | Problem Solved | Best For |
|---|---|---|---|
| **Shopify Catalog Pipeline** | [`skills/shopify-catalog-pipeline`](skills/shopify-catalog-pipeline/SKILL.md) | Architects automated AI product cataloging using Shopify Admin GraphQL (`productSet`), multimodal LLMs, strict JSON schemas, and `userErrors` validation. | Fashion, Beauty, Circular/Luxury D2C |
| **Shopify SEO & GEO Optimizer** | [`skills/shopify-seo-geo-optimizer`](skills/shopify-seo-geo-optimizer/SKILL.md) | Optimizes PDPs and collections for Google SEO + AI shopping engines (GEO) using factual spec tables, buyer FAQs, and `Product` + `FAQPage` `JSON-LD`. | E-commerce Leads, Growth, Agencies |
| **Shopify Metafields Architect** | [`skills/shopify-metafields-architect`](skills/shopify-metafields-architect/SKILL.md) | Designs scalable Metafields, Metaobjects, clean tag taxonomies, and automated smart collections for large multi-variant catalogs. | Shopify Ops, Catalog Managers |
| **Shopify CRO Auditor** | [`skills/shopify-cro-auditor`](skills/shopify-cro-auditor/SKILL.md) | Audits mobile PDPs, cart drawers, checkout friction, app bloat, GA4, and Clarity into a prioritized Impact vs. Effort backlog. | Heads of E-commerce, CRO Specialists |
| **Shopify WhatsApp Recovery** | [`skills/shopify-whatsapp-recovery`](skills/shopify-whatsapp-recovery/SKILL.md) | Connects Shopify webhooks (`checkouts/create`, `orders/paid`, `orders/fulfilled`) to polite, guardrail-protected WhatsApp recovery and post-sale tracking. | D2C Brands (BR, LATAM, Global) |
| **Shopify Unit Economics** | [`skills/shopify-unit-economics`](skills/shopify-unit-economics/SKILL.md) | Calculates CM1, CM2, CM3 contribution margin per order/SKU (COGS, PIX/card fees, shipping, taxes, returns, CAC), break-even ROAS, and max safe discount. | Founders, CFOs, Performance Teams |

---

## Copy-Paste Production Templates (`templates/`)

- [`templates/productSet-graphql-mutation.graphql`](templates/productSet-graphql-mutation.graphql) - Modern atomic Shopify Admin GraphQL `productSet` mutation
- [`templates/product-json-schema.json`](templates/product-json-schema.json) - Strict JSON schema for multimodal LLM cataloging output
- [`templates/pdp-cro-checklist.md`](templates/pdp-cro-checklist.md) - 20-point mobile PDP, cart drawer, and checkout CRO checklist
- [`templates/catalog-pipeline-flow.mermaid`](templates/catalog-pipeline-flow.mermaid) - End-to-end AI cataloging flowchart

---

## Installation

### Option 1: Universal CLI (`npx skills`)
Works with Claude Code, Antigravity, Cursor, Codex, and Gemini CLI:

```bash
npx skills add ericknas85/shopify-ai-ops-skills
```

### Option 2: Manual / Local Install
```bash
git clone https://github.com/ericknas85/shopify-ai-ops-skills.git
cp -r shopify-ai-ops-skills/skills/* ~/.claude/skills/
```
- **Google Antigravity:** `~/.gemini/config/skills/`
- **Cursor:** `.cursor/skills/`
- **Gemini CLI:** `~/.gemini/skills/`

---

## Author

Built by **Erick Nascimento** - Applied AI, Process Automation & Digital Operations Specialist (11+ years in digital operations; built a production Shopify Admin GraphQL + Make.com + Gemini + AppSheet cataloging pipeline cutting cataloging time by over 95%).

- Related packs: [`ops-agent-skills`](https://github.com/ericknas85/ops-agent-skills) | [`whatsapp-ai-ops-skills`](https://github.com/ericknas85/whatsapp-ai-ops-skills)
- Portfolio: [ericknascimento.com](https://ericknascimento.com)
- LinkedIn: [linkedin.com/in/enascimento85](https://www.linkedin.com/in/enascimento85/)
- GitHub: [@ericknas85](https://github.com/ericknas85)

If this pack speeds up your Shopify operations or improves your store's conversion, give the repo a star!
