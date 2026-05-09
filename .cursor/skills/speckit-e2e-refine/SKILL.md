---
name: "speckit-e2e-refine"
description: "Iterative gap analysis and code refinement — run multiple coverage audit cycles with scoring, rule compliance checks, and progressive code improvement."
argument-hint: "Optional: --iterations N to override cycle count"
compatibility: "Requires spec-kit project structure with .specify/ directory"
metadata:
  author: "skini"
  source: "spec-kit-e2e-gen/commands/refine.md"
user-invocable: true
disable-model-invocation: false
---


## User Input

```text
$ARGUMENTS
```

You **MUST** consider the user input before proceeding (if not empty).

## Configuration

<!-- ============================================================ -->
<!--  USER SETTING — change only this value to adjust iterations  -->
MAX_ITERATIONS = 2
<!-- ============================================================ -->

> The loop always runs exactly MAX_ITERATIONS times.
> There is NO early exit based on score. Every iteration completes,
> regardless of the score reached. This ensures full audit depth.
>
> Override by passing `--iterations N` in `$ARGUMENTS`.

## Goal

Run exactly MAX_ITERATIONS refinement cycles regardless of score.
Each cycle audits coverage gaps, checks rule compliance, and updates
the E2E code. All iterations MUST complete. Do NOT exit early based
on score.

## Prerequisites

Both of these **MUST** exist before this command runs:
- `FEATURE_DIR/e2e/pr-analysis-report.md` (from `/speckit-e2e-analyze`)
- Generated E2E test code (from `/speckit-e2e-generate`)

If either is missing, instruct the user to run the preceding command
first and stop.

## Reference Skills

Load and follow the patterns and constraints from these skills.
They are **immutable** — do not modify them during a run:
- `.claude/skills/e2e-patterns/SKILL.md` — framework patterns, code snippets, label
  vocabulary, assertion templates
- `.claude/skills/e2e-constraints/SKILL.md` — scope boundaries, style mandates,
  code generation phases

## Coverage Checklist

Audited in every Step 1 of each iteration. Use single-line format in
reports. Do NOT use a table or an "Evidence" column — the test case name
is sufficient evidence.

Dimensions (one line each in reports):
- Happy path: COVERED|PARTIAL|DEFERRED — <TC name or reason>
- Empty/zero state: …
- Error states: …
- Boundary conditions: …
- Transition/upgrade state: …
- Drift correction: …
- Node-level behaviour: …
- Assertion depth: …

---

## Iterative Loop

For N = 1 to MAX_ITERATIONS, execute Steps 1 → 3 in order.
After completing all MAX_ITERATIONS cycles, execute Step 4 once.

---

### Step 1 — Gap Analysis (run each iteration)

Load: current E2E code, pr-analysis-report.md, `.claude/skills/e2e-patterns/SKILL.md`.

> **Context reuse rule:** Audit the E2E code from your prior output
> context. Do NOT re-read files you wrote or edited in the current
> session unless the file was modified by an external process. The
> model already has the latest content from the previous turn. Only
> re-read a file if you did not write it and have not yet seen it.

**Audit Layer 1 — Coverage gaps**
Test cases missing relative to PR scope and acceptance criteria.

**Audit Layer 2 — Assertion depth gaps**
Tests that exist but are shallow: presence-only checks, happy-path-only,
or missing error/edge/boundary scenarios.

**Risk Area audit (MANDATORY)**
For every item in the Risk classification section of pr-analysis-report.md:
- COVERED — by which TC
- PARTIAL — field assertion only, no functional/behavioural test
- NOT COVERED — reason

**Coverage score (MANDATORY — compute fresh each iteration)**
Assign a single score (0–100) across the Coverage Checklist dimensions.
The following score box MUST appear in the gaps analysis output for
every iteration without exception:

```
┌─────────────────────────────────────────────────────────────┐
│  ITERATION N OF MAX_ITERATIONS                              │
│  Coverage Score    : XX / 100                               │
│  Delta from prev   : +/- YY pts  (Iteration 1: no delta)   │
└─────────────────────────────────────────────────────────────┘
```

Write all findings to `FEATURE_DIR/e2e/gaps-analysis.md` using this
**compact** append-only structure:

```markdown
## Iteration N — Gap Analysis

### Gaps
- GAP-01 [High] — <title> — OPEN|DEFERRED
- GAP-02 [Medium] — <title> — OPEN

### Risk Area Audit
- Risk 1: COVERED (TC-001)
- Risk 2: PARTIAL — field only
- Risk 3: NOT COVERED — <reason>

### Coverage Checklist (single-line format)
- Happy path: COVERED — TC-001
- Error states: PARTIAL — TC-003
- (list all 8 dimensions, one line each, no table)

### Score: XX/100 (delta: +YY)
```

NOTE: There is NO early exit. Even if the score reaches 100/100 on
iteration 1, continue to all remaining iterations to deepen assertions
and audit rule compliance. An iteration that finds no new gaps MUST
still produce Step 1 output stating "No new gaps found" and confirm
the score is unchanged, with delta = 0.

---

### Step 2 — Rule Compliance Analysis (run each iteration)

Load `.claude/skills/e2e-patterns/SKILL.md` and `.claude/skills/e2e-constraints/SKILL.md`.
Identify violations or patterns not yet covered by existing rules.
Add missing rules (additive only, never delete or rewrite existing).
Append any added rules to `FEATURE_DIR/e2e/rules-changelog.md`.

If no new violations or rule gaps are found, append:

```markdown
## Iteration N — Step 2: Rule Compliance Analysis
No violations found. No new rules required.
```

---

### Step 3 — E2E Code Update (run each iteration)

Inputs: gaps-analysis.md (both layers), `.claude/skills/e2e-patterns/SKILL.md`,
PR diff, acceptance criteria.

Update the E2E code to fill coverage gaps, deepen shallow assertions,
and fix rule violations found in this iteration.

Immediately append to `FEATURE_DIR/e2e/gaps-analysis.md`:

```markdown
## Iteration N — Step 3: Code Updates Applied
- GAP-01: <what changed>
- GAP-02: <what changed>
- GAP-N (informational): no code change
- (none): no gaps found this iteration — code unchanged
```

If no code changes were made, still append the section with "(none)".

---

### Step 4 — Final Status (run ONCE after all MAX_ITERATIONS complete)

Compute the final coverage score. Append to `FEATURE_DIR/e2e/gaps-analysis.md`:

```markdown
## Final Status: All MAX_ITERATIONS iterations complete.

### Iteration Coverage Score Progression
| Iteration | Score   | Delta | Open Gaps Closed          |
|-----------|---------|-------|---------------------------|
| 1         | XX/100  | —     | GAP-01, GAP-02            |
| 2         | YY/100  | +ZZ   | GAP-03                    |

### Remaining Gaps — Requires Human Review
(List every gap still OPEN, PARTIAL, or DEFERRED after all iterations.)

For each remaining gap:

#### [GAP-ID] [Severity] — <title>
**Status:** OPEN | PARTIAL | DEFERRED
**Domain:** <label from e2e-patterns skill label vocabulary>
**Why not closed in MAX_ITERATIONS iterations:**
  <concise reason — e.g. requires pre-PR cluster, requires node
   restart capability, production code change needed>
**Reviewer action required:**
  - [ ] <specific action the human reviewer must take>
  - [ ] <second action if applicable>
**Risk if unaddressed:** <one sentence on downstream impact>

### Final Coverage Score: N/100

### Certification Readiness
(Mark each item READY / NEEDS WORK / BLOCKED)
- OLM install / upgrade e2e          : ___
- SCC / security-context coverage    : ___
- RBAC least-privilege coverage      : ___
- runAsNonRoot / seccomp             : ___
- Drift correction coverage          : ___
```

---

## PR Creation (Optional)

After all iterations, offer to create a PR:
1. Branch: `qa/e2e-<key>-<short>`
2. Commit only `test/` + `output/`
3. Open PR, paste test-plan summary in body

## Constraints

- `.claude/skills/e2e-patterns/SKILL.md` must never be edited by the agent during a run.
- `.claude/skills/e2e-constraints/SKILL.md` must never be edited by the agent during a run.
- New rules may only be added additively. No deletions or rewrites.
- New rules must be general, not PR-specific.
- PR creation is executed only once, at the very end.
- gaps-analysis.md is append-only. Never overwrite previous iterations.
- Every test must set up its own data. No assumed pre-existing state.
- MAX_ITERATIONS is the authoritative iteration count. The loop always
  runs exactly MAX_ITERATIONS times. No early exit on score.
- If an iteration finds no new gaps, it must still produce Step 1,
  2, and 3 output confirming the score is unchanged and no
  violations were found. The score box is mandatory every iteration.

## Token Efficiency Rules

- **No subagents for known files.** Do NOT use Task/subagent tools to
  read known file paths. Use parallel Read tool calls directly instead.
- **No re-reading your own output.** Do NOT re-read files you wrote or
  edited in the current session. The content is already in your context
  from the turn you wrote it.
- **PR data is local.** After the Prerequisites step downloads the PR
  diff, all subsequent stages MUST read from the local folder. No further
  WebFetch or gh calls for PR content.
- **Reports stay compact.** Use bullet lists, not tables, for risk and
  checklist sections. Target ≤30 lines per iteration in gaps-analysis.md.

## Auto-Chain Complete

After all iterations finish and the Final Status is written, the E2E
pipeline is complete. Present the user with:
1. Final coverage score
2. Paths to all generated/updated files
3. Summary of remaining gaps (if any)
4. Offer to create a PR branch with the test changes
