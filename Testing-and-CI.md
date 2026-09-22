# Testing and CI

## Local validation

Run before every pull request:

```bash
python skills/knowledge-framework-skill/scripts/quick_validate.py
python -m compileall -q skills/knowledge-framework-skill/scripts
```

Run the regression module directly for detailed test names:

```bash
python skills/knowledge-framework-skill/scripts/test_framework.py
```

## Covered behaviors

The suite covers:

- empty production store validity;
- populated synthetic fixture validity;
- evidence-byte hash verification and mismatch rejection;
- malformed provenance, URL, locator, date, hash, and license rejection;
- status type safety and publication/review separation;
- deterministic index bytes;
- current and historical effective-date retrieval;
- draft/candidate filtering;
- fail-closed empty search;
- valid relationships;
- dangling and asymmetric link detection;
- invalid supersession chronology;
- schema failure before relationship auditing.

Synthetic evidence lives under `scripts/fixtures/`. It must remain separate from the empty production store.

## GitHub Actions

The `ci` workflow runs on pushes and pull requests with read-only repository permissions. It checks out the repository, installs Python 3.12, runs `quick_validate.py`, and compiles all scripts.

Workflow source: [`.github/workflows/ci.yml`](https://github.com/riniort/knowledge-framework-skill/blob/main/.github/workflows/ci.yml)

## Adding tests

Use `unittest` and temporary directories. Never mutate the production store or rely on network access. Add synthetic records and evidence only when they exercise a reusable framework behavior.

For every repaired failure mode, add a regression test that proves malformed input is rejected without a traceback.
