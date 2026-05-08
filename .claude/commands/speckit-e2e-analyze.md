---
description: "Analyze a PR, Jira ticket, or local spec-kit artifacts — scan existing test coverage, classify risk domains, extract acceptance criteria, and write an analysis report."
---

## User Input

```text
$ARGUMENTS
```

Read and follow the skill at `.claude/skills/speckit-e2e-analyze/SKILL.md` to complete this task.

The skill supports three input modes based on `$ARGUMENTS`:
- **PR URL** (contains `/pull/`) → GitHub PR analysis
- **Jira ticket** (`PROJ-123` or Jira URL) → Jira ticket analysis
- **`--local`** or no arguments → Local spec-kit artifacts (git diff + spec.md/plan.md/tasks.md)
