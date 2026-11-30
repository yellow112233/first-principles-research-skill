---
name: first-principles-research
description: Derive and test new computer science research mechanisms from observed failures. Use for first-principles innovation, research directions, and architecture, objective, or inference design in computer vision, world models, language models, and other CS fields.
---

# First-Principles Research

Start from a failure that matters to the task. Derive a mechanism that could fix it. Make the mechanism simple enough to test against a credible alternative.

## Establish the failure

- Inspect the available baseline, data protocol, results, or examples. Write one specific failure statement with an observable quantity. If evidence is missing, make the failure a hypothesis or use a small counterexample.
- Specify inputs, allowed information, output, objective, and the relevant compute or data budget. Separate task requirements from defaults inherited from the current method.
- Identify the first place the desired information is lost, ignored, or unavailable. Distinguish observation, representation, optimization, inference, and evaluation failures. Use a diagnostic such as candidate oracle performance or matched-resolution evaluation to narrow the possibilities.

## Derive a mechanism

Choose two or three principles that might explain the failure. Useful moves include changing the prediction target to a residual, redrawing module boundaries around stable interfaces, changing the resolution or time scale of a representation, and delaying a decision until there is enough evidence. Use the [principles guide](references/principles.md) for concrete mappings from computing and philosophy.

For each plausible design:

1. State the assumption or interface that changes. Explain what information the new mechanism can use, retain, or expose.
2. Describe the smallest version in an equation, pseudocode, or an input-to-output description. State which existing steps it replaces or changes. List any assumption required for it to work.
3. Predict one condition where it should help and one where the benefit should disappear. Give a rival explanation with a different prediction.
4. Compare it to the closest known mechanisms, including relevant work under different terminology. When literature can be checked, use primary sources. Treat novelty as unresolved when the search is incomplete.

## Design a discriminating test

Use the cheapest test that can change the direction of the project. Start with the strongest simple control. Match data access, representation resolution, training or inference budget, and evaluation conditions where they could account for the result. State which metric or diagnostic separates the predictions, the subgroup where the effect should be visible, and what result would make the design worth dropping. Use full training after the result justifies it.

For an applied request, return the failure, changed assumption, minimal mechanism, closest prior work found, and next experiment. Prioritize a direction when the user needs a decision. For a quick brainstorm, a few distinct hypotheses with concrete tests can be enough. See [worked examples](references/cases.md) for vision, world models, and language models.
