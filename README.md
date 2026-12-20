# Task Ontology

**How does a language model’s capacity to generate possibilities become an agent’s ability to pursue a goal?**

A language model can produce many plausible continuations of the same prompt. A goal gives those possibilities a direction. It makes some futures desirable, rules others out, and leaves many differences between them irrelevant.

I think of a task as a relation between **the world as it is, the futures we would accept, and the means available to reach them**. An agent may have an incomplete view of all three. Part of solving a task is discovering what problem it is actually solving.

## What has to converge?

Imagine an agent that still considers a hundred explanations plausible. All of them call for the same reversible next step. Now imagine another agent weighing just two explanations. Each calls for an irreversible action that would be disastrous under the other.

The first agent can act. The second has a reason to investigate. **A decision can converge long before an explanation does.**

This is why I care about the structure of the remaining uncertainty. Which possibilities would lead us to act differently? An observation can help distinguish them. An action can change what the agent can reach. A single experiment can do both.

Sometimes the first sign of progress is that the space gets larger. The agent discovers a missing constraint, a new way to act, or a goal it had misunderstood. A system that forces early agreement can close off the path it needs.

## How structure accumulates

I see the same process at two timescales.

**Within a task**, the agent builds a working account of the world. It proposes alternatives, acts, observes consequences, and revises its account. Memory lets a discovery made early in the process constrain decisions much later. Feedback gives the agent a way to reopen a decision when its assumptions fail.

**Across tasks**, engineers decide which parts of that reasoning can be reused. A sequence of actions that repeatedly works becomes a tool. A condition that must hold across many solutions becomes a check. A distinction that matters only in some settings becomes a question the system must learn when to ask.

This is how I think about building AI systems. A *harness* gives the model ways to observe, act, remember, and receive feedback. A *scaffold* organizes how those capabilities are used in a particular problem space. Each design choice moves some judgment into the surrounding system and leaves other judgments to the model at run time.

As models improve, that boundary moves. A procedure that once needed to be spelled out may become something the model can discover for itself. **Which decisions should the system settle in advance, and which should stay open until it encounters the world?**

## Entropy and the cost of thought

Entropy is a useful lens once we say what we are uncertain about. A distribution over the next token, a distribution over possible states of the world, and a distribution over the user's possible intentions describe different things. A model can be highly confident about its next word while pursuing the wrong goal.

I think of tokens as part of the budget an agent spends to explore, decide, and execute. A few tokens can express a question whose answer eliminates most of the search. A long generation can carry out a decision already made. Token counts alone tell us little about how much uncertainty was resolved.

For a given budget, I want to understand how much of the search an agent can avoid, which alternatives it must preserve, and how it recognizes that it has reached an acceptable outcome.

## Reading the ontology

- [Primitives](./PRIMITIVES.md) describe the actor, goals, states, actions, constraints, and feedback that give a task its structure.
- [Dimensions](./DIMENSIONS.md) describe how tasks differ in observability, reversibility, ambiguity, and the cost of verification.
- [Benchmark maps](./BENCHMARK-MAPS.md), [case studies](./CASE-STUDIES.md), and [the original manifesto](./MANIFESTO.md) explore one application of this vocabulary, the design and interpretation of agent evaluations.
- [Glossary](./GLOSSARY.md) · [Contributing](./CONTRIBUTING.md)

## Citing the vocabulary

The archived v0.1.2 release is available on [Zenodo](https://doi.org/10.5281/zenodo.19839872). See [CITATION.cff](./CITATION.cff) for machine-readable metadata.

```bibtex
@software{chen_2026_task_ontology,
  author  = {Caesar Chen},
  title   = {{Task Ontology: A Substrate for Agent Evaluation}},
  year    = {2026},
  version = {0.1.2},
  doi     = {10.5281/zenodo.19839872},
  url     = {https://github.com/0error-ob/task-ontology}
}
```
