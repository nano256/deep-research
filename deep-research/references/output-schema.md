# Output Template: JSON Format

Use this structure for `output_format: json`. All fields are required unless
marked optional.

## Schema

```json
{
  "metadata": {
    "title": "string — research title",
    "date": "string — ISO date",
    "core_question": "string — the core question from Phase 1",
    "config": {
      "mode": "autonomous | interactive",
      "breadth": "narrow | medium | wide",
      "depth": "shallow | medium | deep",
      "max_iterations": "integer",
      "iterations_used": "integer"
    },
    "stats": {
      "queries_executed": "integer",
      "sources_consulted": "integer",
      "unique_domains": "integer"
    }
  },
  "executive_summary": "string — 3-5 sentences answering the core question",
  "sub_questions": [
    {
      "question": "string",
      "status": "answered | partially_answered | unanswered",
      "confidence": "confirmed | likely | reported | unclear | unknown",
      "answer": "string — synthesized answer",
      "sources": ["url1", "url2"]
    }
  ],
  "entities": [
    {
      "name": "string",
      "type": "company | person | product | regulation | technology | other",
      "summary": "string — what was found about this entity",
      "data": {
        "key": "value — structured data points (funding, pricing, etc.)"
      },
      "sources": ["url1", "url2"]
    }
  ],
  "findings": [
    {
      "theme": "string — thematic grouping",
      "claims": [
        {
          "claim": "string — a specific factual claim",
          "confidence": "confirmed | likely | reported | unclear",
          "sources": ["url1", "url2"],
          "contradicted_by": "string | null — note if other sources disagree"
        }
      ],
      "analysis": "string — what the claims mean taken together"
    }
  ],
  "strategic_implications": "string — higher-order conclusions and recommendations",
  "gaps": [
    {
      "topic": "string",
      "description": "string — what's missing and why",
      "severity": "critical | important | minor"
    }
  ],
  "sources": [
    {
      "url": "string",
      "domain": "string",
      "title": "string | null",
      "date_accessed": "string — ISO date",
      "date_published": "string | null",
      "relevance": "string — brief note on what this source contributed"
    }
  ]
}
```

## Notes

- The `entities` array should capture structured data about every company,
  product, or named entity researched. This makes the output machine-readable
  for downstream processing.
- The `findings` array groups claims by theme (not by source). Each claim
  links back to its sources.
- `confidence` levels follow the same hierarchy defined in the synthesis guide:
  confirmed > likely > reported > unclear > unknown.
- The `gaps` array should be honest — this is one of the most valuable parts
  of the output for the user.
