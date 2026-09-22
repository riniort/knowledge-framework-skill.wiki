# Beginner Guide

This guide walks through the framework without requiring prior knowledge-base or search-engine experience.

## What you are building

The framework stores small, traceable **knowledge records**. Each record says:

- what the source claims;
- where the claim came from;
- when it applies;
- whether the source has been checked;
- whether the record is allowed to appear in normal search.

The framework does not modify model weights. “Training” means preparing and reviewing records before they become searchable.

## Prerequisites

- Git
- Python 3.10 or newer; CI uses Python 3.12
- A terminal opened at the repository root

Clone the project:

```bash
git clone https://github.com/riniort/knowledge-framework-skill.git
cd knowledge-framework-skill
```

No third-party Python packages are required.

## Step 1: Check the installation

Run the complete validation suite:

```bash
python skills/knowledge-framework-skill/scripts/quick_validate.py
```

The last line should be:

```text
quick_validate: all checks passed
```

The production store is intentionally empty. An empty result is a valid starting state, not an installation error.

## Step 2: Build your first index

Use the included fictional fixture so you do not need to create data yet:

```bash
python skills/knowledge-framework-skill/scripts/build_index.py \
  skills/knowledge-framework-skill/scripts/fixtures/synthetic-records.jsonl \
  --output sandbox-index.json
```

The command prints the index hash and the number of indexed records. Running the same command again against unchanged canonical bytes produces identical index bytes.

`sandbox-index.json` is generated data. Do not treat it as the source of truth or commit it as production knowledge.

## Step 3: Run dated searches

Search the fictional records as of 2021:

```bash
python skills/knowledge-framework-skill/scripts/search_knowledge.py \
  "blue-lantern" \
  --index sandbox-index.json \
  --as-of 2021-06-01
```

The result should select `synthetic.orbit-rule.v1`.

Search again as of 2024:

```bash
python skills/knowledge-framework-skill/scripts/search_knowledge.py \
  "blue-lantern" \
  --index sandbox-index.json \
  --as-of 2024-01-01
```

This time the result should select `synthetic.orbit-rule.v2`. The example demonstrates historical effective-date filtering and supersession.

## Step 4: Understand the two gates

Every record has two independent statuses:

| Question | Field | Typical progression |
| --- | --- | --- |
| How thoroughly was the evidence checked? | `review_status` | `candidate` → `unverified` → `source_verified` → `cross_checked` |
| May normal search return the record? | `publication_status` | `draft` → `published` or `withdrawn` |

A normal search returns only records that are both:

- `published`; and
- `source_verified` or `cross_checked`.

A structurally valid draft is therefore not automatically trusted or searchable.

## Step 5: Create a practice record

Do this in a separate sandbox or adopting project. Keep the reusable framework's production `knowledge-records.jsonl` empty.

Create `sandbox/source.txt` containing fictional evidence:

```text
The stellar watering interval begins on 2026-01-01.
```

Calculate its SHA-256 hash:

```bash
python -c "from pathlib import Path; import hashlib; p=Path('sandbox/source.txt'); print('sha256:'+hashlib.sha256(p.read_bytes()).hexdigest())"
```

Create `sandbox/records.jsonl` as one physical line, replacing `<HASH>` with the printed value:

```json
{"schema_version":1,"id":"practice.stellar-watering.v1","title":"Practice Stellar Watering Rule","domain":"stellar-gardening","source_type":"practice-note","authority":"Example Learning Lab","authority_rank":10,"source_url":"https://example.invalid/stellar-watering","locator":"Sentence 1","issued_at":null,"effective_from":"2026-01-01","effective_to":null,"retrieved_at":"2026-01-01","content_hash":"<HASH>","license":"CC0-1.0","summary":"Fictional practice guidance starts a stellar watering interval on 2026-01-01.","tags":["beginner","stellar-watering"],"review_status":"candidate","publication_status":"draft","evidence_path":"source.txt"}
```

Validate both the schema and local evidence bytes:

```bash
python skills/knowledge-framework-skill/scripts/validate_knowledge.py \
  sandbox/records.jsonl \
  --evidence-root sandbox \
  --require-evidence
```

Try changing one character in `content_hash` and run validation again. The validator should reject the record because the hash no longer matches the evidence bytes.

## Step 6: Verify before publishing

For a real source, manually confirm its authority, direct URL, exact locator, effective dates, license, inspected bytes, and agreement with the summary.

After completing source verification, change the record to include:

```json
"review_status":"source_verified",
"publication_status":"published",
"verified_at":"2026-01-01",
"verification_method":"Inspected the cited source bytes, locator, effective date, and summary."
```

Do not apply these statuses merely to make a test pass. They assert that the verification work actually occurred.

Run validation and the relationship audit:

```bash
python skills/knowledge-framework-skill/scripts/validate_knowledge.py sandbox/records.jsonl \
  --evidence-root sandbox --require-evidence

python skills/knowledge-framework-skill/scripts/audit_relationships.py \
  sandbox/records.jsonl --fail-on-error
```

## Step 7: Build and search your record

```bash
python skills/knowledge-framework-skill/scripts/build_index.py \
  sandbox/records.jsonl --output sandbox/index.json

python skills/knowledge-framework-skill/scripts/search_knowledge.py \
  "stellar watering" --index sandbox/index.json --as-of 2026-06-01
```

Inspect these output fields first:

- `evidence_sufficient`: whether eligible evidence was found;
- `results[].eligible`: whether each result passed every gate;
- `score_components`: relevance, authority, and review contributions;
- `citation`: the fields needed to trace the answer back to its source;
- `excluded`: counts explaining why other records were filtered.

## Step 8: Answer responsibly

When using search results, separate:

1. **Sourced facts** — directly supported claims with source and locator.
2. **Inference** — reasoning derived from those facts.
3. **Calculation** — formula, inputs, units, rounding, and assumptions.
4. **Uncertainty** — missing, conflicting, stale, or unresolved evidence.

If `evidence_sufficient` is false, do not guess. State what evidence is missing and fail closed.

## Common beginner mistakes

- Adding real domain data to the reusable framework repository.
- Treating a generated index as canonical data.
- Publishing a record because its JSON validates structurally.
- Confusing `retrieved_at` with `effective_from`.
- Using `cross_checked` for review performed by the original authoring agent.
- Deleting an older record instead of preserving it for historical queries.
- Using replacement links when the underlying rule actually changed, or supersession links for a mere record correction.
- Forgetting to record both directions of a relationship.

## Where to go next

- [[Architecture]] explains the components and trust boundaries.
- [[Record Contract|Record-Contract]] documents every required field.
- [[Training Pipeline|Training-Pipeline]] covers production ingestion.
- [[Inference and Search|Inference-and-Search]] explains eligibility and ranking.
- [[CLI Reference|CLI-Reference]] lists all command options.
- [[Testing and CI|Testing-and-CI]] explains regression coverage.
