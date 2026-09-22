# Record Contract

Store one JSON object per UTF-8 JSONL line. Blank lines are ignored and an empty file is valid.

## Required fields

| Field | Requirement |
| --- | --- |
| `schema_version` | Integer `1` |
| `id` | Stable lowercase ID matching `[a-z0-9][a-z0-9._-]*` |
| `title` | Non-empty string |
| `domain` | Extensible lowercase scope string |
| `source_type` | Extensible lowercase source-class string |
| `authority` | Issuer or source owner |
| `authority_rank` | Integer from 0 through 100 |
| `source_url` | Absolute HTTP(S) URL |
| `locator` | Exact section, paragraph, page, timestamp, row, or equivalent |
| `issued_at` | ISO date or `null` |
| `effective_from` | ISO date or `null` |
| `effective_to` | ISO date or `null` |
| `retrieved_at` | ISO date |
| `content_hash` | `sha256:` followed by 64 lowercase hex digits |
| `license` | SPDX ID, documented public-document rule, or `link-only` |
| `summary` | Independently authored factual summary |
| `tags` | Unique non-empty strings sorted case-insensitively |
| `review_status` | Review state |
| `publication_status` | Publication state |

Published records must be `source_verified` or `cross_checked`.

## Verification fields

`source_verified` and `cross_checked` records require:

- `verified_at`
- `verification_method`

`cross_checked` records additionally require:

- `cross_check_agent`
- `cross_checked_at`
- `cross_check_method`
- `cross_check_findings`

An AI cross-check is an independent evidence recheck, not professional approval.

## Relationship fields

The optional arrays are:

- `supersedes` / `superseded_by`: substantive content changes across effective periods.
- `replaces_records` / `replaced_by`: corrections, duplicate removal, or stronger provenance without implying a change in the underlying rule.

Every relationship must be recorded symmetrically. Supersession requires the older record's `effective_to` to precede the newer record's `effective_from`. Replacement retrieval chronology must not run backwards.

## Optional evidence path

During training, `evidence_path` may refer to inspected bytes under a controlled evidence root. Validate them with:

```bash
python skills/knowledge-framework-skill/scripts/validate_knowledge.py DATA.jsonl \
  --evidence-root EVIDENCE_ROOT \
  --require-evidence
```

The tool rejects path traversal and hash mismatches. Do not commit downloaded production evidence to this reusable framework.

## Date semantics

Effective dates describe subject-matter applicability. They are not retrieval, verification, or cross-check dates. Unknown dates remain `null`; do not infer them from filenames, signature dates, or retrieval dates.

See the canonical [schema policy](https://github.com/riniort/knowledge-framework-skill/blob/main/skills/knowledge-framework-skill/references/knowledge-schema.md).
