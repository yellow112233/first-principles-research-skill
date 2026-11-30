# From an idea to a mechanism

Use one or two of these moves when a problem has several plausible formulations. Begin with the observed case and the constraint that makes it hard.

| Move | Procedure | What to test next |
| --- | --- | --- |
| Separate requirements from habits | List assumptions. For each one, ask whether the user, physics, math, or the baseline requires it. Remove an inherited choice and rederive the simplest valid solution. | Show one case the revised formulation can express. Verify that it still satisfies every real requirement. |
| Construct a minimal pair | Find two inputs or histories that look identical to the system but require different outputs. Change exactly one relevant relation if possible. | Locate the first representation where the pair collapses. Add only the observation or state required to tell the pair apart. |
| Change the unit of prediction | Try predicting an error, an equivalence class, a distribution, a relation, an event, or the next action instead of a raw object or state. | Compare the smallest direct baseline at equal information access and budget. Inspect the cases in which the change should matter. |
| Move a decision across a boundary | Change what is decided at ingest, training, inference, commit, or review. Move it to the step with the relevant information. | Check accuracy or correctness together with the cost introduced by earlier or later commitment. |
| Invert a requirement or sequence | Ask when the opposite would be useful. Try checking before generating, generating before checking, or updating only when evidence contradicts the current state. | Test which ordering reduces cost or error. Use an input in which the two orders disagree. |
| Separate a tension | Write the two desired properties explicitly. Ask whether they are needed at the same time, in the same region, for the same sample, or under the same conditions. | Compare adaptive allocation with a tuned fixed compromise at the same total cost. |
| Transfer a relation by analogy | Name the source entities and two relevant relationships. Map each to a target variable, operation, or guarantee. Name a relationship that breaks when transferred. | Build a small case where the transferred mechanism makes a different prediction. |
| Remove and rederive | Replace a component with a constant, an identity, or an oracle in analysis. Use the change to determine what minimal function the component needs to perform. | Compare the original, the simple substitute, and the replacement. Keep oracle information out of deployment. |
| Ask what makes the success possible | Start from a surprising success and list the conditions that may support it. Test one change at a time as well as a combination if the conditions could interact. | Report the range in which the finding holds. Use the measured boundary to motivate a more general mechanism. |

## Shape the evidence to the claim

- For a universal property, write the quantifier and assumptions. A counterexample can refute it. Use a proof or an exhaustive check over a declared finite scope to establish it.
- For an information limit, exhibit inputs that are equivalent under the allowed observations but have different required behavior. State which new observation or weaker guarantee could change the result.
- For a performance mechanism, keep strong baselines, information access, compute, and evaluation comparable. Report where the advantage appears and where it disappears.
- For a causal claim, identify interventions and plausible confounders. Distinguish a measured intervention effect from explanations that the available evidence cannot identify.
- For a user or societal claim, state whose outcome matters and how it will be measured. Use realistic tasks and explicit criteria for error, burden, or recoverability.

A compact proposal can use this form. **Observation → assumption → changed operation or guarantee → prediction → discriminating test.** Then compare with nearby work and name the next decision.
