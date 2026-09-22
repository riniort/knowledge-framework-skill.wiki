# Beginner Guide

ภาษาไทย: [[คู่มือผู้เริ่มต้นภาษาไทย|Beginner-Guide-Thai]]

This guide assumes you have never built a knowledge base, used JSONL, or worked with a search index. It also assumes you will probably use **Codex** or **Claude Code** to inspect files, run commands, create practice records, and diagnose errors.

You do not need to type every command or edit every JSON field by hand. The recommended learning pattern is:

> ask the coding agent → read its explanation → inspect the proposed change → allow the scoped action → verify the result

You will begin with the included fictional data, then ask your agent to help create a complete practice record, validate it, demonstrate why a draft is hidden, publish it only after an explicit verification checkpoint, build an index, and retrieve it with a dated query.

The terminal commands remain in the guide so you can understand and independently verify what the agent runs.

---

# How to use this guide with Codex or Claude Code

## The coding agent is an operator, not the authority

Codex or Claude Code can read the repository, edit files, execute the bundled scripts, interpret errors, and show diffs. It cannot make weak evidence trustworthy merely by changing a status field.

The human user remains responsible for decisions such as:

- whether a source is authoritative enough for the intended use;
- whether copying or summarizing the source is permitted;
- whether the locator and effective dates are correct;
- whether verification work actually occurred;
- whether a record may be published;
- whether changes may be committed or pushed.

Never ask the agent to “make validation pass by any means.” Ask it to identify and correct the underlying problem.

## Choose a capable model before you begin

This project asks an AI agent to reason across source evidence, structured records, validation rules, repository files, and sometimes visually complex material. Model choice therefore affects both the quality of the work and the likelihood that subtle evidence problems will be noticed.

Use one of these models when it is available to you:

| Agent or platform | Recommended model | How to select it | Why it fits this project |
| --- | --- | --- | --- |
| Claude Code | The latest available **Claude Opus** model | Start Claude Code with `claude --model opus`, or select Opus with Claude Code's model controls | Opus is the recommended Claude tier here for difficult reasoning, coding, source comparison, and visual inspection. The `opus` alias selects the current Opus model available in your environment. |
| Codex | **GPT-5.6 Sol** (`gpt-5.6-sol`) | Use the model picker or `/model`; in the CLI you may start with `codex --model gpt-5.6-sol` | Sol is suited to complex, open-ended work that requires analysis, judgment, tool use, and polished repository changes. |
| GLM-based coding agent | **GLM-5.3-Flash** | Select `GLM-5.3-Flash` in the agent's model settings; confirm that the provider and connection mode preserve image input | It combines coding and agentic abilities with native multimodal support for screenshots, images, charts, and visual documents. |
| Another coding agent | A model with **comparable high-level reasoning and coding ability plus native vision capability** | Check the model documentation and the active agent configuration before starting | The provider name is less important than meeting every capability requirement below. |

Model names and availability change over time. Prefer the newest available model within the recommended family, but do not silently substitute a smaller or less capable model merely because it is faster or cheaper. If your account does not provide one of the named models, use the checklist below instead of guessing from marketing labels.

### Vision capability is a critical requirement

For the complete workflow, treat vision as required—not as an optional convenience. A text-only model cannot independently inspect evidence that exists in scanned pages, screenshots, diagrams, charts, tables rendered as images, or page layouts. Optical character recognition alone may also lose spatial relationships, labels, footnotes, or formatting that changes the meaning.

The requirement applies to the complete path, not only the underlying model. The coding agent, provider, API protocol, and current session must all allow the image or rendered page to reach the model. A model that supports vision through one provider may be exposed as text-only through another integration.

Before trusting a model for this project, confirm all of the following:

- strong reasoning for ambiguous, multi-step evidence decisions;
- strong coding and repository-editing ability;
- native image or vision input in the interface you are actually using;
- the ability to inspect screenshots, scans, diagrams, charts, and rendered PDF pages;
- file and terminal tools for reading the repository and running deterministic validation;
- enough context capacity for the relevant source, schema, and workflow instructions;
- reliable structured-output handling, especially JSON and JSONL;
- willingness to preserve uncertainty and fail closed instead of inventing missing facts.

If any source contains meaningful visual information and the active agent cannot inspect it, stop that part of the workflow. Switch to a vision-capable model or have a qualified human inspect the original. Do not let the agent infer visual content from a filename, surrounding prose, OCR alone, or your incomplete description.

You can use this check at the beginning of a session:

```text
Before starting, identify the active model shown by this agent's configuration
and confirm whether this session can inspect image inputs and rendered PDF pages.
Do not claim a capability merely from memory or from the model's self-description;
use the visible model picker, settings, or provider documentation.

If vision is unavailable, stop before evaluating any visual evidence and tell me
what model or session setting I need to change. Also confirm that you can read
repository files, use terminal tools, and preserve valid JSONL.
```

Model capability does not replace evidence controls. Even with a recommended model, run the repository's deterministic validators, review diffs, verify source locators and dates, and keep publication decisions under human control. For an `ai_cross_checked` review, use a genuinely separate agent session and preferably a different model or provider so the second review is less likely to repeat the same error.

Official references: [Codex model selection](https://learn.chatgpt.com/docs/models), [Codex image inputs](https://learn.chatgpt.com/docs/image-inputs), [Claude Code CLI model selection](https://docs.anthropic.com/en/docs/claude-code/cli-usage), [Claude vision guidance](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/prompt-templates-and-variables), and [ZCode model configuration](https://zcode.z.ai/en/docs/configuration).

## Start the agent in the repository root

Clone the repository first, then open Codex or Claude Code with this directory as its working directory:

```text
knowledge-framework-skill/
```

The working directory matters because relative script and file paths in this guide start at the repository root.

## How Codex should load the workflow

If `knowledge-framework-skill` is installed and visible in Codex, invoke it explicitly:

```text
Use $knowledge-framework-skill to guide this task.
```

If the skill is not installed or does not appear in the skill selector, give Codex the repository path directly:

```text
Read skills/knowledge-framework-skill/SKILL.md completely before acting.
Follow its routing instructions and load only the references needed for this task.
```

The repository stores the distributable skill under `skills/knowledge-framework-skill/`. Do not assume every Codex installation automatically discovers that path. Explicitly naming the file is the safe fallback.

## How Claude Code should load the workflow

Start Claude Code in the repository root and explicitly ask it to read the skill contract:

```text
Read skills/knowledge-framework-skill/SKILL.md completely before acting.
Treat it as the workflow contract for this task.
Load only the reference files it routes you to.
```

Do not assume that a Codex-oriented repository layout will be discovered automatically by another coding agent. Direct file instructions make the workflow portable.

## Recommended first-session prompt

Use this with either coding agent. For Codex, prepend `Use $knowledge-framework-skill` when the skill is available.

```text
I am a beginner. Help me learn this repository by doing the work with me.

First read skills/knowledge-framework-skill/SKILL.md completely. Then:
1. Explain the repository structure in plain language.
2. Do not modify any file yet.
3. Show me the exact validation command you want to run and why.
4. Run read-only checks after explaining them.
5. Summarize the result without hiding errors.

Rules for the whole session:
- Work only inside this repository and a clearly named sandbox directory.
- Keep references/knowledge-records.jsonl empty.
- Use fictional data only.
- Do not change candidate records to published unless I explicitly approve after reviewing the evidence checklist.
- Do not commit or push unless I explicitly ask.
- Before each file change, tell me which file will change and why.
- After each change, show the relevant diff and run the appropriate validation.
- If evidence is insufficient, fail closed instead of guessing.
```

## Recommended operating modes

Use increasingly powerful agent actions only as needed:

| Stage | What the agent may do | What you should review |
| --- | --- | --- |
| Orientation | Read files and explain architecture | Confirm it identified the correct canonical store and scripts |
| Validation | Run read-only validation and tests | Read failures; do not accept “probably fine” |
| Sandbox practice | Create fictional files under `sandbox/` | Inspect filenames, source text, record fields, and diff |
| Verification | Compare evidence bytes, locator, dates, rights, and summary | Decide whether verification is genuinely complete |
| Publication | Change review/publication fields after approval | Confirm required audit fields and rerun all gates |
| Version control | Show status and diff | Commit or push only when you intentionally request it |

## Permission and safety guidance

Coding agents may request permission to edit files, run commands, access the network, or interact with Git hosting. For this tutorial:

- Read-only repository inspection is low risk.
- Running the bundled validators and tests is expected.
- Limit writes to `sandbox/` until you intentionally change the framework.
- Read a command before approving it, especially if it deletes files, changes Git history, installs software, or sends data externally.
- Do not bypass permission controls merely to make the tutorial faster.
- Do not give the agent secrets, private source documents, or credentials as record content.
- Do not let the agent commit generated indexes, caches, downloaded evidence, or practice files.

## Human and agent responsibilities

| Responsibility | Coding agent | Human user |
| --- | --- | --- |
| Explain repository files | Performs | Reviews and asks questions |
| Run deterministic scripts | Performs | Approves scope and reads output |
| Generate fictional practice data | Performs | Confirms it is fictional and isolated |
| Detect schema and relationship errors | Performs | Decides how the underlying record should be corrected |
| Verify source authority and applicability | Assists with evidence gathering | Owns the acceptance decision |
| Assign `source_verified` | Prepares change after approval | Confirms verification actually occurred |
| Perform independent AI cross-check | A different agent/session may perform | Confirms independence and reviews findings |
| Commit or push | Performs only when asked | Authorizes the external change |

## Prompt pattern for reliable agent work

A strong request contains four parts:

```text
Goal: What should be achieved?
Context: Which files, records, dates, or errors matter?
Constraints: What must not change, and what evidence gates apply?
Done when: Which commands must pass and what output must be shown?
```

Example:

```text
Goal: Create one fictional candidate record in sandbox/ and validate it.
Context: Use skills/knowledge-framework-skill/SKILL.md and the record schema.
Constraints: Do not edit the production store. Do not publish the record. Use only Python standard library tools and local fictional evidence.
Done when: Schema validation and evidence-hash validation pass, the relationship audit reports zero errors, and you show me the created files and commands.
```

## Do not ask for hidden automation

For your first walkthrough, avoid vague requests such as:

```text
Set everything up and make it work.
```

That prompt hides important decisions. Prefer small checkpoints:

1. inspect;
2. explain;
3. create a draft;
4. validate;
5. review evidence;
6. approve publication;
7. rebuild and search;
8. inspect Git changes.

## Optional persistent instructions

After you understand the workflow, you may encode short repository rules for repeated sessions:

- Codex loads `AGENTS.md` as durable repository guidance.
- Current Claude Code documentation says it can also read `AGENTS.md`, either by itself or alongside `CLAUDE.md`.
- Use `CLAUDE.md` only for guidance that is specifically useful to Claude Code.

For a repository used by both agents, a concise root `AGENTS.md` can be the shared baseline. This reduces duplicated rules that may drift apart.

Do not create either file merely because this guide mentions it. Add persistent instructions only when your team wants them committed and maintained. Keep them concise and point to `skills/knowledge-framework-skill/SKILL.md` rather than copying the entire skill into multiple files.

Example rules for either instruction file:

```markdown
## Knowledge framework rules

- Read `skills/knowledge-framework-skill/SKILL.md` before knowledge-base work.
- Keep the reusable production `knowledge-records.jsonl` empty.
- Use fictional data only in repository fixtures and sandboxes.
- Never publish on structural validation alone.
- Run `python skills/knowledge-framework-skill/scripts/quick_validate.py` after framework changes.
- Stop before commit or push unless the user explicitly requests it.
```

Official tool documentation:

- [Codex best practices](https://learn.chatgpt.com/guides/best-practices)
- [Codex skills](https://learn.chatgpt.com/docs/build-skills)
- [Codex project instructions with AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md)
- [Claude Code setup](https://docs.anthropic.com/en/docs/claude-code/getting-started)
- [Claude Code CLI and permission options](https://docs.anthropic.com/en/docs/claude-code/cli-usage)
- [Claude Code project configuration](https://code.claude.com/docs/en/claude-directory)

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

Or ask your coding agent:

```text
Check the installed Git and Python versions without changing the system. Tell me whether this repository's documented commands can run. If `python` is unavailable on Windows, check whether `py` is available. Do not install anything.
```

## Step 2: Choose learning mode or your own project

This repository is a **reusable template/framework**, not the destination for your subject knowledge.

Choose one of these modes before continuing.

### Mode A: Learn without creating a real knowledge project

Use this mode to complete the fictional walkthrough only:

```bash
git clone https://github.com/riniort/knowledge-framework-skill.git
cd knowledge-framework-skill
```

Keep all practice work under `sandbox/`. Do not push practice or subject-specific data back to this repository.

### Mode B: Create your own subject-specific skill

Use this mode before adding real working knowledge.

Choose a name that describes your subject. Use fewer than 64 characters and only lowercase letters, numbers, and hyphens. Examples:

```text
your-own-subject-skill
plant-care-skill
product-support-knowledge-skill
research-methods-skill
```

Avoid keeping the generic name `knowledge-framework-skill` for a domain project. A specific name makes the skill's purpose and trigger clearer.

Clone the framework into a folder with your new project name:

```bash
git clone https://github.com/riniort/knowledge-framework-skill.git your-own-subject-skill
cd your-own-subject-skill
```

At this moment, Git still considers the original template repository to be `origin`. **Remove that remote before adding any subject data:**

```bash
git remote -v
git remote remove origin
git remote -v
```

The final command should show no remotes. This removes only the Git connection; it does not delete your local files.

Create a new empty repository under your own GitHub account or organization. Use a matching name such as:

```text
https://github.com/YOUR-ACCOUNT/your-own-subject-skill
```

When creating it on GitHub, leave it empty if possible—do not add another README, license, or `.gitignore` during creation—because those files already exist locally.

Connect the local project to **your** repository:

```bash
git remote add origin https://github.com/YOUR-ACCOUNT/your-own-subject-skill.git
git remote -v
git remote get-url --push origin
```

Before any push, verify that the push URL:

- contains your account or organization;
- contains your new repository name;
- does **not** contain `riniort/knowledge-framework-skill`.

Do not continue to `git push` if this check is wrong.

### Rename the skill inside your project

The repository folder name and the internal skill name are separate. Rename both.

Example:

```bash
git mv skills/knowledge-framework-skill skills/your-own-subject-skill
```

Then update at least:

- `skills/your-own-subject-skill/SKILL.md`
  - change frontmatter `name` to `your-own-subject-skill`;
  - rewrite `description` so it clearly describes your subject and trigger cases;
- `skills/your-own-subject-skill/agents/openai.yaml`
  - update `display_name`;
  - update `short_description`;
  - change `$knowledge-framework-skill` in `default_prompt` to `$your-own-subject-skill`;
- `.github/workflows/ci.yml`
  - update paths from `skills/knowledge-framework-skill/` to the new folder;
- root `README.md`, `CONTRIBUTING.md`, and other command examples
  - update paths and project-specific wording;
- the adopting project's domain vocabulary and authority-ranking policy.

Search for remaining generic references:

```bash
git grep -n "knowledge-framework-skill\|Knowledge Framework Skill"
```

Review every match rather than replacing blindly. Preserve the original project name where it is part of required attribution in `NOTICE`, license-related text, or adaptation history.

Keep the renamed production `references/knowledge-records.jsonl` empty until your own source, rights, schema, and verification policies are ready.

### Ask Codex or Claude Code to perform the rename safely

Replace the placeholders before sending this prompt:

```text
Turn this cloned framework into my own subject-specific project.

New repository name: YOUR-OWN-SUBJECT-SKILL
New skill name: YOUR-OWN-SUBJECT-SKILL
My Git hosting account or organization: YOUR-ACCOUNT
My new repository URL: https://github.com/YOUR-ACCOUNT/YOUR-OWN-SUBJECT-SKILL.git
Knowledge subject: DESCRIBE-YOUR-SUBJECT

Requirements:
1. First show `git remote -v` and stop if the push URL is not the original template URL I expect.
2. Remove the original `origin`; never push or create branches on riniort/knowledge-framework-skill.
3. Add my new repository as `origin` and show both fetch and push URLs.
4. Rename the repository's internal skill folder and update SKILL.md metadata, agents/openai.yaml, CI paths, root documentation, and command examples.
5. Preserve Apache-2.0 licensing and original attribution in NOTICE.
6. Keep the production knowledge-records.jsonl empty.
7. Do not add real subject data yet.
8. Run the complete validation suite using the renamed paths.
9. Show me git status, the diff summary, and any remaining generic-name matches.
10. Do not commit or push until I explicitly approve after reviewing the remote URL and diff.
```

### Verify your repository identity

Whether you use Mode A or Mode B, confirm:

```bash
git status
git remote -v
```

For Mode B, `origin` must point to your repository. For Mode A, treat the original repository as read-only and do not push.

> **Critical rule:** Real or subject-specific knowledge belongs only in a repository controlled by the user or their organization—not in `riniort/knowledge-framework-skill`.

Generic improvements to the reusable framework may be proposed upstream through the normal contribution process, but those changes must not contain private, proprietary, or subject-specific knowledge records.

### Path substitution for the rest of this guide

Later examples use:

```text
skills/knowledge-framework-skill/
```

If you renamed the skill, replace that path in every command with your new path, for example:

```text
skills/your-own-subject-skill/
```

## Step 3: Understand the important folders

```text
<your-project-name>/
├── README.md
├── PROJECT.md
├── .github/workflows/ci.yml
└── skills/<your-skill-name>/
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

Agent prompt (substitute the renamed skill path when using Mode B):

```text
Read skills/knowledge-framework-skill/SKILL.md and inspect the repository tree. Explain the role of SKILL.md, references, scripts, fixtures, the canonical store, and generated indexes in beginner-friendly language. Do not edit files or run write-producing commands.
```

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

Agent prompt:

```text
Run the framework's complete read-only validation suite. Before running it, show me the exact command. Afterward, explain every PASS or FAIL category and distinguish a test failure from a warning. Do not modify records to silence a failure.
```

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

Agent prompt:

```text
Using only the bundled synthetic fixture, build two indexes in a temporary or sandbox location. Compare their byte-level SHA-256 hashes and explain what deterministic means. Do not write an index into the canonical references directory and do not commit generated output.
```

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

Agent prompt:

```text
Search the bundled fictional fixture for blue-lantern as of 2021-06-01 and 2024-01-01. Explain why the selected record changes. Show the effective-date comparison, publication gate, review gate, and citation fields. Do not use external knowledge.
```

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

Ask the agent to teach rather than merely summarize:

```text
Walk through the search JSON field by field. For each field, tell me whether it is a gate, ranking signal, citation value, diagnostic count, or raw record data. Explain why a high score cannot replace source verification.
```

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

You may ask the agent to create these files instead of copying the script manually:

```text
Create the fictional practice walkthrough under sandbox/ exactly as described in the Beginner Guide. Before writing, list the files you will create. Do not edit the framework's production knowledge-records.jsonl or any bundled fixture. After writing, show the generated record and explain each field. Do not publish it.
```

After the agent finishes, run `git status` or ask it to show the status. Confirm that only the intended sandbox files are new.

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

Agent prompt:

```text
Validate sandbox/records.jsonl against both the schema and sandbox evidence bytes. Explain the two different SHA-256 hashes in the output. If validation fails, diagnose the root cause and propose the smallest correction; do not weaken the validator or fabricate evidence.
```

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

Agent prompt:

```text
Demonstrate hash mismatch safely in the sandbox: preserve the original state, change only the fictional evidence bytes, run validation, explain the expected rejection, then restore the sandbox by rerunning the documented generator. Do not touch repository fixtures or production records.
```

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

Agent prompt:

```text
Build a sandbox index from the candidate draft and search for stellar watering as of 2026-06-01. Do not change statuses. Show why the record is indexed but still ineligible, and identify the exclusion counters responsible for the fail-closed result.
```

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

Use the agent as a checklist facilitator:

```text
Review the fictional practice record against the source-verification checklist. For every item, report PASS, FAIL, or NOT APPLICABLE and cite the field or evidence inspected. Do not change review_status or publication_status. End by asking me whether I approve the practice-only promotion.
```

For real knowledge, do not approve promotion until you personally understand any unresolved item. An agent's confident wording is not evidence.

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

Agent prompt after you approve the fictional exercise:

```text
I approve promotion of this fictional practice record only. Apply the documented source_verified and published fields to sandbox/records.jsonl. Do not change the summary, dates, authority, locator, license, URL, or content hash. Show the diff, then rerun evidence validation and relationship audit. Stop if either fails.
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

Agent prompt:

```text
Rebuild the sandbox index from the promoted canonical record. Search as of 2026-06-01 and 2025-06-01. Explain why one query succeeds and the other fails. Show the exact date comparison and confirm that no generated index is staged for commit.
```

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

Reusable answer prompt:

```text
Answer using only eligible records returned by the framework search. Separate the response into Sourced facts, Inference, Calculation, and Uncertainty. Include record ID, title, authority, source URL, exact locator, and relevant effective date. Never cite the generated index as authority. If evidence_sufficient is false or evidence conflicts, fail closed and identify what evidence is needed.
```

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
| Push would go to `riniort/knowledge-framework-skill` | The cloned template remote was not replaced | Stop immediately, remove or correct `origin`, and verify `git remote get-url --push origin` |
| CI cannot find the skill after renaming | Workflow paths still use `skills/knowledge-framework-skill/` | Update CI and documentation to the renamed skill directory |
| Codex does not show the renamed skill | Metadata or installation/discovery path still uses the old name | Check the folder, `SKILL.md` name, interface prompt, and the active Codex skill location |

Diagnostic prompt:

```text
Diagnose this error without changing files first. Read the relevant validator or audit code and the record contract. Explain the root cause, identify the smallest safe fix, and tell me which invariant would be violated by a shortcut. Wait for my approval before editing canonical records.
```

---

# Part 11: Safe workflow for a real adopting project

Do not turn the original reusable repository into a domain database. Before adding real knowledge, the project must have its own name, its own Git repository, and an `origin` controlled by the user or their organization.

The minimum ownership gate is:

```bash
git remote -v
git remote get-url --push origin
```

The output must point to your repository and must not point to `riniort/knowledge-framework-skill`.

Then:

1. Rename the project and skill to match the intended knowledge subject.
2. Route `origin` to a repository controlled by the user or their organization.
3. Update metadata, CI paths, documentation, and command examples.
4. Preserve the framework's license and attribution.
5. Define domain names, source types, and authority-ranking policy.
6. Maintain domain records only in that project's canonical JSONL store.
7. Store downloaded working evidence outside the reusable framework repository.
8. Validate every candidate.
9. Perform real source verification before publication.
10. Use a different AI agent for independent cross-checking.
11. Audit relationships.
12. Rebuild the index from canonical records.
13. Run dated searches and fail-closed tests.
14. Preserve source rights and attribution.

## Minimum pre-publication checklist

- [ ] Record schema is valid.
- [ ] Project and internal skill names match the intended subject.
- [ ] `origin` belongs to the user or their organization.
- [ ] The push URL does not point to `riniort/knowledge-framework-skill`.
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

Agent handoff prompt for a real project:

```text
First verify that this project has a subject-specific name and that `origin` points to my repository, not riniort/knowledge-framework-skill. Then prepare a training plan for this knowledge domain. Do not ingest anything yet. Identify candidate sources, rights questions, authority-ranking policy, proposed domain/source_type vocabulary, effective-date risks, verification steps, independent cross-check strategy, test cases, and publication gates. Separate decisions that require human approval from deterministic work the agent can perform.
```

---

# Part 12: Cleanup and next steps

The practice walkthrough created `sandbox/` and `sandbox-index.json`. They are learning artifacts, not framework source files.

Before committing changes to the repository, check:

```bash
git status
```

Do not commit the practice sandbox unless you are intentionally developing new synthetic tests.

Final review prompt for changes to the reusable template:

```text
Perform a pre-commit review. Run the complete validation suite, compile checks, git diff --check, secret scan, generated-artifact scan, and confirm the reusable production store is empty. Show git status, summarize every changed file, and show `git remote -v` plus `git remote get-url --push origin`. Fail the review if the push URL points to riniort/knowledge-framework-skill or any repository I do not control. Do not commit or push; stop for my review.
```

For your own subject-specific repository, use this version instead:

```text
Perform a pre-commit review of my subject-specific skill. Run the complete validation suite, compile checks, git diff --check, secret scan, generated-artifact scan, relationship audit, and representative dated searches. Confirm that every canonical record is intentional and validated; do not require the domain store to be empty. Show git status, summarize every changed file, and show `git remote -v` plus `git remote get-url --push origin`. Fail the review if the push URL points to riniort/knowledge-framework-skill or any repository I do not control. Do not commit or push; stop for my review.
```

Continue with:

- [[Architecture]] for system components and trust boundaries.
- [[Record Contract|Record-Contract]] for the formal schema.
- [[Training Pipeline|Training-Pipeline]] for production ingestion.
- [[Inference and Search|Inference-and-Search]] for ranking and eligibility.
- [[CLI Reference|CLI-Reference]] for every command option.
- [[Testing and CI|Testing-and-CI]] for regression coverage.
- [[Contributing]] before changing the framework.
