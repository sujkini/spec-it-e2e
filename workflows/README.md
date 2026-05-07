# Workflows

Workflows are multi-step, resumable automation pipelines defined in YAML. They orchestrate Spec Kit commands across integrations, evaluate control flow, and pause at human review gates — enabling end-to-end Spec-Driven Development cycles without manual step-by-step invocation.

## How It Works

A workflow definition declares a sequence of steps. The engine executes them in order, dispatching commands to AI integrations, running shell commands, evaluating conditions for branching, and pausing at gates for human review. State is persisted after each step, so workflows can be resumed after interruption.

```yaml
steps:
  - id: specify
    command: speckit.specify
    input:
      args: "{{ inputs.spec }}"

  - id: review
    type: gate
    message: "Review the spec before planning."
    options: [approve, reject]
    on_reject: abort

  - id: plan
    command: speckit.plan
```

For detailed architecture and internals, see [ARCHITECTURE.md](ARCHITECTURE.md).

## Full Workflow Pipeline

The built-in `speckit` workflow runs the complete SDD + E2E test generation cycle:

```
Phase 1 — Spec-Driven Development:
  specify → acaudit → [review gate] → plan → planaudit → [review gate] → tasks → implement

Phase 2 — E2E Test Generation:
  [review gate] → e2e-analyze → e2e-generate → e2e-refine
```

### Phase 1: Feature Implementation

| Step | Command | Description |
|------|---------|-------------|
| `specify` | `speckit.specify` | Transform a feature description into a structured spec |
| `acaudit` | `speckit.acaudit` | Evaluate acceptance criteria completeness |
| `review-spec` | Gate | Human review of spec + AC audit |
| `plan` | `speckit.plan` | Generate implementation plan |
| `planaudit` | `speckit.planaudit` | Validate plan fidelity to spec |
| `review-plan` | Gate | Human review of plan |
| `tasks` | `speckit.tasks` | Break plan into dependency-ordered tasks |
| `implement` | `speckit.implement` | Execute tasks with atomic commits |

### Phase 2: E2E Test Generation

| Step | Command | Description |
|------|---------|-------------|
| `review-implementation` | Gate | Human review before E2E generation |
| `e2e-analyze` | `speckit.e2e-analyze` | Analyze implementation via PR, Jira, or local artifacts |
| `e2e-generate` | `speckit.e2e-generate` | Generate test plan + framework-specific test code |
| `e2e-refine` | `speckit.e2e-refine` | Iterative gap analysis and coverage refinement |

The E2E phase supports three input modes for `e2e-analyze`:
- **PR URL** — `https://github.com/org/repo/pull/123`
- **Jira ticket** — `PROJ-123` or a Jira URL
- **Local** (`--local` or no arguments) — reads `git diff main..HEAD` + spec-kit artifacts

When running the full workflow, the transition from Phase 1 to Phase 2 uses `--local` mode automatically, reading the implementation diff and spec artifacts produced during Phase 1.

### Ambient Code Platform

This workflow is also available as an Ambient Code Platform custom workflow via the `.ambient/ambient.json` manifest. Run it with:

```bash
acpctl create session --workflow-url <git-url> --workflow-path .
```

Or use "Custom Workflow..." in the Ambient UI and point to this repository.

## Quick Start

```bash
# Search available workflows
specify workflow search

# Install the built-in SDD + E2E workflow
specify workflow add speckit

# Or run directly from a local YAML file
specify workflow run ./workflow.yml --input spec="Build a user authentication system with OAuth support"

# Run an installed workflow with inputs (full SDD + E2E cycle)
specify workflow run speckit --input spec="Build a user authentication system with OAuth support"

# Check run status
specify workflow status

# Resume after a gate pause
specify workflow resume <run_id>

# Get detailed workflow info
specify workflow info speckit

# Remove a workflow
specify workflow remove speckit
```

### Running E2E Generation Standalone

You can also run the E2E skills independently (outside the full workflow) by invoking them directly:

```bash
# From a GitHub PR
/speckit-e2e-analyze https://github.com/org/repo/pull/123

# From a Jira ticket
/speckit-e2e-analyze PROJ-123

# From local spec-kit artifacts (after /speckit-implement)
/speckit-e2e-analyze --local

# Then generate and refine
/speckit-e2e-generate
/speckit-e2e-refine
```

## Running Workflows

### From an Installed Workflow

```bash
specify workflow add speckit
specify workflow run speckit --input spec="Build a user authentication system with OAuth support"
```

### From a Local YAML File

```bash
specify workflow run ./my-workflow.yml --input spec="Build a user authentication system with OAuth support"
```

### Multiple Inputs

```bash
specify workflow run speckit \
  --input spec="Build a user authentication system with OAuth support" \
  --input scope="backend-only"
```

## Step Types

Workflows support 10 built-in step types:

### Command Steps (default)

Invoke an installed Spec Kit command by name via the integration CLI:

```yaml
- id: specify
  command: speckit.specify
  input:
    args: "{{ inputs.spec }}"
  integration: claude        # Optional: override workflow default
  model: "claude-sonnet-4-20250514"   # Optional: override model
```

### Prompt Steps

Send an arbitrary inline prompt to an integration CLI (no command file needed):

```yaml
- id: security-review
  type: prompt
  prompt: "Review {{ inputs.file }} for security vulnerabilities"
  integration: claude
```

### Shell Steps

Run a shell command and capture output:

```yaml
- id: run-tests
  type: shell
  run: "cd {{ inputs.project_dir }} && npm test"
```

### Gate Steps

Pause for human review. The workflow resumes when `specify workflow resume` is called:

```yaml
- id: review-spec
  type: gate
  message: "Review the generated spec before planning."
  options: [approve, edit, reject]
  on_reject: abort
```

### If/Then/Else Steps

Conditional branching based on an expression:

```yaml
- id: check-scope
  type: if
  condition: "{{ inputs.scope == 'full' }}"
  then:
    - id: full-plan
      command: speckit.plan
  else:
    - id: quick-plan
      command: speckit.plan
      options:
        quick: true
```

### Switch Steps

Multi-branch dispatch on an expression value:

```yaml
- id: route
  type: switch
  expression: "{{ steps.review.output.choice }}"
  cases:
    approve:
      - id: plan
        command: speckit.plan
    reject:
      - id: log
        type: shell
        run: "echo 'Rejected'"
  default:
    - id: fallback
      type: gate
      message: "Unexpected choice"
```

### While Loop Steps

Repeat steps while a condition is truthy:

```yaml
- id: retry
  type: while
  condition: "{{ steps.run-tests.output.exit_code != 0 }}"
  max_iterations: 5
  steps:
    - id: fix
      command: speckit.implement
```

### Do-While Loop Steps

Execute steps at least once, then repeat while condition holds:

```yaml
- id: refine
  type: do-while
  condition: "{{ steps.review.output.choice == 'edit' }}"
  max_iterations: 3
  steps:
    - id: revise
      command: speckit.specify
```

### Fan-Out Steps

Dispatch a step template for each item in a collection (sequential):

```yaml
- id: parallel-impl
  type: fan-out
  items: "{{ steps.tasks.output.task_list }}"
  max_concurrency: 3
  step:
    id: impl
    command: speckit.implement
```

### Fan-In Steps

Aggregate results from fan-out steps:

```yaml
- id: collect
  type: fan-in
  wait_for: [parallel-impl]
  output: {}
```

## Expressions

Workflow definitions use `{{ expression }}` syntax for dynamic values:

```yaml
# Access inputs
args: "{{ inputs.spec }}"

# Access previous step outputs
args: "{{ steps.specify.output.file }}"

# Comparisons
condition: "{{ steps.run-tests.output.exit_code != 0 }}"

# Filters
message: "{{ status | default('pending') }}"
```

Supported filters: `default`, `join`, `contains`, `map`.

## Input Types

Workflow inputs are type-checked and coerced from CLI string values:

```yaml
inputs:
  spec:
    type: string
    required: true
    prompt: "Describe what you want to build"
  task_count:
    type: number
    default: 5
  dry_run:
    type: boolean
    default: false
  scope:
    type: string
    default: "full"
    enum: ["full", "backend-only", "frontend-only"]
```

| Type | Accepts | Example |
|------|---------|---------|
| `string` | Any string | `"user-auth"` |
| `number` | Numeric strings → int/float | `"42"` → `42` |
| `boolean` | `true`/`1`/`yes` → `True`, `false`/`0`/`no` → `False` | `"true"` → `True` |

## State and Resume

Every workflow run persists state to `.specify/workflows/runs/<run_id>/`:

```bash
# List all runs with status
specify workflow status

# Check a specific run
specify workflow status <run_id>

# Resume a paused run (after approving a gate)
specify workflow resume <run_id>

# Resume a failed run (retries from the failed step)
specify workflow resume <run_id>
```

Run states: `created` → `running` → `completed` | `paused` | `failed` | `aborted`

## Catalog Management

Workflows are discovered through catalogs. By default, Spec Kit uses the official and community catalogs:

> [!NOTE]
> Community workflows are independently created and maintained by their respective authors. GitHub and the Spec Kit maintainers may review pull requests that add entries to the community catalog for formatting and structure, but they do **not review, audit, endorse, or support the workflow definitions themselves**. Review workflow source before installation and use at your own discretion.

```bash
# List active catalogs
specify workflow catalog list

# Add a custom catalog
specify workflow catalog add https://example.com/catalog.json --name my-org

# Remove a catalog
specify workflow catalog remove <index>
```

## Creating a Workflow

1. Create a `workflow.yml` following the schema above
2. Test locally with `specify workflow run ./workflow.yml --input key=value`
3. Verify with `specify workflow info ./workflow.yml`
4. See [PUBLISHING.md](PUBLISHING.md) to submit to the catalog

## Environment Variables

| Variable | Description |
|----------|-------------|
| `SPECKIT_WORKFLOW_CATALOG_URL` | Override the catalog URL (replaces all defaults) |

## Configuration Files

| File | Scope | Description |
|------|-------|-------------|
| `.specify/workflow-catalogs.yml` | Project | Custom catalog stack for this project |
| `~/.specify/workflow-catalogs.yml` | User | Custom catalog stack for all projects |

## Repository Layout

```
workflows/
├── ARCHITECTURE.md                         # Internal architecture documentation
├── PUBLISHING.md                           # Guide for submitting workflows to the catalog
├── README.md                               # This file
├── catalog.json                            # Official workflow catalog
├── catalog.community.json                  # Community workflow catalog
└── speckit/                                # Built-in SDD + E2E cycle workflow
    └── workflow.yml
```

### E2E Skills Layout

```
.claude/skills/
├── speckit-e2e-analyze/SKILL.md            # PR/Jira/local analysis, risk classification
├── speckit-e2e-generate/SKILL.md           # Test plan + code generation
├── speckit-e2e-refine/SKILL.md             # Iterative gap analysis & refinement
├── e2e-patterns/SKILL.md                   # Ginkgo v2/Gomega/OpenShift patterns (reference)
└── e2e-constraints/SKILL.md                # Scope boundaries, style mandates (reference)

.cursor/skills/
├── speckit-e2e-analyze/SKILL.md            # Mirror of .claude/ skill
├── speckit-e2e-generate/SKILL.md           # Mirror of .claude/ skill
└── speckit-e2e-refine/SKILL.md             # Mirror of .claude/ skill

.ambient/
└── ambient.json                            # Ambient Code Platform workflow manifest
```
