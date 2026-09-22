# Contributing

## Development rules

- Keep the framework domain-neutral.
- Keep `references/knowledge-records.jsonl` empty in this reusable repository.
- Put only fictional synthetic data in fixtures.
- Use the Python standard library unless the project contract changes explicitly.
- Do not hard-code domain or source-type enums into search.
- Preserve review/publication separation and fail-closed behavior.
- Preserve historical records required for as-of queries.
- Distinguish supersession from record replacement.
- Preserve Apache-2.0 attribution for adapted implementation material.

Do not commit generated indexes, downloaded documents, crawl manifests, caches, temporary files, or domain-specific knowledge.

## Change workflow

1. Update implementation and relevant policy references together.
2. Add or update synthetic regression coverage.
3. Run:

   ```bash
   python skills/knowledge-framework-skill/scripts/quick_validate.py
   python -m compileall -q skills/knowledge-framework-skill/scripts
   ```

4. Confirm `knowledge-records.jsonl` remains empty.
5. Review `git diff --check` and scan for generated artifacts or secrets.
6. Submit a focused pull request explaining behavioral and schema effects.

## Compatibility considerations

Changing required fields, status names, relationship semantics, index format, scoring, or date behavior may break adopting projects. Treat such changes as schema or behavioral migrations and document them explicitly.

## Key source files

- [Skill workflow](https://github.com/riniort/knowledge-framework-skill/blob/main/skills/knowledge-framework-skill/SKILL.md)
- [Knowledge schema](https://github.com/riniort/knowledge-framework-skill/blob/main/skills/knowledge-framework-skill/references/knowledge-schema.md)
- [Validator](https://github.com/riniort/knowledge-framework-skill/blob/main/skills/knowledge-framework-skill/scripts/validate_knowledge.py)
- [Index builder](https://github.com/riniort/knowledge-framework-skill/blob/main/skills/knowledge-framework-skill/scripts/build_index.py)
- [Search tool](https://github.com/riniort/knowledge-framework-skill/blob/main/skills/knowledge-framework-skill/scripts/search_knowledge.py)
- [Relationship audit](https://github.com/riniort/knowledge-framework-skill/blob/main/skills/knowledge-framework-skill/scripts/audit_relationships.py)
