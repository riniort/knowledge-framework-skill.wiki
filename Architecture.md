# Architecture

## Components

| Component | Responsibility |
| --- | --- |
| Canonical JSONL | Stores normalized knowledge records; source of truth |
| Validator | Enforces schema, status gates, dates, provenance fields, rights metadata, and optional evidence hashes |
| Relationship audit | Detects dangling, asymmetric, and chronologically invalid links |
| Index builder | Produces a deterministic JSON search index from canonical records |
| Search tool | Filters and ranks records by scope, publication, review, effective date, lexical relevance, and authority |
| Agent policies | Define source selection, training, inference, answers, routing, and change monitoring |
| Regression suite | Exercises empty/populated stores, rejection paths, relationships, deterministic output, and dated search |

## Data flow

```text
source bytes
    │
    ▼
candidate JSONL ──► schema/evidence validation ──► relationship audit
                                                       │
                                                       ▼
                                             reviewed publication
                                                       │
                                                       ▼
canonical JSONL ──► deterministic index ──► gated search ──► cited answer
```

## Canonical versus generated data

`references/knowledge-records.jsonl` is canonical. The index contains embedded records, tokens, postings, record count, and a hash of the canonical bytes, but it is never an authority and must not be edited manually.

The default generated index path is `references/knowledge-index.json`; it is ignored by Git and should be rebuilt when canonical records change.

## Status model

`review_status` describes evidence quality:

- `candidate`
- `unverified`
- `source_verified`
- `cross_checked`

`publication_status` controls discoverability:

- `draft`
- `published`
- `withdrawn`

Only published records with `source_verified` or `cross_checked` review status are eligible in normal search.

Supersession is not a review status. A superseded record can remain verified and published so that an historical `--as-of` query can retrieve it within its effective interval.

## Determinism

The index builder sorts records by ID, deduplicates and sorts tokens, sorts posting keys, serializes JSON with sorted keys and fixed separators, and omits timestamps. The same canonical bytes therefore produce the same index bytes.

## Trust boundary

Structural validation does not prove that a remote source is reachable or authoritative. Publication requires source inspection and policy compliance outside the schema validator. When local inspected bytes exist, evidence-root validation can reproduce the recorded SHA-256 hash.
