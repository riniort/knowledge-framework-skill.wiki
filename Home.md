# Knowledge Framework Skill — Developer Wiki

Knowledge Framework Skill is a domain-neutral framework for building evidence-backed knowledge bases for Codex. It provides deterministic Python tools and agent policies for validation, verification, publication, indexing, dated retrieval, relationship auditing, and citation-aware answers.

The framework does **not** train model weights. Its training lifecycle is:

> source discovery → rights checking → extraction → normalization → validation → source verification → independent AI cross-check → publication → indexing

## Core invariants

- The canonical store is UTF-8 JSONL and is the source of truth.
- An empty production store is valid and is the repository default.
- Generated indexes are disposable and reproducible.
- Review status and publication status are separate gates.
- Historical records remain available for dated queries.
- Supersession and record replacement have different meanings.
- Search fails closed when eligible evidence is absent.
- Runtime scripts use only the Python standard library.

## Start here

1. Read [[Architecture]] for components and data flow.
2. Read [[Record-Contract]] before creating records.
3. Follow [[Training-Pipeline]] to ingest or update knowledge.
4. Follow [[Inference-and-Search]] to retrieve and answer.
5. Use [[CLI-Reference]] for command details.
6. Run the checks in [[Testing-and-CI]] before contributing.

## Repository layout

```text
skills/knowledge-framework-skill/
├── SKILL.md
├── agents/openai.yaml
├── references/
│   ├── knowledge-records.jsonl
│   ├── knowledge-schema.md
│   └── workflow and policy references
└── scripts/
    ├── validate_knowledge.py
    ├── build_index.py
    ├── search_knowledge.py
    ├── audit_relationships.py
    ├── test_framework.py
    └── quick_validate.py
```

The authoritative implementation is on the repository's [`main` branch](https://github.com/riniort/knowledge-framework-skill/tree/main).
