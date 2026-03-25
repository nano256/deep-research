# Search Strategy Reference

Load this reference if search results are thin or if researching a complex
topic requiring multi-angle search approaches.

## Query formulation

### Core principle: short, specific, varied

Bad queries (too long, natural language):
- "What is the pricing model used by Anthropic for their models"
- "How much venture capital funding has OpenAI raised and from which investors?"

Good queries (short, keyword-focused):
- "ChatGPT pricing"
- "Claude plans cost"
- "OpenAI funding Crunchbase"
- "Anthropic Series A investors"

### Query variation strategies

For any given research point, vary queries across these dimensions:

**By specificity:**
- Broad: "B2B SaaS market Europe"
- Medium: "ERP SaaS companies revenue 2024"
- Narrow: "Salesforce new clients UK 2025"

**By source type:**
- Company: "[company] pricing" or "[company] about"
- Financial: "[company] Crunchbase" or "[company] funding round"
- Reviews: "[company] G2 review" or "[company] Capterra"
- News: "[company] TechCrunch" or "[company] announcement 2024"
- Technical: "[company] API documentation" or "[company] data sources"

**By angle:**
- Direct: "[company name]"
- Comparative: "[company] vs [competitor]"
- Category: "[company] alternatives"
- Problem: "[pain point company solves]"

**By recency:**
- Include year for fast-moving topics: "B2B SaaS market Europe 2026"
- Omit year for evergreen facts: "ENTSO-E transparency platform API"

## Search patterns for common research types

### Company research

For each company, systematically search:
1. Company website (fetch directly)
2. Pricing page (fetch directly if URL known, else search "[company] pricing")
3. About/team page (fetch directly)
4. Crunchbase profile ("[company] Crunchbase")
5. LinkedIn ("[company] LinkedIn employees")
6. Recent news ("[company] funding" or "[company] launch" or "[company] 2025")
7. Reviews ("[company] review G2" or "[company] Capterra")
8. Customer testimonials ("[company] case study" or "[company] customer")

### Market research

1. Market sizing: "[market] market size" and "[market] TAM"
2. Growth: "[market] growth forecast" and "[market] CAGR"
3. Reports: "[market] McKinsey report" or "[market] Gartner"
4. Regulation: "[market] EU regulation" or "[market] directive"
5. Trends: "[market] trends 2025" or "[market] outlook"
6. Players: "[market] companies" or "[market] startups" or "[market] landscape"

### Pricing research

Pricing is often the hardest to find. Try in order:
1. Direct pricing page: "[company]/pricing" URL
2. Search: "[company] pricing plans"
3. Review sites: "[company] pricing G2" (reviewers often mention pricing)
4. Comparison sites: "[company] vs [competitor] pricing"
5. Old pricing: "site:web.archive.org [company] pricing" (sometimes cached)
6. Inferred: "[company] enterprise" or "[company] free trial" (reveals model)

### Regulatory research

1. Official source: search for the regulation by name/number
2. Explainer: "[regulation] explained" or "[regulation] summary"
3. Timeline: "[regulation] implementation date" or "[regulation] deadline"
4. Impact: "[regulation] impact [industry]"
5. Compliance: "[regulation] compliance requirements"

## When searches fail

If initial queries return nothing useful:

1. **Broaden**: remove specific terms, search the category instead of the entity
2. **Rephrase**: use synonyms or alternative names (the market may use different
   terminology than your query)
3. **Change language**: for European topics, try searching in the local language
   (German, French, Dutch) — many sources aren't in English
4. **Go indirect**: search for adjacent entities that might mention the target
   (e.g., search a competitor's name — they may have a comparison page)
5. **Try fetching directly**: if you suspect a URL exists (e.g., company
   website), try fetching it even without a search result confirming it
6. **Accept the gap**: after 3 different query formulations with no results,
   mark it as a gap and move on. "No results found" is itself a data point.

## Source credibility signals

**Positive signals:**
- Primary source (company's own site, official filings)
- Named author with credentials
- Specific numbers with methodology
- Recent publication date
- Cross-referenced by other sources

**Negative signals:**
- SEO-optimized content farms
- No author, no date
- Vague claims without specifics
- "[Company] alternatives" pages written by competitors
- Aggregator sites with no original reporting
- Content that reads like it was AI-generated for SEO
