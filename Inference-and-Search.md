# Inference and Search

## Query workflow

1. Identify the requested outcome and relevant date.
2. Extract named entities, domain clues, constraints, and material missing facts.
3. Select the smallest necessary scopes from domains and tags.
4. Search published, verified, date-applicable records.
5. Inspect the source, locator, effective interval, review trail, and relationships.
6. Resolve conflicts by applicability and evidence quality.
7. Fail closed if evidence is absent or unresolved.
8. Compose an answer that separates sourced facts, inference, calculation, and uncertainty.

## Search command

```bash
python skills/knowledge-framework-skill/scripts/search_knowledge.py "query terms" \
  --index INDEX.json \
  --as-of YYYY-MM-DD \
  --domain DOMAIN \
  --limit 10
```

`--domain` may be repeated. `--include-ineligible` is diagnostic only; returned records are marked with `eligible: false` when they fail normal gates.

## Eligibility gates

Normal search requires all of the following:

- `publication_status == published`
- `review_status` is `source_verified` or `cross_checked`
- the requested `--as-of` date lies inside the effective interval
- the requested domain matches when a domain filter is supplied
- query relevance is non-zero

If no result survives, `evidence_sufficient` is false and the response includes a fail-closed warning.

## Ranking

The score is the sum of:

- lexical token overlap and exact phrase match;
- record-provided `authority_rank`;
- review weight (`cross_checked` outranks `source_verified`).

Ranking supports discovery; it does not prove correctness or applicability.

## `--as-of` semantics

`--as-of` filters the subject matter's effective interval. It does not mean “known by” and does not filter `retrieved_at`, `verified_at`, or `cross_checked_at`. Apply a separate provenance cutoff when a user asks what evidence was available at a historical research date.

## Answer contract

- **Sourced facts:** cite record ID, title, authority, source URL, locator, and effective dates.
- **Inference:** state the reasoning bridge from evidence to conclusion.
- **Calculation:** show formula, inputs, units, rounding, and assumptions.
- **Uncertainty:** identify missing, conflicting, stale, or unresolved evidence.

Never cite the generated index as authority.
