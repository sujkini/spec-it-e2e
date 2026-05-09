---
name: "speckit-e2e-analyze"
description: "Analyze a PR, Jira ticket, or local spec-kit artifacts — scan existing test coverage, classify risk domains, extract acceptance criteria, and write an analysis report."
argument-hint: "PR URL, Jira ticket (PROJ-123), or --local for spec-kit artifacts"
compatibility: "Requires spec-kit project structure with .specify/ directory"
metadata:
  author: "skini"
  source: "spec-kit-e2e-gen/commands/analyze-pr.md"
user-invocable: true
disable-model-invocation: false
---


## User Input

```text
$ARGUMENTS
```

You **MUST** consider the user input before proceeding (if not empty).

## Goal

Build the fullest possible picture of a PR, Jira ticket, or local
spec-kit implementation before any test generation begins. Scan existing
E2E coverage, classify risk domains in the diff, extract acceptance
criteria, and produce a structured analysis report.

## Reference Skills

Load and follow the patterns and constraints from these skills.
They are **immutable** — do not modify them during a run:
- `.claude/skills/e2e-patterns/SKILL.md` — framework patterns, code snippets, label
  vocabulary, assertion templates
- `.claude/skills/e2e-constraints/SKILL.md` — scope boundaries, style mandates,
  code generation phases

## Outline

### Step 1 — Identify Source

Determine the input type from `$ARGUMENTS`:
- URL contains `/pull/` → **GitHub PR** (extract number).
- Looks like `PROJ-123` or Jira URL → **Jira**.
- `--local` flag or no arguments → **Local spec-kit artifacts**.
- Else ask: `Enter a Jira link, GitHub PR URL, or pass --local:`

### Step 2a — Ingest from Remote (GitHub PR or Jira)

> Skip this step if source is **Local**. Go to Step 2b instead.

PR diff and metadata MUST exist in the workspace at:
`pull-requests/pr-<NUMBER>/`

Expected contents:

```
pull-requests/pr-<NUMBER>/
├── all.diff          # full unified diff of the PR
├── summary.json      # PR title, description, labels, linked issues
└── files/            # (optional) individual per-file diffs
```

If the folder does not exist or is empty:
1. Create it: `mkdir -p pull-requests/pr-<NUMBER>`
2. Download using parallel Read/Shell calls:
   - **PR:** `gh pr view <N> --repo <owner>/<repo> --json title,body,files,headRefName,baseRefName,commits`
     then `gh pr diff <N> --repo <owner>/<repo>`
   - **Jira:** REST issue fields `summary,description,issuetype,status`
     (or user pastes text if `curl` unavailable).
3. If `gh` is unavailable, use `WebFetch` against the GitHub PR URL
   and its `.diff` URL, then write the results to the above paths.
4. If fetch fails, ask the user to paste title + diff; **do not stop**.

Do NOT use WebFetch or gh to re-download PR data during subsequent steps.
All PR content must be read from the local `pull-requests/pr-<NUMBER>/`
folder for the remainder of the run.

### Step 2b — Ingest from Local Spec-Kit Artifacts

> This step runs ONLY when source is **Local** (`--local` or no arguments).

When no PR exists yet (e.g. after `/speckit-implement` completes), all
needed data already exists locally. Gather it into `pull-requests/local/`:

1. Create the output folder: `mkdir -p pull-requests/local`
2. Generate the diff:
   ```bash
   git diff main..HEAD > pull-requests/local/all.diff
   ```
   If `main` is not the base branch, detect it:
   ```bash
   git log --oneline --merges -1 --format='%P' | cut -d' ' -f1
   ```
   Or fall back to `git merge-base main HEAD`.
3. Locate the active spec-kit feature directory. Search for the most
   recent spec under `specs/`:
   ```bash
   ls -td specs/*/ | head -1
   ```
   Let this be `FEATURE_DIR`.
4. Build `pull-requests/local/summary.json` from local artifacts:
   ```json
   {
     "title": "<extracted from spec.md H1 heading>",
     "body": "<first paragraph of spec.md or user-story summary>",
     "source": "local-speckit",
     "feature_dir": "<FEATURE_DIR>",
     "branch": "<current git branch name>",
     "base": "main",
     "files": ["<list of changed files from git diff --name-only main..HEAD>"]
   }
   ```
5. Read and index the spec-kit artifacts for use in later steps:
   - `FEATURE_DIR/spec.md` — acceptance criteria (Given/When/Then)
   - `FEATURE_DIR/plan.md` — architecture, technical decisions (if exists)
   - `FEATURE_DIR/tasks.md` — implementation tasks (if exists)
6. All subsequent steps (3–6) read from `pull-requests/local/` using
   the same structure as a PR download. The acceptance criteria come
   from `spec.md` instead of a PR description.

Do NOT re-read local artifacts in subsequent steps. Cache them in context
from this step forward.

### Step 3 — Existing Coverage Scan

Scan the test directory (as defined in `.claude/skills/e2e-constraints/SKILL.md`)
and record what is already covered and at what depth (happy path only, or
includes error/edge cases). This prevents duplicate tests in generation
and gives the refinement stage a known baseline.

Discovery commands (adapt to the project's test framework):
```bash
rg 'Describe\(|Context\(|It\(' test/e2e/ --glob '*_test.go'
rg '^\s*func ' test/e2e/utils/utils.go test/e2e/utils/*.go 2>/dev/null
rg '^\s*(const|var)\s' test/e2e/utils/constants.go 2>/dev/null
```

Record existing test contexts and their coverage depth.

### Step 4 — PR Diff Analysis & Domain Classification

Map **each changed path** to domain(s) using the domain classification
table in `.claude/skills/e2e-patterns/SKILL.md`.

**Heuristic for gaps:** If the diff adds a **new function branch**,
**new reconciler parameter**, **new condition path**, or **new resource
type** in reconcile — treat that path as a **candidate e2e** unless a
spec already asserts the same outcome.

Produce a **concise** structured report covering:
- Purpose — one sentence
- Changes made — file-by-file, one bullet per file (max 2 lines each)
- Affected user journeys — bullet list of flow names only
- Reverse dependency surface — list of importing file paths (no prose)
- Risk classification — one line per area: `file/area: High|Medium|Low — reason`
- Upgrade / transition risk — MANDATORY if the PR touches a DaemonSet,
  StatefulSet, Deployment spec, or any cluster-scoped resource (2–3 bullets)
- Significance — one sentence

**Format rules:**
- Use bullet lists, not markdown tables, for risk classification.
- No filler prose between sections. Headings + bullets only.
- Target ≤80 lines total.

### Step 5 — Acceptance Criteria Extraction

Extract every acceptance criterion from the PR description, linked
Jira ticket, or local `spec.md` (Given/When/Then scenarios). Each
criterion becomes a required test target.

### Step 6 — Write the Report

Write Steps 3–5 to: `FEATURE_DIR/e2e/pr-analysis-report.md`

Structure:
- Purpose
- Existing Coverage Scan
- Changes Made
- Affected User Journeys
- Reverse Dependency Surface
- Risk Classification
- Upgrade / Transition Risk
- Acceptance Criteria
- Significance

Do not proceed to `/speckit-e2e-generate` until the report is complete.

## Auto-Chain

Once the report is written successfully, **immediately proceed** to
`/speckit-e2e-generate` without waiting for user input. Do not ask
for confirmation — the pipeline is designed to run end-to-end.
