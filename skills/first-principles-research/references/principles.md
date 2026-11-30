# Computing principles

Pick the principle whose assumptions match the bottleneck. Use the last column to turn a promising design into a claim that can be checked.

## Representation and information

| Principle | Design move | Check |
| --- | --- | --- |
| Change of representation | Move to coordinates where the operation is local, sparse, linear, or easier to compare. Account for conversion costs. | Compare the complete pipeline, including encoding and decoding. |
| Residual formulation | Preserve a useful estimate and learn its correction. Define what a zero correction means. | Compare a matched direct predictor, the reference alone, and the residual formulation. |
| Invariance and equivariance | Preserve the output under a nuisance transformation, or make it transform predictably when the task requires it. | Use paired inputs with known transformations. Check which information the property discards. |
| Sufficient statistics | Pass a compact summary when downstream decisions can be made from it under stated assumptions. | Find two inputs that share the summary but require different answers. |
| Sparsity and locality | Restrict computation to active variables or interactions with a known spatial, temporal, or dependency range. | Stress-test dense or long-range cases and include indexing overhead. |
| Indirection | Assign stable handles so a changing location or implementation can be resolved independently. | Move or replace an object while preserving reference semantics. |
| Canonicalization | Give equivalent inputs a common representative when the task admits a stable equivalence relation. | Check false merges, missed equivalences, and behavior under round trips. |
| Multiresolution representation | Retain coarse structure and reveal details only where the decision depends on them. | Match the measurement or compute budget and group errors by scale. |

## Structure and interfaces

| Principle | Design move | Check |
| --- | --- | --- |
| Abstraction | Replace internals with an interface that exposes the properties needed for reasoning. | Find a client that requires information omitted by the interface. |
| Information hiding | Place a decision likely to change behind a stable boundary. Make replacement behavior explicit. | Swap the implementation and trace which clients need changes. |
| Separation of concerns | Split behaviors that vary independently, such as candidate generation and candidate selection. | Test each behavior in isolation and then test their interaction. |
| Composition | Define component contracts and the conditions under which local properties imply a global result. | Find a composition where individually valid components violate a system property. |
| Hierarchy and near-decomposability | Group strongly coupled elements and summarize interactions between groups at a coarser level. | Compare weak and strong cross-group coupling and measure the cost of coordination. |
| Recursion and divide-and-conquer | Split the problem into smaller instances with a specified base case and merge rule. | Check termination, reconstruction, and the cost of imbalanced splits. |
| Conservation and invariants | Name a property that every permitted transition must preserve. Use it to simplify the state space. | Try to violate the invariant through rare interleavings or boundary cases. |
| End-to-end placement | Put a guarantee where enough information is available to check it. Lower layers can still improve performance. | Show which failure remains when the guarantee is implemented solely inside a component. |

## Time and adaptation

| Principle | Design move | Check |
| --- | --- | --- |
| State and observation | Represent the information needed for future decisions separately from immediate measurements. | Give the same observation different histories and check whether behavior should differ. |
| Partial ordering and causality | Represent only the dependencies required by correct behavior. Leave independent events unordered. | Permute independent events and check the declared equivalence of outcomes. |
| Temporal abstraction | Make some decisions on a longer time scale, with explicit termination or handoff conditions. | Check behavior when the appropriate decision horizon changes abruptly. |
| Incremental computation | Propagate changes through affected dependencies and reuse valid prior results. | Compare full recomputation under both sparse and widespread changes. |
| Feedback and adaptation | Observe a discrepancy, correct it, then update using the system's response. | Check delay, stability, and whether errors amplify over repeated updates. |
| Deferred and speculative work | Delay optional computation until demand is known, or do tentative work with bounded rollback. | Test tail latency, wasted work, and changes in workload predictability. |
| Memory and forgetting | Retain, summarize, expire, or invalidate evidence according to its future relevance. | Test shifting conditions and revisits after evidence was discarded. |

## Computation and resource allocation

| Principle | Design move | Check |
| --- | --- | --- |
| Reduction and duality | Convert the task into a better-understood problem, or solve an equivalent dual formulation if the relationship holds. | Establish which solutions and guarantees transfer, then measure conversion costs. |
| Lower bounds and impossibility | Ask whether the available information or resources make the requirement unattainable. | State the computational model and construct a pair of indistinguishable cases or a lower-bound argument. |
| Precomputation and amortization | Spend resources once to reduce the cost of many related operations. | Evaluate total cost across the intended workload and its update rate. |
| Caching and reuse | Reuse a result when its dependencies still justify that result. | Test stale state, invalidation, and workloads with low hit rates. |
| Memoization and dynamic programming | Reuse repeated subproblems indexed by sufficient state. | Prove which histories share a subproblem and measure state explosion. |
| Approximation | Relax precision or optimality under a declared error model. | Show the error and resource trade-off, especially on worst cases. |
| Randomization | Use sampling or randomized choices to break symmetry, estimate a quantity, or avoid bad deterministic cases. | Report variation, failure probability, and the role of adversarial inputs. |
| Structure-guided search | Exploit a bound, monotonicity, or partial solution to prune work. | Verify pruning correctness and test cases with weak bounds. |
| Parallelism and scheduling | Separate work with independent dependencies and schedule the bottleneck explicitly. | Measure communication, critical path, utilization, and tail latency. |

## Reliability and operational guarantees

| Principle | Design move | Check |
| --- | --- | --- |
| Redundancy and diversity | Use independent information, replicas, or checks where a single failure should be tolerated. | Inject common-mode failures and test whether redundancy is still useful. |
| Idempotence | Define the effect of repeating the same operation and record enough identity to enforce it. | Replay requests or events around failures and response loss. |
| Convergence and monotonicity | Restrict or merge updates so replicas can reach compatible results under allowed delivery schedules. | Reorder, duplicate, and delay events under the specified assumptions. |
| Transactions and compensation | Make related changes atomic where possible or define compensating actions and observable intermediate states. | Interrupt the process between writes and check recovery. |
| Backpressure | Propagate capacity information upstream to limit accumulation. | Measure queue depth, throughput, and tail latency under bursts. |
| Fail-safe defaults | Choose behavior for missing evidence, failed validation, or uncertain states with explicit costs. | Inject missing or corrupted input and inspect the declared guarantee. |
| Least privilege and isolation | Give each component access only to the information and operations it needs. | Map expected and unexpected dependencies in an authorized test environment. |
| Observability and provenance | Preserve the events, inputs, and versions needed to explain or reproduce a result. | Try to explain a failure from the recorded evidence alone. |

## Objectives, evaluation, and decision-making

| Principle | Design move | Check |
| --- | --- | --- |
| Surrogate objectives | Optimize a tractable quantity whose relation to the target is explicitly stated. | Find cases where the surrogate improves while the intended outcome deteriorates. |
| Multi-objective optimization | Keep competing costs visible or cast one requirement as a constraint. | Trace the trade-off frontier and identify cases where an aggregate score changes the decision. |
| Uncertainty and abstention | Preserve multiple hypotheses or defer action when evidence is insufficient. | Measure calibration and error at matched coverage or cost. |
| Value of information | Acquire extra evidence only when it can change a consequential decision enough to justify its cost. | Compare with fixed-budget acquisition and a simple baseline. |
| Counterexamples and oracle bounds | Use the smallest failing case or an idealized component to localize the bottleneck. | Check that the oracle cannot leak information into real inference. |
| Reproducibility | Make data, execution, and evaluation conditions explicit so the claim can be retested. | Rerun from a clean state or in a second environment. |

See [source notes](sources.md) for selected originals and [worked examples](cases.md) for full applications.
