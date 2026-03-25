---
name: deep-research
description: >
  Conduct structured, multi-phase deep research on any topic. Use when asked to
  deep research a market, company, technology, competitive landscape, or any subject
  requiring synthesis of multiple web sources. Triggers include: "deep research",
  "deep dive", "market analysis", "competitive analysis",
  "find out everything about", or any request that requires searching multiple
  sources and synthesizing findings into a structured report. Also use when the
  user provides a research prompt or brief and expects comprehensive output. Do NOT start a deep research without asking the user first.
compatibility: Requires web search and web fetch tools, as well as access to other searchable knowledge bases. Works with any agent runtime that exposes these capabilities (Claude Code, custom harnesses, etc.).
metadata:
  author: nano256
  version: "0.1"
---

# Deep Research Skill

This skill executes structured, iterative research across web sources and
produces a synthesized report. It operates in five phases: scope, plan, execute,
synthesize, and refine.

## Configuration

The research process is controlled by a configuration block that can be provided
by the user or set to defaults. Parse it from the user's message if present,
otherwise use defaults:

```yaml
# Research configuration (defaults shown)
breadth: medium         # "narrow" (3-5 queries), "medium" (8-15), "wide" (20-30)
depth: medium           # "shallow" (1 search per point), "medium" (2-3), "deep" (5+)
max_iterations: 3       # gap-filling cycles before forcing synthesis
output_format: markdown # "markdown" or "json"
output_file: null       # path to write output; null = stdout only
```

If the user says "go deep" or "comprehensive", set breadth and depth to wide/deep.
If the user says "quick scan" or "fast", set breadth and depth to narrow/shallow.

## Phase 1: Scope

**Goal:** Understand exactly what the user wants to know and define the research
boundaries.

1. Read the user's research request carefully
2. Identify the **core question** — the single most important thing to answer
3. Identify **sub-questions** — 3-10 specific questions that must be answered
   to address the core question comprehensively
4. Identify **named entities** — every company, person, product, technology,
   regulation, or data source explicitly mentioned
5. Identify **implicit entities** — things not mentioned but obviously relevant
   (competitors, regulatory bodies, adjacent technologies)
6. Ask clarifying questions in case something is unclear

**Output:** A structured scope document (keep in working memory):

```
CORE QUESTION: [one sentence]
SUB-QUESTIONS:
  1. [question]
  2. [question]
  ...
NAMED ENTITIES: [list]
IMPLICIT ENTITIES: [list]
BOUNDARIES: [what is explicitly out of scope]
```

## Phase 2: Plan

**Goal:** Create a concrete, ordered research plan that maps sub-questions to
search strategies.

For each sub-question from Phase 1:

1. **Generate 2-4 search queries** — varied phrasing, specific terms, different
   angles. Prefer short queries (2-5 words). Include:
   - A direct query (e.g., "Anthropic pricing model")
   - A comparative query (e.g., "Anthropic vs competitors")
   - A source-specific query if relevant (e.g., "Anthropic Crunchbase funding")
2. **Identify high-value URLs** — if the user provided URLs or if you know
   specific authoritative sources (company websites, Crunchbase profiles,
   regulatory databases, pricing pages), list them for direct fetch
3. **Prioritize** — order research points so foundational context comes first
   (e.g., understand the market before analyzing individual players)
4. **Estimate effort** — based on `breadth` and `depth` config, decide how many
   queries to run per sub-question

See [references/search-strategy.md](references/search-strategy.md) if search results are thin or if researching a complex topic requiring multi-angle search approaches.

**Output:** A numbered research plan:

```
RESEARCH PLAN:
  1. [Sub-question] → queries: [...] | urls: [...] | priority: high
  2. [Sub-question] → queries: [...] | urls: [...] | priority: high
  ...
TOTAL ESTIMATED QUERIES: [number]
```

## Phase 3: Execute

**Goal:** Run the research plan, collecting and organizing findings.

Execute the plan point-by-point:

1. **For each research point**, run the planned searches and fetches
2. **For each result**, extract:
   - Key facts (with source URL for attribution)
   - Quantitative data (numbers, dates, prices — always note the source)
   - Quotes or specific claims worth attributing
   - Contradictions with previously collected information
   - New entities or leads discovered (companies, people, sources not in the
     original plan)
3. **Track coverage** — after each research point, note:
   - ✅ Fully answered
   - ⚠️ Partially answered (what's missing?)
   - ❌ Not answered (no relevant results found)
4. **Adapt in real time** — if a search reveals an important entity or angle
   not in the original plan, add it to the queue

### Search execution guidelines

- Start with broader queries, narrow down based on results
- When a search returns thin results, reformulate — don't repeat the same query
- Use web_fetch on specific URLs (company pages, pricing pages, docs) for
  detailed information that search snippets won't capture
- For company research: always try to fetch the company's own website, pricing
  page, about page, and any Crunchbase/LinkedIn profiles
- Cross-reference claims across sources — a single source is a data point,
  three sources confirming the same thing is a fact
- When you find conflicting information, note both versions with sources

### What to capture per source

```
SOURCE: [url]
DATE: [publication date if available]
KEY FACTS:
  - [fact 1]
  - [fact 2]
NUMBERS: [any quantitative data]
LEADS: [new entities/angles discovered]
CONFIDENCE: [high/medium/low based on source quality]
```

## Phase 4: Synthesize

**Goal:** Transform raw findings into a structured, coherent research output.

See [references/synthesis-guide.md](references/synthesis-guide.md) for detailed
synthesis instructions including structure templates and quality standards.

Core synthesis steps:

1. **Group findings** by theme, not by source — the output should read as
   analysis, not as a list of search results
2. **Resolve contradictions** — when sources disagree, present both views with
   attribution and your assessment of which is more credible (based on source
   quality, recency, and corroboration)
3. **Identify gaps** — what sub-questions remain unanswered or weakly answered?
4. **Draw connections** — what patterns emerge across sources? What do the
   findings imply beyond what any single source states?
5. **Assess confidence** — for each major claim or conclusion, note whether
   it's well-supported, partially supported, or speculative

## Phase 5: Refine (Gap-Filling Loop)

**Goal:** Fill remaining gaps through targeted follow-up research.

After initial synthesis:

1. Review the ⚠️ and ❌ items from Phase 3
2. For each gap, generate 2-3 new targeted queries — these should be different
   from the original queries (reword, try alternative sources, search for
   adjacent information that might contain the answer)
3. Execute the new queries
4. Integrate new findings into the synthesis
5. Repeat up to `max_iterations` times or until all critical gaps are filled

**Stop conditions:**
- All sub-questions answered at ✅ or ⚠️ (no ❌ remaining on critical questions)
- `max_iterations` reached
- Diminishing returns (new queries aren't producing new information)

## Output Format

### For `output_format: markdown`

See [references/output-template.md](references/output-template.md) for the
full template. Key requirements:

- Lead with an executive summary (3-5 sentences)
- Every factual claim must have a source URL
- Quantitative data in tables where appropriate
- A "Gaps & Limitations" section at the end listing what couldn't be determined
- A "Sources" section listing all URLs consulted

### For `output_format: json`

See [references/output-schema.md](references/output-schema.md) for the JSON
structure.

## Gotchas

- **Never present a single search result as definitive.** Cross-reference.
- **Funding amounts are frequently wrong on aggregator sites.** When possible,
  verify against primary sources (press releases, SEC filings, company blogs).
- **"No results" is a finding.** If a company has no Crunchbase, no press, no
  reviews — that itself is informative. Note it.
- **Pricing pages disappear.** If web_fetch on a pricing URL returns nothing
  useful, search for "[company] pricing" or check review sites (G2, Capterra)
  which often mention pricing.
- **Date your findings.** Web content ages. Always note when information was
  published if the date is available.
- **Beware SEO content.** Company blogs ranking for "[competitor] alternative"
  are marketing, not analysis. Weight primary sources and third-party coverage
  higher.
- **Search queries should be short.** 2-5 words perform much better than
  natural language questions. "Anthropic Claude pricing" not "What is the pricing
  model for Anthropic's Claude?"
