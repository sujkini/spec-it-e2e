---
name: "e2e-constraints"
description: "ZTWIM scope boundaries, style mandates, code generation phases for E2E test generation"
compatibility: "Kubernetes Operator E2E testing with Ginkgo v2 on OpenShift"
metadata:
  author: "skini"
  source: "spec-kit-e2e-gen/references/e2e-constraints.md"
---

# ZTWIM E2E Constraints

These rules are always enforced when editing files under `test/` or `output/`.

---

## Scope Boundaries

| Rule | |
| --- | --- |
| **MAY edit** | Only `test/**` and `output/**` |
| **MUST NOT edit** | `cmd/`, `pkg/`, `api/`, `config/`, `go.mod`, `go.sum`, `Makefile`, `Dockerfile`, or anything else outside `test/` and `output/` |
| **Non-test fix needed** (missing export, etc.) | Put it in `test-cases.md` as a *suggestion*, do not change production code |
| **Constants** | In `test/e2e/utils/constants.go` — **append only**, never delete or rename existing entries |
| **Helpers** | Reuse `test/e2e/utils/utils.go`; do not copy-paste the same wait logic twice |
| **New specs** | **Never** add a second `It` that duplicates an existing one; **extend** or **skip** and cite `covered by <file>:<spec name>` |

**Pre-commit check (empty output required):**
```bash
git diff --name-only | grep -v '^test/' | grep -v '^output/'
```

---

## Operands (do not invent names)

`ZeroTrustWorkloadIdentityManager` (name `cluster`) aggregates four CRs:
- `SpireServer` (StatefulSet `spire-server`)
- `SpireAgent` (DaemonSet `spire-agent`)
- `SpiffeCSIDriver` (DaemonSet `spire-spiffe-csi-driver`)
- `SpireOIDCDiscoveryProvider` (Deployment `spire-spiffe-oidc-discovery-provider`)

---

## Style

- Idiomatic Go; small functions; handle errors.
- `It` blocks: linear story; use helpers for non-obvious steps; avoid deep nesting.
- Comments explain **why**, not a play-by-play of the code.
- **Format before committing:** all generated or edited Go must be `gofmt`-clean. Run `gofmt -l test/e2e/` as part of the scope check; zero output is required. When using `StrReplace` to edit inside `if/else if/else` chains, always match the indentation of the opening `if` for all `} else` continuations — mismatched indentation compiles but breaks readability and signals an edit error.

---

## Code Generation Phases

When generating Go code for tests:

1. **Phase 0** — Rerun discovery commands; list every `It` you might touch.
2. **Phase 1** — Dedup; **never** add parallel duplicate specs.
3. **Phase 2** — New immutable values → **append** `constants.go`. Shared logic used ≥2 times → `utils.go`. One-off → private in test file.
4. **Phase 3** — Implement: `It` + labels + helpers + `DeferCleanup`; no hardcoded values that already exist in `constants.go`.
5. **Phase 4** — `git diff --name-only` scope check + `gofmt -l test/e2e/` (both must produce empty output).
