# Beginner Guide

This guide assumes you have never built a knowledge base, used JSONL, or worked with a search index. It explains both the commands and the reasons behind them.

You will begin with the included fictional data, then create a complete practice record, validate it, observe why a draft is hidden, publish it, build an index, and retrieve it with a dated query.

## What this project does

Knowledge Framework Skill helps an AI agent use a controlled collection of evidence.

Each knowledge record answers questions such as:

- What does the source say?
- Who issued the source?
- Where exactly in the source is the relevant statement?
- When does the statement apply?
- Has anyone checked the source?
- Is the record allowed to appear in normal search?
- Has another record replaced or superseded it?

The framework does **not** change or train model weights. In this project, “training” means preparing evidence through a controlled workflow:

> discover → check rights → extract → normalize → validate → verify → cross-check → publish → index

## What you will learn

By the end of this guide, you will be able to:

1. Open a terminal in the project directory.
2. Run the complete validation suite.
3. Explain the difference between canonical records and an index.
4. Read a JSONL knowledge record.
5. Create a fictional candidate record with a reproducible hash.
6. Validate its structure and evidence bytes.
7. Understand why a draft record is not searchable.
8. Promote a verified practice record to published status.
9. Build and search a deterministic index.
10. Understand effective dates, citations, supersession, replacement, and fail-closed behavior.

---

# Part 1: Essential concepts

## Repository

A repository is a project folder managed by Git. It contains source code, documentation, tests, and history.

The repository URL is:

```text
https://github.com/riniort/knowledge-framework-skill
```

## Terminal

A terminal is a text-based way to run commands.

- On Windows, use PowerShell, Windows Terminal, or the terminal in your editor.
- On macOS, use Terminal.
- On Linux, use your preferred terminal application.

Every command in this guide assumes the terminal's current directory is the repository root—the folder containing `README.md`, `LICENSE`, and `skills/`.

You can display the current directory with:

```bash
pwd
```

In PowerShell, this also works:

```powershell
Get-Location
```

## Python script

A Python script is a `.py` file containing instructions executed by Python.

This project uses the Python standard library only. You do not need to install packages with `pip`.

## JSON

JSON represents structured data with names and values:

```json
{
  "title": "Example record",
  "authority_rank": 50,
  "tags": ["example", "learning"]
}
```

JSON uses strict syntax:

- names and string values use double quotes;
- commas separate fields;
- arrays use square brackets;
- objects use braces;
- dates are strings, not special date objects;
- `null` represents an intentionally absent value.

## JSONL

JSONL means JSON Lines. Each physical line is one complete JSON object.

```text
{"id":"record.one", ...}
{"id":"record.two", ...}
```

Do not format one JSONL record across multiple lines. A regular `.json` file and a `.jsonl` file are not interchangeable.

## Canonical store

The canonical store is the authoritative collection of normalized knowledge records.

In the reusable framework it is:

```text
skills/knowledge-framework-skill/references/knowledge-records.jsonl
```

This file intentionally starts empty. Do not add real domain knowledge to it when developing the reusable framework. An adopting project should maintain its own canonical store.

## Evidence

Evidence is the source material inspected to support a record. It may be an official web page, document, dataset row, standard paragraph, video timestamp, or other traceable source.

The record stores metadata about that evidence. The generated index is not evidence.

## Provenance

Provenance describes where information came from and how it was handled. Important provenance fields include:

- source URL;
- source authority;
- exact locator;
- retrieval date;
- content hash;
- license or rights basis;
- verification method.

## Locator

A locator tells another person exactly where to find the supporting material. Examples include:

- `Section 4.1`
- `Paragraph 17`
- `Page 38`
- `Rows 120-126`
- `Timestamp 00:04:12`

“Homepage” or “entire document” is usually too vague.

## Content hash

A SHA-256 hash is a fingerprint calculated from exact bytes. If one byte changes, the hash changes.

The framework stores hashes in this format:

```text
sha256:0123456789abcdef...
```

The hash proves which bytes were inspected. It does not by itself prove that those bytes are authoritative or correctly interpreted.

## Effective date

An effective date describes when the subject matter applies.

It is different from:

- `issued_at`: when the source was issued;
- `retrieved_at`: when you obtained it;
- `verified_at`: when you checked it;
- `cross_checked_at`: when an independent AI rechecked it.

## Index

An index is a generated search structure derived from canonical records. It contains tokens and postings that make retrieval easier.

You can always rebuild it, so:

- do not edit it manually;
- do not cite it as authority;
- do not treat it as canonical data.

## Fail closed

Fail closed means returning no definitive answer when acceptable evidence is missing.

The framework should not guess simply because a query was asked. If no published, verified, date-applicable record matches, search returns `evidence_sufficient: false`.

---

# Part 2: Install and inspect the project

## Step 1: Check Git and Python

Run:

```bash
git --version
python --version
```

You should see version numbers. Python 3.10 or newer is recommended; CI uses Python 3.12.

If `python` is not found on Windows, try:

```powershell
py --version
```

If `py` works, you may replace `python` with `py` in the commands below.

## Step 2: Clone the repository

Choose a parent folder, then run:

```bash
git clone https://github.com/riniort/knowledge-framework-skill.git
cd knowledge-framework-skill
```

Confirm that you are in the correct folder:

```bash
git status
```

You should see the `main` branch and no unexpected changes.

## Step 3: Understand the important folders

```text
knowledge-framework-skill/
├── README.md
├── PROJECT.md
├── .github/workflows/ci.yml
└── skills/knowledge-framework-skill/
    ├── SKILL.md
    ├── agents/openai.yaml
    ├── references/
    │   ├── knowledge-records.jsonl
    │   ├── knowledge-schema.md
    │   ├── source-policy.md
    │   ├── training-workflow.md
    │   ├── inference-workflow.md
    │   └── answer-policy.md
    └── scripts/
        ├── validate_knowledge.py
        ├── audit_relationships.py
        ├── build_index.py
        ├── search_knowledge.py
        ├── quick_validate.py
        ├── test_framework.py
        └── fixtures/
```

`SKILL.md` tells Codex how to choose and execute workflows. The files under `references/` contain detailed policies loaded only when needed. The files under `scripts/` perform deterministic operations.

---

# Part 3: Run the existing framework

## Step 4: Run all checks

From the repository root, run:

```bash
python skills/knowledge-framework-skill/scripts/quick_validate.py
```

Expected categories include:

```text
PASS  empty production store
PASS  synthetic fixture and evidence hashes
PASS  synthetic relationships
PASS  deterministic index build
PASS  dated search
PASS  regression tests
quick_validate: all checks passed
```

What these checks mean:

- **empty production store**: zero production records are valid;
- **synthetic fixture and evidence hashes**: the fictional examples match their local evidence bytes;
- **synthetic relationships**: relationship links are symmetric and chronological;
- **deterministic index build**: the fixture can be indexed reproducibly;
- **dated search**: effective-date filtering returns an eligible record;
- **regression tests**: known success and failure cases behave as expected.

If a check fails, read the first `FAIL` line and the error text below it. Do not continue to publication until all failures are understood.

## Step 5: Build an index from fictional data

Run this as one line:

```bash
python skills/knowledge-framework-skill/scripts/build_index.py skills/knowledge-framework-skill/scripts/fixtures/synthetic-records.jsonl --output sandbox-index.json
```

The fixture contains fictional “orbital gardening” records. It is deliberately unrelated to a real professional domain.

The command should report:

- the output path;
- a SHA-256 hash of the generated index;
- a record count.

Run the command a second time. With unchanged input, the index hash should remain the same.

## Step 6: Search two different dates

Search as of 2021:

```bash
python skills/knowledge-framework-skill/scripts/search_knowledge.py "blue-lantern" --index sandbox-index.json --as-of 2021-06-01
```

The eligible result should be:

```text
synthetic.orbit-rule.v1
```

Search as of 2024:

```bash
python skills/knowledge-framework-skill/scripts/search_knowledge.py "blue-lantern" --index sandbox-index.json --as-of 2024-01-01
```

The eligible result should now be:

```text
synthetic.orbit-rule.v2
```

Why the result changes:

- V1 applies from 2020-01-01 through 2021-12-31.
- V2 applies from 2022-01-01 onward.
- V2 supersedes V1.
- V1 remains stored so historical queries can still find it.

## Step 7: Read the search output

The output is JSON. Focus on these fields first:

| Field | Meaning |
| --- | --- |
| `query` | Search text received by the tool |
| `as_of` | Effective date used for filtering |
| `count` | Number of returned results |
| `evidence_sufficient` | Whether at least one eligible result was found |
| `results` | Ranked matching records |
| `score_components.relevance` | Token and phrase match contribution |
| `score_components.authority` | Project-assigned authority rank |
| `score_components.review` | Review-quality contribution |
| `citation` | Traceable fields for an answer |
| `excluded` | Counts explaining why records were filtered |
| `warning` | Fail-closed message when no result is eligible |

The score ranks candidates. A high score does not prove that a record is correct.

---

# Part 4: Create your first record safely

This section creates fictional practice data under `sandbox/`. Do not place it in the reusable production store.

## Step 8: Create the sandbox generator

Create a folder named `sandbox` in the repository root.

Inside it, create a file named `create_practice_record.py` with this content:

```python
from pathlib import Path
import hashlib
import json

root = Path(__file__).resolve().parent
evidence_dir = root / "evidence"
evidence_dir.mkdir(parents=True, exist_ok=True)

evidence = evidence_dir / "stellar-watering.txt"
source_text = "The stellar watering interval begins on 2026-01-01."
evidence.write_text(source_text, encoding="utf-8", newline="\n")

content_hash = "sha256:" + hashlib.sha256(evidence.read_bytes()).hexdigest()

record = {
    "schema_version": 1,
    "id": "practice.stellar-watering.v1",
    "title": "Practice Stellar Watering Rule",
    "domain": "stellar-gardening",
    "source_type": "practice-note",
    "authority": "Example Learning Lab",
    "authority_rank": 10,
    "source_url": "https://example.invalid/stellar-watering",
    "locator": "Sentence 1",
    "issued_at": None,
    "effective_from": "2026-01-01",
    "effective_to": None,
    "retrieved_at": "2026-01-01",
    "content_hash": content_hash,
    "license": "CC0-1.0",
    "summary": "Fictional practice guidance starts a stellar watering interval on 2026-01-01.",
    "tags": ["beginner", "stellar-watering"],
    "review_status": "candidate",
    "publication_status": "draft",
    "evidence_path": "evidence/stellar-watering.txt",
}

output = root / "records.jsonl"
output.write_text(
    json.dumps(record, ensure_ascii=False, sort_keys=True) + "\n",
    encoding="utf-8",
    newline="\n",
)

print(f"Created: {output}")
print(f"Evidence hash: {content_hash}")
```

Run it:

```bash
python sandbox/create_practice_record.py
```

It creates:

```text
sandbox/
├── create_practice_record.py
├── records.jsonl
└── evidence/
    └── stellar-watering.txt
```

The script generates the hash from the exact source bytes, so you do not need to type the hash manually.

## Step 9: Understand every record field

The generated record contains:

- `schema_version`: which record contract version is used.
- `id`: a stable machine-readable identifier.
- `title`: a human-readable label.
- `domain`: a project-defined scope. The search engine does not hard-code domain names.
- `source_type`: a project-defined source classification.
- `authority`: who issued or owns the source.
- `authority_rank`: the adopting project's relative 0–100 authority score.
- `source_url`: the direct source URL. `.invalid` is used here because this is fictional.
- `locator`: the exact position supporting the summary.
- `issued_at`: source issue date, if known.
- `effective_from` and `effective_to`: subject-matter applicability interval.
- `retrieved_at`: when the source was obtained.
- `content_hash`: SHA-256 of the inspected bytes.
- `license`: the rights basis for using the source.
- `summary`: an independently written statement of relevant content.
- `tags`: normalized discovery terms, unique and sorted case-insensitively.
- `review_status`: evidence-review progress.
- `publication_status`: whether normal search may return the record.
- `evidence_path`: local path used to reproduce the hash during training.

## Step 10: Validate the candidate and evidence bytes

Run:

```bash
python skills/knowledge-framework-skill/scripts/validate_knowledge.py sandbox/records.jsonl --evidence-root sandbox --require-evidence
```

Expected result:

```text
valid: 1 record(s), sha256:...
```

Two different hashes appear in this workflow:

- `content_hash` identifies the source evidence bytes.
- the hash printed by the validator identifies the complete JSONL file bytes.

They are not expected to match.

## Step 11: Observe a controlled failure

Open `sandbox/evidence/stellar-watering.txt` and add one character. Do not regenerate the record.

Run validation again. It should fail with a message similar to:

```text
content_hash does not match evidence bytes
```

This demonstrates that the record refers to different bytes than the file currently contains.

Run the generator again to restore matching evidence and record bytes:

```bash
python sandbox/create_practice_record.py
```

Then rerun validation and confirm success.

## Step 12: Audit relationships

Even a single record should pass the relationship audit:

```bash
python skills/knowledge-framework-skill/scripts/audit_relationships.py sandbox/records.jsonl --fail-on-error
```

Expected structure:

```json
{
  "error_count": 0,
  "errors": [],
  "record_count": 1
}
```

## Step 13: See the publication gate fail closed

Build an index from the draft candidate:

```bash
python skills/knowledge-framework-skill/scripts/build_index.py sandbox/records.jsonl --output sandbox/index.json
```

Search it:

```bash
python skills/knowledge-framework-skill/scripts/search_knowledge.py "stellar watering" --index sandbox/index.json --as-of 2026-06-01
```

The record exists in the index, but normal search should return no result because it is still:

```json
"review_status": "candidate",
"publication_status": "draft"
```

Look for:

```json
"evidence_sufficient": false
```

This is expected. Structural validation does not automatically make evidence trustworthy or publishable.

---

# Part 5: Verify and publish the practice record

## Step 14: Understand source verification

For a real record, source verification means directly checking all of the following:

1. The URL points to the intended source.
2. The named authority actually issued or owns the source.
3. The locator identifies the supporting content precisely.
4. The content hash represents the inspected bytes.
5. The summary agrees with the source without adding unsupported claims.
6. Effective dates are supported rather than guessed.
7. The license or rights basis permits the chosen use.
8. Scope and exceptions match the intended application.

The practice source is fictional and local. The next step simulates completed verification only for learning the mechanics.

## Step 15: Promote the fictional record

Create `sandbox/promote_practice_record.py`:

```python
from pathlib import Path
import json

path = Path(__file__).resolve().parent / "records.jsonl"
lines = [line for line in path.read_text(encoding="utf-8").splitlines() if line.strip()]

if len(lines) != 1:
    raise SystemExit("Expected exactly one practice record")

record = json.loads(lines[0])
record["review_status"] = "source_verified"
record["publication_status"] = "published"
record["verified_at"] = "2026-01-01"
record["verification_method"] = (
    "Practice-only check of the local synthetic bytes, locator, dates, rights label, and summary."
)

path.write_text(
    json.dumps(record, ensure_ascii=False, sort_keys=True) + "\n",
    encoding="utf-8",
    newline="\n",
)

print(f"Promoted fictional practice record: {record['id']}")
```

Run it:

```bash
python sandbox/promote_practice_record.py
```

Validate again:

```bash
python skills/knowledge-framework-skill/scripts/validate_knowledge.py sandbox/records.jsonl --evidence-root sandbox --require-evidence
```

Then audit again:

```bash
python skills/knowledge-framework-skill/scripts/audit_relationships.py sandbox/records.jsonl --fail-on-error
```

## Step 16: Rebuild and search

Rebuild the index because the canonical record changed:

```bash
python skills/knowledge-framework-skill/scripts/build_index.py sandbox/records.jsonl --output sandbox/index.json
```

Search after the effective start date:

```bash
python skills/knowledge-framework-skill/scripts/search_knowledge.py "stellar watering" --index sandbox/index.json --as-of 2026-06-01
```

The record should now be returned with:

```json
"eligible": true
```

Search before the effective start date:

```bash
python skills/knowledge-framework-skill/scripts/search_knowledge.py "stellar watering" --index sandbox/index.json --as-of 2025-06-01
```

No record should be eligible because the fictional rule begins on 2026-01-01.

This demonstrates that publication approval and date applicability are separate gates.

## Step 17: Inspect citations

Each result contains a `citation` object with fields such as:

```json
{
  "record_id": "practice.stellar-watering.v1",
  "title": "Practice Stellar Watering Rule",
  "authority": "Example Learning Lab",
  "source_url": "https://example.invalid/stellar-watering",
  "locator": "Sentence 1",
  "effective_from": "2026-01-01",
  "effective_to": null,
  "content_hash": "sha256:..."
}
```

An answer should cite the original source and locator. The record and index help you find and trace evidence; they do not replace the source.

---

# Part 6: Review statuses in depth

## `candidate`

The record has entered the workflow but has not completed evidence checks.

Use it while normalizing and validating initial metadata. Keep it in `draft` publication status.

## `unverified`

The record is structured but known to be awaiting source verification. It remains ineligible for normal search.

## `source_verified`

The official or intended source, locator, effective dates, hash, rights, and summary were directly checked. The record must include `verified_at` and `verification_method`.

## `cross_checked`

A different AI agent independently rechecked the evidence and compared it with the record. It requires:

- `cross_check_agent`
- `cross_checked_at`
- `cross_check_method`
- `cross_check_findings`

The authoring agent should not cross-check its own work. Cross-checking is not human professional approval, legal advice, scientific peer review, or assurance.

---

# Part 7: Publication statuses in depth

## `draft`

The record is not permitted in normal search. Draft is correct during authoring, validation, and review.

## `published`

The record may be returned by normal search if it also passes review, effective-date, scope, and relevance gates.

Published records must be `source_verified` or `cross_checked`.

## `withdrawn`

The record remains in the canonical history but is excluded from normal search. Use this when the record must no longer be discoverable.

Do not confuse withdrawal with supersession. A superseded historical record can remain published for queries inside its earlier effective interval.

---

# Part 8: Supersession and replacement

## Supersession

Use supersession when the underlying content changes over time.

```text
older rule                    newer rule
2020-01-01 ── 2021-12-31     2022-01-01 ── open-ended
       ▲                             ▲
       └──── superseded by ──────────┘
```

The newer record contains:

```json
"supersedes": ["older.record.id"]
```

The older record contains:

```json
"superseded_by": ["newer.record.id"]
```

Both directions are required. The older `effective_to` must precede the newer `effective_from`.

## Replacement

Use replacement when the underlying rule did not change, but the record itself was defective or lower quality.

Examples:

- incorrect summary corrected;
- duplicate removed;
- weak secondary source replaced by a primary source;
- corrupted extraction replaced;
- incomplete provenance repaired.

The newer record uses `replaces_records`; the older record uses `replaced_by`.

Replacement must not be presented as a change in the underlying rule.

## Audit both relationship types

Always run:

```bash
python skills/knowledge-framework-skill/scripts/audit_relationships.py DATA.jsonl --fail-on-error
```

The audit detects:

- dangling targets that do not exist;
- one-sided relationships;
- impossible supersession chronology;
- replacement retrieval chronology running backwards.

---

# Part 9: How to answer from retrieved evidence

A reliable answer separates four layers.

## 1. Sourced fact

State only what the cited record and original source directly support.

Include title, authority, source URL, exact locator, and relevant effective date.

## 2. Inference

Explain the reasoning step that connects sourced facts to the conclusion. Do not disguise inference as a quotation or source fact.

## 3. Calculation

Show:

- formula;
- inputs;
- units;
- rounding;
- assumptions.

Keep calculations separate from source interpretation.

## 4. Uncertainty

State what is missing or unresolved, such as:

- unknown effective date;
- incomplete locator;
- conflicting sources;
- source not independently accessible;
- facts that could change the conclusion;
- professional judgment outside the framework's authority.

When evidence is insufficient, explain what would unblock the answer instead of inventing a conclusion.

---

# Part 10: Common errors and how to fix them

| Error or symptom | Likely cause | What to do |
| --- | --- | --- |
| `python` is not recognized | Python is missing or not on PATH | Install Python or try `py` on Windows |
| `cannot read UTF-8 JSONL` | Wrong path, unreadable file, or encoding problem | Confirm the path and save as UTF-8 |
| `invalid JSON` | Broken quotes, commas, braces, or multi-line JSONL record | Validate JSON syntax and keep one object per line |
| `missing fields` | Required record keys are absent | Compare the record with [[Record Contract|Record-Contract]] |
| `id must be a stable lowercase identifier` | Uppercase, spaces, or unsupported characters | Use lowercase letters, numbers, dots, underscores, or hyphens |
| `tags must be unique and sorted` | Duplicate or unsorted tags | Remove duplicates and sort case-insensitively |
| `source_url must be an absolute HTTP(S) URL` | Relative path or malformed URL | Supply the direct `https://...` source URL |
| `content_hash does not match evidence bytes` | Evidence changed or the wrong file was hashed | Reinspect the source, then calculate the hash again |
| `published records must be source_verified or cross_checked` | Publication was promoted before evidence review | Complete verification and record required fields first |
| `dangling` | A relationship points to a missing record | Add the target record or remove the incorrect link |
| `asymmetric` | Only one side of a relationship was recorded | Add the reverse link |
| `invalid chronology` | Effective or retrieval dates contradict the relationship | Recheck dates and relationship meaning |
| Search returns zero results | Publication, review, date, scope, or relevance gate failed | Inspect `excluded` and the fail-closed warning |
| Search uses the wrong historical rule | Incorrect or missing effective interval | Verify effective dates and supersession links |
| Default index cannot be read | `knowledge-index.json` has not been built | Run `build_index.py` and pass `--index` explicitly |

---

# Part 11: Safe workflow for a real adopting project

Do not turn this reusable repository into a domain database. Instead:

1. Create a separate project for the intended knowledge domain.
2. Copy or depend on the framework skill and scripts according to your project design.
3. Define domain names, source types, and authority-ranking policy.
4. Maintain domain records in that project's canonical JSONL store.
5. Store downloaded working evidence outside the reusable framework repository.
6. Validate every candidate.
7. Perform real source verification before publication.
8. Use a different AI agent for independent cross-checking.
9. Audit relationships.
10. Rebuild the index from canonical records.
11. Run dated searches and fail-closed tests.
12. Preserve attribution and source rights.

## Minimum pre-publication checklist

- [ ] Record schema is valid.
- [ ] ID is stable and unique.
- [ ] Source URL is direct and correct.
- [ ] Authority is correctly identified.
- [ ] Locator is exact.
- [ ] Inspected bytes match `content_hash`.
- [ ] License or rights basis is explicit.
- [ ] Summary matches the source.
- [ ] Effective interval is supported.
- [ ] Verification fields describe real work performed.
- [ ] Relationships are symmetric and chronological.
- [ ] Publication status is intentional.
- [ ] Index was rebuilt from canonical records.
- [ ] Search tests cover relevant dates.
- [ ] Answer behavior fails closed when evidence is missing.

---

# Part 12: Cleanup and next steps

The practice walkthrough created `sandbox/` and `sandbox-index.json`. They are learning artifacts, not framework source files.

Before committing changes to the repository, check:

```bash
git status
```

Do not commit the practice sandbox unless you are intentionally developing new synthetic tests.

Continue with:

- [[Architecture]] for system components and trust boundaries.
- [[Record Contract|Record-Contract]] for the formal schema.
- [[Training Pipeline|Training-Pipeline]] for production ingestion.
- [[Inference and Search|Inference-and-Search]] for ranking and eligibility.
- [[CLI Reference|CLI-Reference]] for every command option.
- [[Testing and CI|Testing-and-CI]] for regression coverage.
- [[Contributing]] before changing the framework.
