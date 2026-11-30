---
name: first-principles-research
description: Derive and test new research or design mechanisms from computing principles and philosophy. Use for broad computer science ideation, problem reformulation, cross-domain analogy, and design of algorithms, representations, systems, objectives, or inference.
---

# First-Principles Research

Use a concrete observation to find a design decision whose alternatives matter. Derive a small mechanism with a prediction that a competing explanation would miss. An established operator may enable a different formulation, and changing the formulation can matter more than adding model capacity.

## 1. Specify the task and locate the leverage

- Inspect the baseline, traces, examples, specification, measurements, or literature available. Identify a recurring failure, a resource tension, an invariant, or an unexpected success. Distinguish observed facts from hypotheses.
- State inputs, allowed observations, output, objective, and relevant costs. Label assumptions as task requirements, physical or mathematical limits, empirical regularities, or choices inherited from the baseline.
- Locate where the problem appears. Check observation, representation, interface, inference, optimization, evaluation, or incentives. Use an oracle, a minimal counterexample, or a trace to separate plausible locations. An oracle is a diagnostic bound and should use unavailable information only in evaluation.
- If the request is broad, pick a concrete task or an illustrative counterexample and give ideas at the requested level of detail.

## 2. Generate mechanisms from different assumptions

Choose a few lenses relevant to the bottleneck.

- Use [computing principles](references/principles.md) to change a data representation, algorithm, system boundary, guarantee, or allocation of resources.
- Use [philosophical lenses](references/philosophy.md) when identity, evidence, cause, explanation, time, meaning, or stakeholder values affect the task definition.
- Use [derivation methods](references/methods.md) if suggestions converge too early. Try an assumption reversal, a minimal counterexample, a structural analogy, or a change of objective or unit of analysis.
- Read [worked examples](references/cases.md) for the closest domain. Use [source notes](references/sources.md) to ground a principle or follow up on its origin.

Explore different changes, such as redesigning the state, changing what is predicted, or moving when a decision is made. Keep a simple candidate. Express each promising design as a state transition, an interface contract, an equation, or a short algorithm. Name what it replaces, what information it needs, and what it costs. For analogies, map relations and state a limit of the mapping.

## 3. Ask what would distinguish the design

- Give one predicted success case and one failure boundary. Name the strongest competing explanation and how its prediction differs.
- Start with a small, decision-changing test. Use a proof or counterexample for universal claims, replay or structured workloads for systems, and matched experiments for empirical claims. Match the data, compute, information access, and evaluation conditions that could explain the gain.
- Before claiming novelty, compare the actual mechanism against nearby work under multiple terms. Prefer original papers, specifications, or official artifacts. State what the search establishes and distinguish a proven result, an observation, and a proposal.
- Conclude with the next experiment or design decision. For a broad brainstorm, a short ranked set with one discriminating check per promising idea is enough. For a full proposal, report the evidence, changed assumption, mechanism, nearest known work, test, and result that would change the recommendation.
