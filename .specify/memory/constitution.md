<!--
Sync Impact Report
Version: (unversioned placeholder template) → 1.0.0
Modified principles: N/A (initial adoption — placeholders replaced with I–V)
Added sections: Quality, Security, and Open Source Stewardship; Development Workflow and Quality Gates
Removed sections: None
Templates:
  - .specify/templates/plan-template.md — ✅ updated (Constitution Check gates)
  - templates/plan-template.md — ✅ updated (Constitution Check gates)
  - .specify/templates/spec-template.md — ✅ reviewed, no mandatory-section changes
  - templates/spec-template.md — ✅ reviewed (identical to .specify copy)
  - .specify/templates/tasks-template.md — ✅ updated (constitution pointer)
  - templates/tasks-template.md — ✅ updated (constitution pointer)
  - templates/commands/*.md — ✅ reviewed; agent-specific-only guidance not present
Follow-up TODOs: None
-->

# Specify CLI (Spec Kit) Constitution

## Core Principles

### I. Spec-Driven Development First

Work MUST be grounded in written specifications before implementation is treated as
complete. The feature spec (`spec.md`) is the authoritative description of user
value and testable requirements; plans and tasks MUST trace to it. Silent scope
expansion beyond the spec is not permitted without an explicit spec amendment.

### II. CLI Contract and User Experience

The Specify CLI is a user-facing product: commands MUST behave predictably across
releases. Exit codes, stderr for errors, and stdout for normal output MUST remain
coherent and documented where behavior is non-obvious. Breaking changes to
commands, flags, or defaults require a deliberate compatibility decision and user-
visible migration guidance.

### III. Automated Testing (NON-NEGOTIABLE)

All changes that affect installable behavior, integrations, or packaged assets MUST
include or extend automated tests using the project’s standard toolchain (`pytest`).
Regressions in agent integrations, `specify init`, and template installation paths
MUST be caught in CI where feasible before merge.

### IV. Integration and Template Integrity

Templates, presets, and integration packages define how Spec Kit behaves in user
repositories. Modifications MUST keep authoring sources and bundled `specify_cli`
assets consistent with `pyproject.toml` packaging rules. New or altered integrations
MUST be covered by the integration test suite appropriate to their surface area.

### V. Observability, Versioning Discipline, and Restraint

Release versions MUST follow semantic versioning for this package. User-visible
breaking changes require a MAJOR version increment and clear notes. Error messages
and logs MUST be actionable and MUST NOT embed secrets or sensitive customer data.
Features not justified by an adopted spec or constitution amendment MUST NOT be
added (YAGNI).

## Quality, Security, and Open Source Stewardship

The project MUST comply with its declared open-source license and upstream
policies. Secrets, credentials, and environment-specific private data MUST NOT be
committed. Dependencies MUST be declared in `pyproject.toml` with appropriate
constraints; known-vulnerable dependencies MUST be remediated per maintainer
judgment and disclosure norms.

## Development Workflow and Quality Gates

Non-trivial changes SHOULD go through peer review. The default branch MUST remain
releasable: CI checks relevant to touched areas MUST pass before merge. The
constitution is non-negotiable for plan fidelity and analysis workflows unless this
document is explicitly amended. Runtime contributor guidance continues in
`README.md` and under `docs/`.

## Governance

This constitution supersedes informal practices when they conflict. Amendments MUST
be made through the same change control as code (for example a pull request) and
MUST update the **Version**, **Last Amended** metadata, and this HTML Sync Impact
Report. **MAJOR** increments indicate backward-incompatible governance or removal
redefinition of principles. **MINOR** increments add principles or materially expand
obligations. **PATCH** increments clarify wording without changing obligations.
Compliance with principles SHOULD be verified during review for changes that touch
CLI surfaces, templates, integrations, or governance docs.

**Version**: 1.0.0 | **Ratified**: 2026-05-04 | **Last Amended**: 2026-05-04
