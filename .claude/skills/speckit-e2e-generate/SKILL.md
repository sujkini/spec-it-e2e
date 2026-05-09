---
name: "speckit-e2e-generate"
description: "Generate E2E test plan and code from the analysis report — dedup against existing coverage, identify missing scenarios, write test cases, and produce framework-specific test code."
argument-hint: "Optional: PR number or 'local' to specify source context"
compatibility: "Requires spec-kit project structure with .specify/ directory"
metadata:
  author: "skini"
  source: "spec-kit-e2e-gen/commands/generate.md"
user-invocable: true
disable-model-invocation: false
---


## User Input

```text
$ARGUMENTS
```

You **MUST** consider the user input before proceeding (if not empty).

## Goal

Generate E2E test code with depth proportional to risk. Requires a
completed analysis report from `/speckit-e2e-analyze`.

## Prerequisites

The analysis report **MUST** exist at `FEATURE_DIR/e2e/pr-analysis-report.md`
before this command runs. If it does not exist, instruct the user to run
`/speckit-e2e-analyze` first and stop.

## Reference Skills

Load and follow the patterns and constraints from these skills.
They are **immutable** — do not modify them during a run:
- `.claude/skills/e2e-patterns/SKILL.md` — framework patterns, code snippets, label
  vocabulary, assertion templates
- `.claude/skills/e2e-constraints/SKILL.md` — scope boundaries, style mandates,
  code generation phases

## Outline

### Step 1 — Load Context

- Read `FEATURE_DIR/e2e/pr-analysis-report.md` (from the analyze stage)
- Read `FEATURE_DIR/spec.md` for acceptance criteria (if exists)
- Read `FEATURE_DIR/plan.md` for technical details (if exists)
- Read `FEATURE_DIR/tasks.md` for implementation tasks (if exists)
- Read the diff from `pull-requests/pr-<NUMBER>/all.diff` or `pull-requests/local/all.diff`

### Step 2 — Dedup Against Existing Coverage

For each scenario you might add, search the test directory:
```bash
rg '<keyword|CR kind|file base>' test/ --glob '*_test.go'
```

Apply the dedup decision matrix:

| If | Then |
| --- | --- |
| Same behavior + same assertions already exist | `skip` — document as covered |
| Same area, need more assertions | `extend` — same test or new test in **same** context |
| New scenario, file already has similar specs | `new-in-file` — new test in existing file |
| Genuinely new area | `new-file` only if a separate test file is justified (rare) |
| New scenario absent in repo but in upstream reference | `adapt-from-upstream` — rewrite using this repo's helpers |

### Step 3 — Identify Up to 10 Missing Scenarios

Pick up to **10** scenarios NOT covered after Step 2. **Prioritize**
categories the diff actually touches, then other gaps.

| # | Category | Focus |
| --- | --- | --- |
| 1 | Core | Primary functionality, lifecycle, operand management |
| 2 | Config edge | Invalid / boundary spec, webhooks, TTL, sizes |
| 3 | Dynamic | Runtime config changes, drift, rollouts |
| 4 | Integration | Cross-component deps, aggregate status, env propagation |
| 5 | Multi-tenant / NS | Selectors, cross-namespace, RBAC scope |
| 6 | Errors | Denied RBAC, missing CRD, crash recovery, cascades |
| 7 | Upgrade / compat | Upgrade path, version chain, uninstall |
| 8 | Performance | Scale scenarios, large rollouts (if missing) |
| 9 | Security | SecurityContext, SCC, least-privilege RBAC |
| 10 | Customer / Jira | Workflows and topologies from the ticket |

**Priority label per case:** `Critical` | `High` | `Medium`
**ID format:** `<TICKET>-TC-NNN` — e.g. `SPIRE-439-TC-001`, `PR-105-TC-001`

### Step 4 — Write test-cases.md

Create the output directory:
```bash
mkdir -p "output/pr-${PR_NUMBER}"
```

Write the test plan to `output/pr-<N>/test-cases.md` (or `output/local/test-cases.md`
for local mode). Fill all sections; steps must be concrete.

**Step quality bar:** every step = concrete command or API; every step
has **Expected**; note cleanup for created resources.

### Step 5 — Generate E2E Code

Load the analysis report and the test-cases.md just written.
Follow `.claude/skills/e2e-patterns/SKILL.md` for patterns, snippets, labels,
and repo layout.

Apply risk-proportional depth:
- **High risk** → all Coverage Checklist dimensions
- **Medium risk** → happy path + error states + at least two edge cases
- **Low risk** → happy path minimum

Additional mandatory rules:
1. For each security/config field changed in a High-risk area, generate
   one drift-correction test: manually set the field back to its pre-PR
   value and assert the system reconciles it back within the default timeout.
2. For each DaemonSet/StatefulSet/Deployment PodSpec change, generate
   one rolling-update test: verify new pods carry the new spec and the
   workload reaches Available with zero unavailable pods.
3. Every test must set up its own data and fixtures. No test may assume
   pre-existing state.

### Step 6 — Report

Output:
- Full path to the generated test files
- Full path to `test-cases.md`
- Summary: number of test cases, priority breakdown, dedup decisions

## Auto-Chain

Once test generation is complete, **immediately proceed** to
`/speckit-e2e-refine` without waiting for user input. Do not ask
for confirmation — the pipeline is designed to run end-to-end.
