# KEP-style design: `prefer-annotated-cpus` CPU Manager policy option

**Status:** Alpha (gated by `CPUManagerPolicyAlphaOptions`)
**SIG:** sig-node
**Component:** kubelet / CPU Manager static policy

> This is an in-tree design note in KEP form. If promoted, the canonical KEP
> belongs in `kubernetes/enhancements` under `keps/sig-node/`.

## Summary

Add a per-pod annotation that lets a workload *hint* a preferred set of CPU IDs
for exclusive (pinned) allocation under the CPU Manager **static** policy. The
hint is best-effort: the allocator honors the hinted CPUs only when they are
currently free, and silently falls back to the normal topology-aware allocation
for any CPUs it cannot satisfy. The behavior is opt-in via a new static policy
option, `prefer-annotated-cpus`, gated behind the existing
`CPUManagerPolicyAlphaOptions` feature gate.

## Motivation

The static policy allocates exclusive CPUs deterministically from topology and
availability; a pod cannot express *which* physical CPUs it would prefer. Some
operators want to co-locate latency-sensitive pods on specific CPUs (e.g. CPUs
adjacent to a NIC's NUMA-local cores, or away from CPUs handling host IRQs)
without writing a custom scheduler/allocator or an out-of-tree kubelet patch.

Today the only influence points are node-wide policy options and NUMA-level
Topology Manager hints — neither expresses concrete CPU IDs, and neither is
per-pod.

### Goals

- Allow a pod to express a *preferred* set of CPU IDs for exclusive allocation.
- Keep it strictly best-effort: never fail admission, never break exclusivity,
  never violate existing alignment guarantees (`full-pcpus-only`, etc.).
- Opt-in and node-scoped via a gated policy option, consistent with how other
  static policy options ship.

### Non-Goals

- **Hard pinning.** This proposal does not guarantee a pod gets exactly the CPUs
  it asked for, and does not fail/evict when the hint cannot be met.
- **Cross-pod arbitration.** No conflict resolution between two pods that hint
  overlapping CPUs beyond first-come-first-served against the free pool.
- **Scheduling.** The scheduler is unaware of the hint; it remains the
  operator's responsibility to land the pod on a node with suitable free CPUs.
- Changes to the container runtime (containerd/CRI-O). The allocation decision
  stays entirely in the kubelet.

## Proposal

### User-facing API

A pod sets an annotation whose value is a Linux cpuset-format list:

```yaml
metadata:
  annotations:
    cpumanager.kubernetes.io/preferred-cpus: "0-3,8"
```

The annotation only takes effect for containers that qualify for exclusive
allocation under the static policy (Guaranteed QoS, integer CPU request) **and**
only when the node's kubelet is configured with:

```
--cpu-manager-policy=static
--cpu-manager-policy-options=prefer-annotated-cpus=true
--feature-gates=CPUManagerPolicyAlphaOptions=true
```

### Semantics

For each qualifying container, at allocation time the policy:

1. Parses the annotation into a `CPUSet`. A missing annotation, a disabled
   option, or a malformed value all resolve to "no preference" (the malformed
   case is logged, never fatal).
2. Intersects the preferred set with the **currently free** assignable pool.
3. Takes up to `min(requested, free∩preferred)` CPUs from that intersection
   *through the normal `takeByTopology`*, so SMT/uncore/`full-pcpus-only`
   constraints still apply to the preferred chunk.
4. Fills any remaining requested CPUs via the existing path (NUMA-aligned hint
   first, then default packing/distribution).

Because step 2 restricts to the free pool, exclusivity is preserved by
construction — the hint can never steal a CPU already pinned to another
container.

### Precedence vs. Topology Manager

When both an annotation and a Topology Manager NUMA affinity hint are present,
the **annotation is applied first**. Rationale: the annotation is an explicit,
intentional operator/workload request, whereas the NUMA hint is an automatic
alignment heuristic. The remainder of the request (if the hint is smaller than
the request) still respects the NUMA affinity. This precedence is a deliberate
choice and is covered by tests; it can be revisited before beta.

## Design details

Implementation is confined to the static policy:

- `policy_options.go`: new `PreferAnnotatedCPUsOption = "prefer-annotated-cpus"`
  constant, added to `alphaOptions`; new `PreferAnnotatedCPUs bool` field on
  `StaticPolicyOptions`; parsing in `NewStaticPolicyOptions`.
- `policy_static.go`:
  - `PreferredCPUsAnnotationKey = "cpumanager.kubernetes.io/preferred-cpus"`.
  - `preferredCPUs(pod)` parses the annotation (empty set when disabled/absent/
    malformed).
  - `allocateCPUs(...)` gains a `preferredCPUs` parameter and a leading
    best-effort stage; the NUMA-aligned stage now operates on the remainder so
    the two stages never double-count.

No changes to state/checkpoint format, the reconcile loop, or the CRI
`UpdateContainerResources` path: the selected `CPUSet` flows out exactly as
before. Containerd/CRI-O require no changes — they transcribe the resulting
`cpuset_cpus` string into the cgroup.

### Interaction with `full-pcpus-only`

Because the preferred chunk is routed through `takeByTopology`, a hint that
names a single SMT thread may cause its sibling to be taken as well, or the
thread to be skipped, in order to preserve core alignment. This is acceptable
for a soft hint and is documented behavior rather than a bug.

## Test plan

Unit tests (`pkg/kubelet/cm/cpumanager`):

- `TestStaticPolicyAddPreferredCPUs`:
  - preferred CPUs fully available → honored exactly;
  - partially available → free subset honored, remainder filled by allocator;
  - none available → clean fallback to default allocation;
  - malformed annotation → ignored, default allocation;
  - option disabled → annotation ignored;
  - annotation takes precedence over a NUMA affinity hint.
- `TestPolicyOptionsAvailable`: option is available only under
  `CPUManagerPolicyAlphaOptions`, unavailable otherwise.

E2E (follow-up): node e2e under `test/e2e_node` exercising a Guaranteed pod with
the annotation on a multi-core node and asserting the resulting cgroup cpuset.

## Graduation criteria

- **Alpha (this change):** behind `CPUManagerPolicyAlphaOptions`; unit tests.
- **Beta:** node e2e coverage; decision on precedence vs. Topology Manager;
  consider surfacing whether the hint was honored (metric/event).
- **GA:** soak in production-like environments; documentation in k8s.io.

## Alternatives considered

- **Hard pin (must-honor).** Requires admission-time validation, cross-pod
  conflict detection, and failure/eviction semantics. Significantly larger and
  riskier; deferred.
- **New field in PodSpec/container resources.** Heavier API surface and a longer
  graduation path; an annotation gated by a policy option matches how the static
  policy already ships experimental behavior.
- **Out-of-tree kubelet patch.** Avoids upstreaming but carries a per-release
  rebase burden and no shared semantics.
