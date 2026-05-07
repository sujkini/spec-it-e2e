---
name: "e2e-patterns"
description: "Ginkgo v2/Gomega/OpenShift E2E test patterns, labels, assertion templates, and domain classification"
compatibility: "Kubernetes Operator E2E testing with Ginkgo v2 on OpenShift"
metadata:
  author: "skini"
  source: "spec-kit-e2e-gen/references/e2e-patterns.md"
---

# ZTWIM E2E Patterns Reference

**Repo:** `openshift/zero-trust-workload-identity-manager` — Ginkgo v2, Gomega, OLM, OpenShift.

**Role:** Senior SDET specializing in Kubernetes Operators, Ginkgo v2, and OpenShift Security.

**When to apply:** Any work that adds, extends, or refactors e2e tests. Active even if the current file is not under `test/`.

---

## C. Ginkgo / Gomega (required patterns)

- Structure: `Describe` → `Context` → `It` with `By()` for phases.
- Async: `Eventually(...).WithTimeout(...).WithPolling(...).Should(...)` — OLM: prefer **≥ 60s** where CSV/install is involved.
- "Does not change": `Consistently` (e.g. ConfigMap drift under CreateOnlyMode).
- Shared install order: top-level `Ordered` + `BeforeAll` (cheap global setup) + `BeforeEach` with `context.WithTimeout(..., utils.TestContextTimeout)` and `DeferCleanup(cancel)`.
- **Every new `It`:** at least one `Label(...)` from the list in **D** below.

**Snippet references** (use repo helpers, do not reimplement long waits by hand):
- Condition waits: `WaitForSpire*Conditions`, `WaitForZeroTrustWorkloadIdentityManagerConditions`
- Rollouts: `WaitFor*RollingUpdate` then `WaitFor*Available` / `WaitFor*Ready`
- OLM: `FindOperatorSubscription`, `PatchSubscriptionEnv`, `WaitForDeploymentEnvVar`
- Config: `GetNestedStringFromConfigMapJSON` — for CR-in-ConfigMap checks
- CR updates: `UpdateCRWithRetry` + `DeferCleanup` restore
- New namespace for test data: create + `DeferCleanup(Delete)`

**Minimal patterns:**

```go
// Per-test timeout (match existing e2e_test.go style)
BeforeEach(func() {
    var cancel context.CancelFunc
    testCtx, cancel = context.WithTimeout(context.Background(), utils.TestContextTimeout)
    DeferCleanup(cancel)
})
```

```go
// Drift must NOT be fixed (CreateOnlyMode)
Consistently(...).WithTimeout(30*time.Second).WithPolling(5*time.Second).Should(...)

// Drift must be fixed (mode off)
Eventually(...).WithTimeout(utils.DefaultTimeout).WithPolling(utils.DefaultInterval).Should(...)
```

**Condition polling:**
```go
utils.WaitForSpireServerConditions(testCtx, k8sClient, crName, map[string]metav1.ConditionStatus{
    "ServiceAccountAvailable": metav1.ConditionTrue,
    "Ready":                   metav1.ConditionTrue,
}, utils.DefaultTimeout)
```

**Rolling update tracking:**
```go
initialGen := deployment.Generation
// … apply CR change …
utils.WaitForDeploymentRollingUpdate(testCtx, clientset, name, ns, initialGen, utils.ShortTimeout)
utils.WaitForDeploymentAvailable(testCtx, clientset, name, ns, utils.DefaultTimeout)
```

**Pod lifecycle verification (old pods gone, new pods running):**
```go
oldPodNames := make(map[string]struct{})
for _, pod := range pods.Items { oldPodNames[pod.Name] = struct{}{} }
// … trigger change …
Eventually(func() bool {
    newPods, _ := clientset.CoreV1().Pods(ns).List(ctx, opts)
    for _, p := range newPods.Items {
        if _, old := oldPodNames[p.Name]; old { return false }
        if p.Status.Phase != corev1.PodRunning { return false }
    }
    return true
}).WithTimeout(utils.DefaultTimeout).WithPolling(utils.DefaultInterval).Should(BeTrue())
```

**Post-rollout container health check (mandatory after every `WaitFor*Available` when the diff touches a DaemonSet/StatefulSet `SecurityContext` or `PodSpec`):**
`WaitForDaemonSetAvailable` confirms the desired count is met but does not detect silent crash loops or OOM kills that can coexist with a technically Available workload. Always follow availability waits with a container-status sweep:
```go
pods, err := clientset.CoreV1().Pods(ns).List(ctx, metav1.ListOptions{LabelSelector: label})
Expect(err).NotTo(HaveOccurred())
for _, pod := range pods.Items {
    for _, cs := range pod.Status.ContainerStatuses {
        Expect(cs.State.Waiting).To(BeNil(),
            "container %s in pod %s is in Waiting state (CrashLoopBackOff/OOMKilled?)", cs.Name, pod.Name)
        Expect(cs.RestartCount).To(BeNumerically("<", 3),
            "container %s in pod %s has restarted %d times", cs.Name, pod.Name, cs.RestartCount)
    }
}
```

**SecurityContext verification (all containers):**
```go
for _, pod := range pods.Items {
    for _, c := range pod.Spec.Containers {
        Expect(c.SecurityContext.RunAsNonRoot).To(Equal(ptr.To(true)))
        Expect(c.SecurityContext.AllowPrivilegeEscalation).To(Equal(ptr.To(false)))
        Expect(c.SecurityContext.Capabilities.Drop).To(ContainElement(corev1.Capability("ALL")))
    }
}
```

**ReadOnlyRootFilesystem exec probes (required when the diff sets `ReadOnlyRootFilesystem: true` and pods are running):**
Phase and log checks are indirect; they do not confirm enforcement. Add both probes using `utils.ExecInPod`. A log scan alone is insufficient:
```go
// Probe 1: confirm root filesystem rejects writes.
_, stderr, execErr := utils.ExecInPod(ctx, ns, podName, containerName,
    []string{"sh", "-c", "touch /.rofs-probe 2>&1; true"})
Expect(stderr).To(ContainSubstring("read-only file system"),
    "container %s root filesystem must reject writes", containerName)

// Probe 2: confirm a known writable volume-backed path is accessible.
stdout, _, execErr := utils.ExecInPod(ctx, ns, podName, containerName,
    []string{"ls", "/path/to/volume-backed-dir"})
Expect(execErr).NotTo(HaveOccurred(),
    "volume-backed write path must be accessible in container %s", containerName)
_ = stdout
```
Apply to every `It` that asserts `ReadOnlyRootFilesystem: true` on a workload with running pods. Include both probes, not just one.

**Exec UID check when SCC uses `RunAsAny` (required when `RunAsUser.Type: RunAsAny`):**
Spec-level `runAsNonRoot` / `runAsUser` checks are necessary but not sufficient when the SCC defers UID selection to the image default. Add an exec probe after spec assertions:
```go
stdout, _, err := utils.ExecInPod(ctx, ns, podName, containerName, []string{"id", "-u"})
Expect(err).NotTo(HaveOccurred(), "failed to exec 'id -u' in container %s of pod %s", containerName, podName)
Expect(strings.TrimSpace(stdout)).NotTo(Equal("0"),
    "container %s in pod %s must not run as UID 0; SCC RunAsAny defers to the image default", containerName, podName)
```
If `id` is unavailable in the image, read `/proc/self/status` via `cat /proc/self/status | grep ^Uid`. Always document which containers were probed and which were skipped with a reason.

**Pod log error scan (required when the diff changes `HostNetwork`, `DNSPolicy`, `ReadOnlyRootFilesystem`, or related SCC fields):**
Functional assertions (SVID issuance, Available state) can succeed while DNS failures or filesystem errors accumulate silently in logs. Add this scan *before* asserting the functional outcome. Combine all error patterns in one loop to avoid duplicate log fetches:
```go
By("Scanning pod logs for network/filesystem errors after policy change")
for _, pod := range pods.Items {
    req := clientset.CoreV1().Pods(ns).GetLogs(pod.Name, &corev1.PodLogOptions{
        TailLines: ptr.To(int64(100)),
    })
    rawLogs, logErr := req.DoRaw(ctx)
    Expect(logErr).NotTo(HaveOccurred(), "failed to get logs from pod %s", pod.Name)
    logStr := string(rawLogs)
    Expect(logStr).NotTo(ContainSubstring("no such host"),
        "pod %s must not have DNS lookup failures", pod.Name)
    Expect(logStr).NotTo(ContainSubstring("network unreachable"),
        "pod %s must not have network unreachable errors", pod.Name)
    Expect(logStr).NotTo(ContainSubstring("connection refused"),
        "pod %s must not have connection refused errors", pod.Name)
    Expect(logStr).NotTo(ContainSubstring("read-only file system"),
        "pod %s must not have read-only filesystem errors", pod.Name)
}
```

**Resource limits verification:**
```go
utils.VerifyContainerResources(pods.Items, expectedResources)
```

**ConfigMap deep field validation:**
```go
value, found, err := utils.GetNestedStringFromConfigMapJSON(ctx, clientset, ns, cmName, key, "server", "log_level")
Expect(err).NotTo(HaveOccurred())
Expect(found).To(BeTrue())
Expect(value).To(Equal("debug"))
```

**Namespace isolation for test data:**
```go
testNS := &corev1.Namespace{ObjectMeta: metav1.ObjectMeta{Name: "e2e-<domain>-test"}}
Expect(k8sClient.Create(testCtx, testNS)).To(Succeed())
DeferCleanup(func(ctx context.Context) { _ = k8sClient.Delete(ctx, testNS) })
```

---

## D. Ginkgo `Label` vocabulary (at least one per `It`)

`install-health`, `security-context`, `rbac`, `configmap`, `controller-manager`, `reconciliation`, `negative-input-validation`, `negative-permission-validation`, `upgrade`, `olm-lifecycle-install`, `olm-upgrade-path`, `olm-uninstall`, `olm-dependency-management`, `csv-versioning`, `openshift-scc`, `openshift-rbac-scoping`, `openshift-network-policy`, `openshift-image-scanning`, `openshift-monitoring`, `openshift-logging`, `openshift-audit`, `openshift-version-compat`, `openshift-fips-mode`

**Example:** `It("…", Label("reconciliation", "configmap"), func() { … })`

---

## E. Repo layout and APIs (do not deviate)

| File | Role |
| --- | --- |
| `test/e2e/e2e_suite_test.go` | `BeforeSuite` clients, `TestE2E` — keep thin |
| `test/e2e/e2e_test.go` | All specs; one `Ordered` `Describe("Zero Trust Workload Identity Manager")` |
| `test/e2e/utils/constants.go` | **Append-only** names, env var keys, timeouts |
| `test/e2e/utils/utils.go` | Shared helpers only |

**Constants to reuse (excerpt):** `OperatorNamespace`, `OperatorDeploymentName`, `OperatorSubscriptionNameFragment`, `OperatorLogLevelEnvVar`, `CreateOnlyModeEnvVar`, `SpireServer*`, `SpireAgent*`, `SpiffeCSIDriver*`, `SpireOIDCDiscoveryProvider*`, `SpiffeHelper*`, `DefaultInterval`, `ShortInterval`, `DefaultTimeout`, `ShortTimeout`, `TestContextTimeout` — **read `constants.go` for exact strings; do not hardcode duplicates.**

**Helpers to reuse (excerpt):** `GetKubeConfig`, `GetClusterBaseDomain`, `GetTestDir`, `WaitForCRDEstablished`, `WaitForPod*`, `WaitForDeployment*`, `WaitForStatefulSet*`, `WaitForDaemonSet*`, `WaitForSpire*Conditions`, `WaitForZeroTrustWorkloadIdentityManagerConditions`, `VerifyContainerResources`, `VerifyPodLabels`, `VerifyPodScheduling`, `VerifyPodTolerations`, `FindOperatorSubscription`, `PatchSubscriptionEnv`, `WaitForDeploymentEnvVar`, `GetDeploymentEnvVar`, `GetUpgradeableCondition`, `WaitForUpgradeableStatus`, `UpdateCRWithRetry`, `DefaultAttestationSpiffeHelperConfig`

---

## F. OLM, OpenShift, Red Hat (mindset + checklist)

- **OLM:** Installation paths must go through **Subscription / InstallPlan / CSV**, not ad-hoc `apply` of operator manifests unless the test's purpose is different.
- **OpenShift:** Tests assume a real OCP cluster; default SCC is `restricted-v2`. SPIRE Agent has custom SCC `spire-agent` — validate if you touch that surface.
- **SecurityContext** (typical check on operand pods / containers when relevant): `runAsNonRoot: true`, `allowPrivilegeEscalation: false`, `capabilities.drop: [ALL]`, `seccompProfile.type: RuntimeDefault`
- **seccompProfile two-tier check (mandatory for every operand pod security `It`):** OCP may inject `RuntimeDefault` via SCC admission rather than setting it in the pod spec. A bare `if SeccompProfile != nil { ... }` silently passes when the field is absent and provides no certification value. Always use both tiers in the same `It`:
  ```go
  // Tier 1: container-level field (explicitly set in pod spec).
  if c.SecurityContext.SeccompProfile != nil {
      Expect(c.SecurityContext.SeccompProfile.Type).To(Equal(corev1.SeccompProfileTypeRuntimeDefault),
          "container %s must use RuntimeDefault seccomp profile", c.Name)
  } else {
      // Tier 2: confirm OCP admission will inject it via the custom SCC.
      scc := &securityv1.SecurityContextConstraints{}
      Expect(k8sClient.Get(ctx, types.NamespacedName{Name: sccName}, scc)).To(Succeed())
      Expect(scc.SeccompProfiles).To(ContainElement("runtime/default"),
          "seccompProfile absent from pod spec; SCC %s must list runtime/default so OCP admission injects it", sccName)
  }
  ```
  Both tiers must appear in the same `It` block. Neither is optional.
- **Certification checklist to sanity-check the plan** (warn if all missing): OLM install, SCC, RBAC least privilege, image signing/scan (if in scope), metrics, audit, OCP version compatibility, uninstall, securityContext.

---

## G. Domain Classification Table

Map each changed path to domain(s):

| Path pattern | Domains (pick all that apply) |
| --- | --- |
| `api/*_types.go` | `reconciliation`, `negative-input-validation` |
| `pkg/controller/*_controller.go` | `reconciliation`, `controller-manager` |
| `pkg/controller/*/scc.go` | `openshift-scc`, `security-context` |
| `pkg/controller/*/{daemonset,statefulset,deployment}.go` | `controller-manager`, `security-context` |
| `pkg/controller/*/configmap.go` | `configmap`, `reconciliation` |
| `pkg/controller/*/{rbac,role}.go` | `rbac`, `openshift-rbac-scoping` |
| `config/rbac/` | `rbac`, `openshift-rbac-scoping` |
| `config/crd/` | `negative-input-validation`, `csv-versioning` |
| `config/webhook/` | `negative-input-validation`, `webhook` |
| `config/manager/` | `install-health`, `controller-manager` |
| `config/manifests/` | `olm-lifecycle-install`, `csv-versioning` |
| `test/` | informational (existing coverage only) |

---

## I. OpenShift SCC resource assertion patterns

When a test fetches and asserts `SecurityContextConstraints` fields:

- Import the typed client — **do not** use the unstructured client for SCCs:
  ```go
  import securityv1 "github.com/openshift/api/security/v1"
  ```
- SCCs are **cluster-scoped**; fetch with an empty namespace:
  ```go
  scc := &securityv1.SecurityContextConstraints{}
  err := k8sClient.Get(ctx, types.NamespacedName{Name: "my-scc"}, scc)
  Expect(err).NotTo(HaveOccurred(), "failed to get SCC %s", "my-scc")
  ```
- Assert boolean fields directly (`bool`, not `*bool`):
  ```go
  Expect(scc.AllowHostNetwork).To(BeFalse())
  Expect(scc.AllowHostPID).To(BeTrue())
  Expect(scc.ReadOnlyRootFilesystem).To(BeTrue())
  ```
- Assert pointer fields with `Equal(ptr.To(...))`:
  ```go
  Expect(scc.AllowPrivilegeEscalation).To(Equal(ptr.To(false)))
  ```
- Assert `RequiredDropCapabilities` with `ContainElement`:
  ```go
  Expect(scc.RequiredDropCapabilities).To(ContainElement(corev1.Capability("ALL")))
  ```

---

## J. Pod SCC binding verification

To confirm a pod is actually admitted under the expected SCC (not a privileged fallback), check the admission-controller annotation on every pod:

```go
for _, pod := range pods.Items {
    sccAnnotation, ok := pod.Annotations["openshift.io/scc"]
    Expect(ok).To(BeTrue(), "pod %s must carry the openshift.io/scc annotation", pod.Name)
    Expect(sccAnnotation).To(Equal("expected-scc-name"),
        "pod %s must be admitted under the expected SCC", pod.Name)
}
```

Apply this pattern whenever the operator manages a custom SCC. It verifies that the SCC policy is enforced by the admission controller, not just that the SCC resource exists.
