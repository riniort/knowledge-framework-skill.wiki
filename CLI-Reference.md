# CLI Reference

Commands below run from the repository root.

## Validate records

```bash
python skills/knowledge-framework-skill/scripts/validate_knowledge.py DATA.jsonl
```

Options:

- `--evidence-root PATH`: compare `content_hash` with each available `evidence_path`.
- `--require-evidence`: reject records without `evidence_path`; requires `--evidence-root`.

Exit code `0` means all records are valid. Exit code `1` reports line-specific errors.

## Audit relationships

```bash
python skills/knowledge-framework-skill/scripts/audit_relationships.py DATA.jsonl --fail-on-error
```

The command emits JSON containing `record_count`, `error_count`, and `errors`. Without `--fail-on-error`, findings are reported but the command exits successfully.

## Build an index

```bash
python skills/knowledge-framework-skill/scripts/build_index.py DATA.jsonl --output INDEX.json
```

The command first validates canonical records. It then writes deterministic UTF-8 JSON containing the canonical SHA-256, record count, sorted records, tokens, and postings.

## Search an index

```bash
python skills/knowledge-framework-skill/scripts/search_knowledge.py "QUERY" \
  --index INDEX.json \
  [--as-of YYYY-MM-DD] \
  [--domain DOMAIN]... \
  [--limit NUMBER] \
  [--include-ineligible]
```

The default index is `skills/knowledge-framework-skill/references/knowledge-index.json`. Build it before relying on the default path.

The output includes score components, eligibility, traceable citation fields, exclusion counts, and an evidence-sufficiency flag.

## Run the complete check

```bash
python skills/knowledge-framework-skill/scripts/quick_validate.py
```

This validates the empty production store, verifies synthetic evidence hashes, audits fixture relationships, builds and searches a temporary index, and runs regression tests.

## Compile check

```bash
python -m compileall -q skills/knowledge-framework-skill/scripts
```

Runtime dependencies are Python standard library only. CI currently uses Python 3.12.
