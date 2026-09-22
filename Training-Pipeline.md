# Training Pipeline

## 1. Define project policy

Define the domain vocabulary and authority-ranking policy in the adopting project. The framework intentionally does not hard-code domain or source-type enums.

## 2. Discover sources and check rights

Prefer the highest-authority source appropriate to the claim. Record rights before extracting content. `link-only` allows independently authored metadata and a link, not copied source material.

## 3. Normalize candidates

Write one UTF-8 JSON object per line. Begin with `publication_status: draft` and an appropriate review state. Keep the summary independently authored and provide an exact locator.

## 4. Validate structure and evidence bytes

```bash
python skills/knowledge-framework-skill/scripts/validate_knowledge.py DATA.jsonl
```

When inspected bytes are local:

```bash
python skills/knowledge-framework-skill/scripts/validate_knowledge.py DATA.jsonl \
  --evidence-root EVIDENCE_ROOT \
  --require-evidence
```

Schema validity alone is not permission to publish.

## 5. Verify sources

Directly inspect the source and confirm:

- authority and URL;
- exact locator;
- applicable dates and scope;
- content hash;
- license or rights basis;
- agreement between source and summary.

Record `verified_at` and `verification_method` before assigning `source_verified`.

## 6. Cross-check independently

A different AI agent may re-fetch or inspect the evidence and re-derive the finding without relying on the author's conclusion. Record its identity, date, method, and findings before assigning `cross_checked`.

## 7. Audit relationships

```bash
python skills/knowledge-framework-skill/scripts/audit_relationships.py DATA.jsonl --fail-on-error
```

Resolve dangling, asymmetric, and chronological errors before publication.

## 8. Publish and index

Promote only eligible records to `publication_status: published`, then build the index:

```bash
python skills/knowledge-framework-skill/scripts/build_index.py DATA.jsonl --output INDEX.json
```

Retain the canonical JSONL. Treat the index as disposable.

## Updating existing knowledge

- Use **replacement** when fixing an error, removing duplication, or improving provenance.
- Use **supersession** for a substantive change across effective periods.
- Close the older effective interval but retain the record for historical queries.
- Withdraw records that must not be discoverable while preserving their audit trail.
- Rebuild the index after any canonical change.
