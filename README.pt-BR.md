<div align="center">

# shopify-ai-ops-skills

**Pack Open-Source de Agent Skills para Operações de Shopify & E-commerce D2C com IA em Produção (Cadastro via GraphQL, SEO/GEO, Metafields, CRO Mobile, WhatsApp Recovery e Unit Economics)**

[![Padrão Agent Skills](https://img.shields.io/badge/Padr%C3%A3o-agentskills.io-95BF47?style=flat-square)](https://agentskills.io)
[![Compatibilidade](https://img.shields.io/badge/Funciona%20no-Claude%20Code%20%7C%20Antigravity%20%7C%20Cursor%20%7C%20Gemini%20CLI%20%7C%20Codex-1e293b?style=flat-square)](#-instala%C3%A7%C3%A3o)
[![API](https://img.shields.io/badge/Shopify-Admin%20GraphQL%20productSet-5E8E3E?style=flat-square)](#-skills-inclu%C3%ADdas-6)
[![Licença: MIT](https://img.shields.io/badge/Licen%C3%A7a-MIT-34d399?style=flat-square)](LICENSE)
[![Idiomas](https://img.shields.io/badge/Docs-EN%20%7C%20PT--BR-a78bfa?style=flat-square)](README.md)

**[English](README.md) | [Português (Brasil)](README.pt-BR.md)**

</div>

---

## Por que este repositório existe

Quase tudo o que existe para Shopify no GitHub é **código de tema Liquid para programadores** ou **prompt genérico de descrição de produto**.

Enquanto isso, **Fundadores de marcas D2C, Heads de E-commerce, Agências Shopify e Especialistas de Operações** enfrentam cinco gargalos reais todos os dias:
1. **Cadastro manual lento:** perder 30 a 40 minutos por produto cadastrando ficha técnica, SEO, tags e metafields (especialmente em moda, beleza, luxo e moda circular).
2. **Invisibilidade nas buscas por IA (GEO):** páginas cheias de adjetivos vagos e sem dados estruturados (`JSON-LD`) para Google, ChatGPT e Perplexity.
3. **Tags bagunçadas e filtros quebrados:** centenas de tags soltas em vez de Metafields e Metaobjects estruturados.
4. **Vazamento de conversão no mobile e carrinho abandonado:** PDPs lentas, frete/PIX escondidos e pós-venda sem automação no WhatsApp.
5. **Margem cega:** escalar faturamento perdendo lucro em taxas de parcelamento, frete grátis, trocas/devoluções e CAC.

O **`shopify-ai-ops-skills`** reúne **6 playbooks `SKILL.md` prontos para produção + 4 templates prontos para copiar**, nascidos de uma operação real em Shopify Admin GraphQL + IA.

---

## Arquitetura de Referência (Cadastro com IA)

```mermaid
flowchart LR
    A[Fotos + Dados no AppSheet / Planilha] --> B[Webhook no Make.com]
    B --> C[LLM Multimodal: Gemini / Claude JSON Estrito]
    C --> D{JSON Válido e Confiança >= 0.9?}
    D -- Sim --> E[Shopify Admin GraphQL: productSet]
    E --> F{userErrors Vazio?}
    F -- Sim --> G[Grava Sucesso + URL no ERP]
    F -- Não --> H[Loga Erro + Alerta Operação]
    D -- Não --> I[Cria como DRAFT + Revisão Humana]
```

---

## Skills Incluídas (6)

| Skill | Pasta | Gargalo resolvido | Ideal para |
|---|---|---|---|
| **Shopify Catalog Pipeline** | [`skills/shopify-catalog-pipeline`](skills/shopify-catalog-pipeline/SKILL.md) | Projeta cadastro automatizado de catálogo via Shopify Admin GraphQL (`productSet`), IA multimodal, JSON estrito e validação de `userErrors`. | Moda, Beleza, Luxo, Moda Circular |
| **Shopify SEO & GEO Optimizer** | [`skills/shopify-seo-geo-optimizer`](skills/shopify-seo-geo-optimizer/SKILL.md) | Otimiza PDPs e coleções para Google (SEO) e buscadores de IA (GEO) com tabelas técnicas, FAQs reais e schema `Product` + `FAQPage` `JSON-LD`. | Heads de E-commerce, Growth, Agências |
| **Shopify Metafields Architect** | [`skills/shopify-metafields-architect`](skills/shopify-metafields-architect/SKILL.md) | Modela Metafields, Metaobjects, taxonomia limpa de tags e coleções inteligentes para catálogos grandes. | Operações Shopify, Catálogo |
| **Shopify CRO Auditor** | [`skills/shopify-cro-auditor`](skills/shopify-cro-auditor/SKILL.md) | Audita PDP mobile, cart drawer, fricção de frete/PIX, excesso de apps, GA4 e Clarity em um backlog priorizado de Impacto vs. Esforço. | CRO, E-commerce, Fundadores |
| **Shopify WhatsApp Recovery** | [`skills/shopify-whatsapp-recovery`](skills/shopify-whatsapp-recovery/SKILL.md) | Conecta webhooks da Shopify (`checkouts/create`, `orders/paid`, `orders/fulfilled`) a fluxos educados de recuperação e rastreio no WhatsApp. | Marcas D2C (BR, LATAM e Global) |
| **Shopify Unit Economics** | [`skills/shopify-unit-economics`](skills/shopify-unit-economics/SKILL.md) | Calcula margem de contribuição real (MC1, MC2, MC3) por pedido/SKU (CMV, PIX/parcelamento, frete, impostos, trocas e CAC), ROAS de equilíbrio e teto de desconto. | Fundadores, Financeiro, Mídia Paga |

---

## Templates Prontos de Produção (`templates/`)

- [`templates/productSet-graphql-mutation.graphql`](templates/productSet-graphql-mutation.graphql) - Mutation atômica `productSet` da Shopify Admin GraphQL API
- [`templates/product-json-schema.json`](templates/product-json-schema.json) - Schema JSON estrito para saída de IA multimodal no cadastro
- [`templates/pdp-cro-checklist.md`](templates/pdp-cro-checklist.md) - Checklist de 20 pontos de CRO mobile, cart drawer e checkout
- [`templates/catalog-pipeline-flow.mermaid`](templates/catalog-pipeline-flow.mermaid) - Diagrama do pipeline completo de cadastro com IA

---

## Instalação

### Opção 1: CLI Universal (`npx skills`)
Funciona no Claude Code, Antigravity, Cursor, Codex e Gemini CLI:

```bash
npx skills add ericknas85/shopify-ai-ops-skills
```

### Opção 2: Instalação Manual / Local
```bash
git clone https://github.com/ericknas85/shopify-ai-ops-skills.git
cp -r shopify-ai-ops-skills/skills/* ~/.claude/skills/
```
- **Google Antigravity:** `~/.gemini/config/skills/`
- **Cursor:** `.cursor/skills/`
- **Gemini CLI:** `~/.gemini/skills/`

---

## Autor

Criado por **Erick Nascimento** - Especialista em IA Aplicada, Automação de Processos e Operações Digitais (mais de 11 anos em operações digitais; arquitetou em produção um pipeline Shopify Admin GraphQL + Make.com + Gemini + AppSheet que reduziu o tempo de cadastro em mais de 95%).

- Outros packs: [`ops-agent-skills`](https://github.com/ericknas85/ops-agent-skills) | [`whatsapp-ai-ops-skills`](https://github.com/ericknas85/whatsapp-ai-ops-skills)
- Portfólio: [ericknascimento.com](https://ericknascimento.com)
- LinkedIn: [linkedin.com/in/enascimento85](https://www.linkedin.com/in/enascimento85/)
- GitHub: [@ericknas85](https://github.com/ericknas85)

Se este pack acelerar a sua operação na Shopify ou melhorar a conversão da loja, considere deixar uma estrela no repositório!
