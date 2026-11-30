# Principles for deriving a mechanism

Choose a principle based on the bottleneck. Each analogy needs a mapping to the system and a way to test it.

| Principle | Question that generates a design | Diagnostic or control |
| --- | --- | --- |
| Residual formulation | Is a useful estimate already available? Let a predictor learn the error left by that estimate. Define the reference and the correction, for example `y = b(x) + delta(x)`. Under what input conditions is the zero correction appropriate? | Keep the reference and data fixed. Compare a matched direct predictor, the reference alone, and the residual predictor. Measure where the reference already succeeds. |
| Information hiding and modularity | Which design choice will change independently of others? Define the smallest interface that the rest of the model needs to depend on. A boundary could pass calibrated evidence, a state, or a prediction error. | Swap one implementation through the interface. Test whether its calibration or accuracy survives the change on the claimed data split. |
| Hierarchy and abstraction | Which decisions should run at different spatial or temporal scales? Define what a coarse representation preserves, what it discards, and when finer evidence must be consulted. | Test one scale, a uniform multi-scale model, and the proposed hierarchy under comparable budgets. Inspect scale-dependent failures separately. |
| Invariance and equivariance | Which input change should preserve the answer? Which change should transform the answer in a predictable way? State the transformation and where the property must hold. | Use paired inputs with known transformations. Compare task accuracy and agreement with the expected relationship. |
| Underdetermination | Could two distinct underlying states produce indistinguishable available observations? If so, represent alternatives or uncertainty, ask for an additional observation when permitted, or defer a decision. | Use paired cases with shared observations and different hidden states. Test calibrated risk, information cost, and whether the proposed representation keeps both hypotheses. |
| Falsifiability and competing explanations | What result would disprove the proposed mechanism? Could resolution, extra parameters, leakage, or more compute produce the same reported result? | Predefine the comparison and the outcome that separates competing explanations. Use a matched control for the most plausible rival. |

## Transfer an analogy

List the entities and relationships in the source idea. Map each relevant relationship to a variable, operator, or test in the target task. Name the relation that fails to transfer. Use that limit to narrow the hypothesis.

For example, an identity path in residual learning provides a reference for a learned correction. A segmentation system with a strong coarse prediction can instantiate the same relation with a coarse mask and a boundary correction. Its output domain, error structure, and gradient behavior still require individual checks.

## Historical and methodological sources

- He et al. motivate residual learning by reformulating the target mapping relative to an identity input. The simple addition implements that choice in their experiments. [Deep Residual Learning for Image Recognition](https://arxiv.org/abs/1512.03385)
- Parnas describes modular decomposition around design decisions that a module can hide behind its interface. [On the Criteria To Be Used in Decomposing Systems into Modules](https://doi.org/10.1145/361598.361623)
- Gentner formalizes analogy in terms of matching relations. [Structure-Mapping: A Theoretical Framework for Analogy](https://doi.org/10.1207/s15516709cog0702_3)
- Sutton, Precup, and Singh give a formal example of separating action and decision scales. [Between MDPs and Semi-MDPs](https://doi.org/10.1016/S0004-3702(99)00052-1)
