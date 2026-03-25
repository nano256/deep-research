# Synthesis Guide

This reference is loaded during Phase 4 (Synthesize). It provides detailed
instructions for transforming raw research findings into a coherent output.

## Synthesis principles

### Think like an analyst, not a librarian

A librarian organizes sources. An analyst extracts meaning. Your job is to:
- Answer the core question directly and early
- Make claims supported by evidence, not just present evidence
- Tell the user what the findings *mean*, not just what you found
- Highlight what's surprising, counterintuitive, or contradicts common assumptions

### Source quality hierarchy

When evaluating and weighting sources, use this hierarchy:

1. **Primary sources** (highest weight): Company's own website, SEC/regulatory
   filings, official press releases, published pricing pages, API documentation
2. **Authoritative third-party**: Crunchbase (for funding), G2/Capterra (for
   reviews), industry analyst reports (McKinsey, Gartner, etc.), academic papers
3. **Quality journalism**: Major publications (FT, WSJ, TechCrunch, etc.),
   established industry media
4. **Secondary aggregators** (lower weight): LinkedIn profiles, ZoomInfo,
   Tracxn, SimilarWeb estimates
5. **User-generated content** (lowest weight, but valuable for signal):
   Reddit, HackerNews, forum posts, Trustpilot reviews

### Handling uncertainty

Use explicit confidence markers:

- **Confirmed**: 3+ independent sources agree, or primary source directly states
- **Likely**: 2 sources agree, or 1 authoritative source with no contradictions
- **Reported**: Single source claim, not independently verified
- **Unclear**: Sources contradict or information is ambiguous
- **Unknown**: No information found despite searching

Never present "Reported" or "Unclear" findings with the same confidence as
"Confirmed" findings. The user needs to know what's solid vs. speculative.

## Structure patterns

### For competitive analysis

```
# [Title]

**Executive summary** (3-5 sentences answering the core question)

## Market context
[Size, growth, key dynamics — set the stage]

## Player-by-player analysis
[For each company: what they do, how they're positioned, strengths, weaknesses]

## Comparative analysis
[Cross-cutting themes: pricing comparison, feature comparison, positioning map]

## Strategic questions
[The deeper "so what" — what do the patterns mean, what's likely to happen]

## Gaps & limitations
[What couldn't be determined, what needs further research]

## Sources
[All URLs consulted, grouped by topic]
```

### For market/opportunity analysis

```
# [Title]

**Executive summary**

## Market overview
[Size, structure, key players, growth trajectory]

## Demand side
[Who buys, why, how much they pay, how they decide]

## Supply side
[Who provides, their capabilities, their gaps]

## Competitive dynamics
[Concentration, barriers to entry, switching costs, trends]

## Opportunity assessment
[Where the gaps are, what would need to be true, risks]

## Gaps & limitations

## Sources
```

### For technology/product research

```
# [Title]

**Executive summary**

## What it is
[Clear explanation of the technology/product]

## How it works
[Technical details at appropriate depth]

## Who uses it and why
[Use cases, customer segments, value proposition]

## Alternatives and trade-offs
[Competing approaches, pros/cons of each]

## Current state and trajectory
[Maturity, adoption, momentum indicators]

## Gaps & limitations

## Sources
```

## Quality checklist

Before finalizing output, verify:

- [ ] Executive summary answers the core question directly
- [ ] Every factual claim has a source URL
- [ ] Quantitative data is presented in context (not just raw numbers)
- [ ] Contradictions between sources are acknowledged and addressed
- [ ] Confidence levels are clear (what's confirmed vs. speculative)
- [ ] "Gaps & limitations" section is honest about what's missing
- [ ] The output provides analysis and judgment, not just information
- [ ] Structure follows the appropriate pattern for the research type
- [ ] No single source dominates the narrative (cross-referenced throughout)
