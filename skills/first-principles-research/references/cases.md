# Worked examples

These sketches illustrate how to turn a problem into a test. They are research hypotheses and may overlap with existing methods.

## Vision: detail lost by resizing

Suppose a low-contrast object spans three pixels after resizing and is frequently missed. At those scales, whole-image context and local detail may require different treatments. Compare the same visual baseline and an evidence-enhanced variant on whole images and on fixed tiles. Keep tiling and merge rules identical within each resolution condition. Group the results by object size and local contrast. If the gap largely follows resolution in both models, first preserve spatial detail. If an additional effect persists at equal resolution, test an architecture that computes fine evidence at high resolution and uses coarse context for disambiguation. Include a background-only test to check whether additional detail increases false positives.

## World models: uncertainty in observations and transitions

Suppose two sequences have the same short-term observation history but different likely future states after an action. Ask whether a deterministic latent state collapses the alternatives. Keep the same observations, actions, and backbone. First test a small paired environment where the correct conditional outcomes are known. Compare one latent prediction with a matched-budget representation that maintains several hypotheses and merges them only when new evidence permits. Measure future-state calibration and action regret. If a longer matched context removes the ambiguity, a shorter-context diagnosis may explain the original failure.

## Language models: deciding when to gather evidence

Suppose the same question has different correct answers in different document versions. The answer may be underdetermined before reading the relevant version. Give the model an explicit decision over answering, abstaining, or requesting a document under a fixed budget. Start with a frozen reasoner and a simple rule or supervised selector. Compare against always retrieving and fixed-cost routing at the same average budget. Measure answer accuracy, abstention, citations tied to the requested version, and retrieval cost on version-sensitive examples. If fixed-cost routing matches the proposed selector, focus on the evidence interfaces or on the diagnostic.
