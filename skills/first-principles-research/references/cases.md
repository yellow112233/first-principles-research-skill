# Worked examples across computer science

These sketches illustrate the workflow with familiar mechanisms and hypothetical problems. Establish the literature and collect evidence before treating any proposal as a contribution.

## Algorithms: repeat queries on a changing graph

**Observation.** The full scan dominates each reachability query, but a run may contain mostly local graph changes. **Assumption to change.** Every edit invalidates every cached answer. **Mechanism.** Record which edges a cached reachability witness uses. For deletions, discard witnesses that use the deleted edge. For insertions, separately account for newly reachable pairs when caching negative answers. **Test.** Compare with exact full recomputation under the same update sequence. Vary affected component size and check both correctness and cumulative cost. Start with positive witnesses if sound negative caching is expensive.

## Programming languages and compilers: prove a rewrite at the right level

**Observation.** A compiler simplification is valid for many expressions and changes behavior on an edge case. **Lens.** Syntax, semantics, and auxiliary assumptions. **Mechanism.** Express the rewrite as an equivalence over observable results with explicit preconditions for the arithmetic and effects at that point. Use a verifier or a simple static check to enforce them. **Test.** Compare optimized and original behavior with values near overflow or boundary cases under the declared language semantics. A counterexample under the preconditions refutes the rule.

## Distributed systems: retry the operation without repeating its effect

**Observation.** A request may be redelivered after its acknowledgement is lost. **Lens.** Identity through change and idempotence. **Mechanism.** Use a stable operation identifier. Commit the application mutation and its deduplication record atomically when both live in one durable store. For separate stores, state what invariant the protocol can actually provide. **Test.** Inject a failure before commit, after commit, and before reply. Include duplicates and delayed deliveries. Compare the final state with one logical execution per identifier under the stated retention policy.

## Databases: distinguish query planning from maintenance

**Observation.** A dashboard is slow even when only a small part of its input changes. **Lens.** Materialized state, dependency, and time. **Mechanism.** Maintain the affected portion of a summary from each change, with full rebuild available when change density is high. **Test.** Compare exact outputs with full recomputation. Vary updates per query, update locality, and retained state size. Include recovery after an interrupted update.

## Software architecture: hide a volatile decision behind an interface

**Observation.** Changing a storage format touches unrelated workflow code. **Lens.** Information hiding. **Mechanism.** Let callers depend on stable operations and observable semantics. Store format conversion, lookup, and version handling behind the module boundary. **Test.** Perform a format swap and compare the touched callers with the current design. Contract tests should include retry, version compatibility, and any query semantics that callers rely on.

## Human-computer interaction: expose what a user can undo

**Observation.** An interface reports a high completion rate, but users struggle to recover from a wrong selection. **Lens.** Human agency and the gap between a proxy and the task. **Mechanism.** Model reversible steps separately from commitment. Let users preview the consequential effect and reverse tentative choices. **Test.** Match task difficulty and compare completion, recovery time, incorrect commitments, and extra effort on correct paths. An improvement in completion alone leaves the recovery claim unresolved.

## Privacy-aware analytics: make the information flow part of the design

**Observation.** Two analytics requests ask for the same fields, but the recipients and purposes differ. **Lens.** Contextual integrity and information hiding. **Mechanism.** Express a permitted flow in terms of data, sender, recipient, purpose, and condition. Use pre-aggregated outputs where individual data are unnecessary. **Test.** Use approved synthetic cases with the same data and changed purpose or recipient. Measure legitimate task completion and correctness of the policy decision separately.

## Vision: local detail and global context

**Observation.** A low-contrast object spans very few pixels after resizing and is frequently missed. **Lens.** Multiresolution representation and evidence limits. **Mechanism.** First test uniform resolution with the same model. If an additional problem persists at equal resolution, use coarse context to allocate a budget for fine-scale evidence. **Test.** Compare whole-image input, fixed tiles, and selective refinement under comparable budgets. Group errors by target size and contrast. Include background-only images to detect false positives.

## World models: represent more than one reachable future

**Observation.** Two sequences share the same short observation history but can lead to different outcomes after the same action. **Lens.** Underdetermination and temporal abstraction. **Mechanism.** Hold several latent hypotheses and update them when a new observation distinguishes them. **Test.** In a small environment with known conditional outcomes, compare a longer-context single-state baseline and a matched-budget multi-hypothesis model. Evaluate calibration and decision regret. Distinguish uncertainty about hidden state from variability in transitions.

## Language models: decide when more evidence is worth reading

**Observation.** The same question has different correct answers across document versions. **Lens.** Provenance, interpretation, and value of information. **Mechanism.** Expose a choice between answering, asking for the version, or retrieving more evidence under a fixed budget. **Test.** Compare against always retrieving and a simple budget-matched rule. Score accuracy on the requested version, abstention, citation support, and retrieval cost. A simple rule that matches the proposal identifies the current limit of the evidence.

## Architecture and storage: separate access patterns

**Observation.** Sequential scans and random updates demand different properties from the same layout. **Lens.** Separation by access pattern and amortization. **Mechanism.** Stage writes in an update-friendly representation. Merge them into a scan-friendly layout when their volume or read cost crosses a threshold. **Test.** Compare with each fixed layout. Include write amplification, memory use, and p99 read and update latency across workloads with different read-to-write ratios.

## Networking: place feedback at the right scope

**Observation.** Several producers overload a shared queue despite each staying within its local rate limit. **Lens.** Local versus global constraints and feedback. **Mechanism.** Use queue feedback to adapt admission at the boundary where aggregate demand is observable. **Test.** Compare under steady loads and synchronized bursts at matched throughput targets. Record queue depth, latency, and allocation across producers. Look for oscillation caused by delayed feedback.

## Historical examples of a small mechanism change

- **Residual learning.** He and colleagues reformulated the target mapping around an identity reference. A block learns a correction `F(x)` and returns `x+F(x)` when the dimensions permit identity addition. The reusable question is which part of the desired result is already a reasonable default. [Deep Residual Learning for Image Recognition](https://arxiv.org/abs/1512.03385)
- **Logical clocks.** Lamport describes how the idea of causal order in relativity helped him interpret message ordering. Distributed events can be related by what could affect what. Logical timestamps can help build an order consistent with that relation. The reusable question is which ordering constraints correctness requires and which are implementation choices. [Lamport's account and original paper](https://www.microsoft.com/en-us/research/publication/time-clocks-ordering-events-distributed-system/)
