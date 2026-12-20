# Task Ontology

**How does an agent turn an open problem into a sequence of decisions it can justify?**

A few words can open up a large problem space. The user may have several goals in mind. Several explanations may fit what the agent sees, and each may suggest a different action. When I design an agent, I want to know which possibilities it should keep open, what would let it rule one out, and when it knows enough to act.

I think about this on two timescales. **During a run**, the agent narrows the problem by asking questions, trying things, and learning from the results. **Across runs**, engineers turn hard-won decisions into tools, constraints, and tests. The next agent starts with a smaller problem.

## What counts as shipped?

Suppose a team asks an agent how many changes it shipped last week. The repository records a single merge that week, a pull request into `release`. The default branch is `main`.

| What the team means by “shipped” | What the agent can say |
| --- | --- |
| A pull request was merged into any branch | One |
| A pull request was merged directly into the default branch | Zero |
| A change reached users | Unknown from this record. Check the deployment history. |

The most useful next action is a question for the team. Reading another thousand pull requests would leave all three interpretations open.

The team chooses the second definition. Now the agent can compare each merged PR's base branch with the repository's default branch at merge time. A pair of test cases can preserve that decision. A merge into `main` counts here. A merge into `release` does not. Run the same cases in a repository where `release` is the default and the answers should reverse.

That last test separates a rule worth reusing from an accident of the first example. **What should stay fixed when the setting changes?** This is the question I come back to when building a harness.

## How a harness shapes the search

I use *harness* for the system that gives the model tools, state, feedback, and limits. A *scaffold* is a particular way of organizing the work inside it. In the example above, the harness can expose branch metadata and run tests. The scaffold can ask the agent to settle the definition of “shipped” before it writes a query.

Different kinds of uncertainty call for different interventions.

| Open question | What can resolve it | What the system can retain |
| --- | --- | --- |
| What outcome does the user want? | A choice between examples with different outcomes | A scoped definition of the goal |
| What is true of the current environment? | An observation that distinguishes plausible explanations | A tool that makes the observation again on demand |
| Will this action have the intended effect? | A reversible trial and a check of the resulting state | A regression test and a recovery procedure |

Convergence can involve widening the search. Discovering that a team deploys from two branches may reopen a question that looked settled. A useful scaffold makes it possible to revisit that assumption without discarding everything else the agent has learned.

## Where entropy fits

Why stop short of making minimum entropy the goal? An agent that silently assumes “shipped” means “merged” can be perfectly certain and still produce the wrong report.

Measuring Shannon entropy would require a probability distribution over a specified set of alternatives. In practice, I ask **which remaining uncertainty could change what the agent should do next**.

Tokens are part of the cost of exploring possibilities and carrying out a plan. A short reply from the team can settle the meaning of “shipped.” Generating a long report may consume most of the tokens after that uncertainty is already gone.

I would test the harness twice. First, change the default branch and keep the team's definition fixed. Then keep the repository fixed and change the definition to “reached users.” In the first case the agent should reuse the rule. In the second it should recognize the limits of that rule and look for deployment records.

## The vocabulary

This repository describes the parts of a task and how they relate. The same vocabulary can guide agent design and help interpret an evaluation.

- [Primitives](./PRIMITIVES.md) and [dimensions](./DIMENSIONS.md) describe goals, state, tools, constraints, feedback, and the choices they leave open.
- [Benchmark maps](./BENCHMARK-MAPS.md) and [case studies](./CASE-STUDIES.md) apply the vocabulary to agent evaluation.
- [The original manifesto](./MANIFESTO.md) explains how evaluation design shapes the task an agent faces.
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
