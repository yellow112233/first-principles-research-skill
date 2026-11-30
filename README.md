# First-Principles Research

[简体中文](README.zh-CN.md)

An Agent Skill for discovering design ideas across computer science. Start with a concrete failure, constraint, or unexpected success. Use principles from computing and questions from philosophy to change what a system computes, represents, observes, or guarantees. Then test the simplest design that follows.

- [Computing principles](skills/first-principles-research/references/principles.md) cover representation, decomposition, time, computation, reliability, and evaluation.
- [Philosophical lenses](skills/first-principles-research/references/philosophy.md) turn questions about identity, knowledge, causality, values, and other topics into design moves.
- [Derivation methods](skills/first-principles-research/references/methods.md) show how to expose a hidden assumption, transfer a mechanism, or construct a discriminating test.
- [Worked examples](skills/first-principles-research/references/cases.md) span algorithms, compilers, distributed systems, databases, programming, interfaces, privacy, vision, world models, and language models.

## Install in Codex

Use the Codex skill installer with the [skill directory](https://github.com/yellow112233/first-principles-research-skill/tree/main/skills/first-principles-research), or copy the complete `skills/first-principles-research/` folder to an Agent Skills directory your client discovers. In Codex, use `$first-principles-research` to invoke it explicitly.

> Use $first-principles-research to examine my design. Pick the weakest assumption, derive two mechanisms that make different predictions, and identify the cheapest experiment that can distinguish them.

The [skill instructions](skills/first-principles-research/SKILL.md) are the entry point. The [reading notes](skills/first-principles-research/references/sources.md) link to original work behind selected concepts. The cases illustrate how to reason about a design. Establish prior art and collect evidence before treating a proposal as a contribution.
