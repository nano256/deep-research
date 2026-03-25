# Output Template: Markdown Format

Use this template for `output_format: markdown`. Adapt section headings to
match the research topic — these are structural guidelines, not rigid headers.

## Template

```markdown
# [Research Title]

> **Research date:** [date]
> **Core question:** [the core question from Phase 1]
> **Configuration:** breadth=[X], depth=[X], iterations=[X]

**Executive summary:** [3-5 sentences that directly answer the core question.
This should be the single most valuable paragraph in the document. A reader
who only reads this paragraph should walk away with the key insight.]

---

## [Section 1: Context/Background]

[Set the stage. Market size, key dynamics, relevant history. Only include
what's necessary to understand the analysis that follows.]

[Source: url]

## [Section 2-N: Core findings organized by theme]

[Each section addresses one major theme or sub-question. Within each section:]

[Key finding with attribution. Source: url]

[Supporting evidence or data. Source: url]

[If relevant, a comparison table:]

| Dimension | Entity A | Entity B | Entity C |
|-----------|----------|----------|----------|
| [metric]  | [value]  | [value]  | [value]  |
| [metric]  | [value]  | [value]  | [value]  |

[Analysis — what the data means, not just what it says]

## [Final analytical section: "So what?" / Strategic implications]

[The higher-order conclusions. What patterns emerge? What's likely to happen?
What should the reader do with this information? This is where the research
becomes genuinely valuable vs. a collection of facts.]

---

## Gaps & limitations

[Be explicit about what couldn't be determined:]

- **[Topic]:** [What's missing and why — e.g., "Pricing not publicly available;
  company uses sales-led model"]
- **[Topic]:** [What's uncertain — e.g., "Funding amount varies across sources;
  Crunchbase says X, press release says Y"]
- **[Topic]:** [What needs further research — e.g., "Customer retention rates
  not available from public sources; would require direct interviews"]

## Methodology

[Brief description of research approach:]

- **Queries executed:** [approximate number]
- **Sources consulted:** [approximate number]
- **Gap-filling iterations:** [number]
- **Mode:** [autonomous/interactive]

## Sources

[All URLs consulted, deduplicated, grouped by topic or entity:]

### [Entity/Topic 1]
- [url] — [brief description of what was found]
- [url] — [brief description]

### [Entity/Topic 2]
- [url] — [brief description]
- [url] — [brief description]
```

## Formatting guidelines

- **Tables** for any comparison across 3+ entities on 3+ dimensions
- **Bold** for key findings within paragraphs (sparingly)
- **Source attribution** inline: either "[Source: url]" or "(source)" at end of claim
- **No bullet-point walls** — use prose for analysis, bullets only for lists
  of discrete items (companies, features, sources)
- **Quantitative data** always with context: "€50M (representing ~2% of the
  total market)" not just "€50M"
