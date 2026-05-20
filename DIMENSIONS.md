# Dimensions

The properties along which tasks vary. Where [PRIMITIVES.md](./PRIMITIVES.md) gives the parts a task is built from, this document gives the *axes* on which two tasks built from those parts can differ.

A useful task description is not a category label ("coding," "dialog," "web") but a position in this space. The same primitive — say, *Feedback* — looks very different at high availability (an interactive shell) and at absence (a single-shot generation task with no in-trajectory signal).

Each entry below carries: a definition, a **scale** for the dimension, an **instrumentation note** for how to measure it from real artifacts, and **three worked examples** in distinct task contexts. The three-example requirement is the [extractive constraint](./CONTRIBUTING.md): a dimension that does not vary across at least three real task settings is not a dimension yet.

---

## 1. Goal clarity

**Scale.** Explicit / latent / contested.

**Instrumentation.** Count of independent reformulations of "what success looks like" before agreement; inter-rater agreement among evaluators on whether a sample trajectory succeeded.

**Examples.**
- *Coding with a held-out test suite*: **explicit** — the goal is "tests pass," and two evaluators will agree.
- *Customer-support agent under a policy*: **latent** — many resolution paths satisfy the policy; reasonable evaluators may disagree on whether a borderline case is acceptable.
- *Long-horizon research direction*: **contested** — domain experts disagree on what would count as a successful answer, and that disagreement is durable.

Goal clarity is not the same as oracle availability. A task can have a perfectly clear goal that is nonetheless impossible to verify cheaply.

---

## 2. State observability

**Scale.** Full / partial / hidden.

**Instrumentation.** Ratio of state variables exposed to the agent versus total state required to act optimally.

**Examples.**
- *MMLU and most static QA*: **full** — the input contains everything needed to answer.
- *SWE-bench*: **partial** — the full repo exists, but the agent must build a working map; relevant state is large and only some is loaded into context.
- *Production incident debugging*: **hidden** — much of the relevant state lives server-side, behind logs the agent cannot directly query without privileged tools.

Observability is a property of the task, not of the agent. Adding context-window size or RAG addresses observability by *changing the task* — that is exactly the point.

---

## 3. Determinism

**Scale.** Fully deterministic / bounded stochastic / open-ended.

**Instrumentation.** Variance in valid target states given identical initial states; count of distinct correct outputs accepted by the success predicate.

**Examples.**
- *Arithmetic, format conversion, rule-based classification*: **fully deterministic** — one correct output, derivable by algorithm.
- *Bug localization with multiple valid patches*: **bounded stochastic** — a finite set of acceptable solutions, none uniquely correct; the success predicate accepts any of them.
- *Research synthesis, open-ended generation, long-horizon planning*: **open-ended** — the target state is an equivalence class with no enumerable boundary; correctness is contested or context-dependent.

Determinism is not a property of the agent's approach; it is a property of the task's target state. A task can be open-ended even when the agent treats it deterministically.

---

## 4. Decomposition depth

**Scale.** Single-shot / shallow (2–5 steps) / deep (6+).

**Instrumentation.** Minimum number of distinct subgoals visible in successful trajectories; depth of the call/dependency tree in agent traces.

**Examples.**
- *Single factual lookup or arithmetic*: **single-shot**.
- *Renaming a function across a project*: **shallow** — locate references, edit, verify.
- *Multi-file refactor or SWE-bench bug fix*: **deep** — locate, understand, patch, test, verify, explain, often with iteration.

Decomposition depth is not the same as time horizon. A task can be deep but quick (compiled in milliseconds) or shallow but slow (one step that takes hours).

---

## 5. Tool dependence

**Scale.** None / optional / required.

**Instrumentation.** Performance gap between a tool-less baseline and a tool-augmented agent on the same task.

**Examples.**
- *Pure language tasks (sentiment, paraphrase)*: **none** — tools add no value.
- *Math word problems*: **optional** — calculators help but are not strictly required for capable models.
- *Web automation, code execution, real-world browsing*: **required** — bare LLMs cannot complete these tasks regardless of capability.

Tool dependence is what makes most "agent benchmarks" not directly comparable to LLM benchmarks. A leaderboard mixing the two is comparing different tasks.

---

## 6. Feedback latency

**Scale.** Immediate / delayed / terminal-only.

**Instrumentation.** Median elapsed time (or steps) between an actor action and the signal that informs the next action.

**Examples.**
- *REPL or interactive shell*: **immediate** — every action returns observable consequence within milliseconds.
- *Edit-compile-test cycles*: **delayed** — many edits before a single test run.
- *Long-horizon strategy, annual planning*: **terminal-only** — no in-trajectory feedback; only end-state evaluation.

Tasks with high feedback latency punish agents that lack credit-assignment skill, even when their underlying capability is identical.

---

## 7. Environment mutability

**Scale.** Static / actor-driven / exogenous.

**Instrumentation.** Variance in observation given identical action sequences across replays.

**Examples.**
- *Frozen QA datasets*: **static** — same input, same output, every time.
- *Code editing in a sandbox*: **actor-driven** — only the agent's own actions change the world.
- *Browser tasks (WebArena, OSWorld), live APIs, multi-agent settings*: **exogenous** — pages re-render, sessions expire, other agents act between the actor's steps.

Exogenous mutability is the largest single source of evaluation variance for the same agent on the same task.

---

## 8. Failure reversibility

**Scale.** Reversible / costly / irreversible.

**Instrumentation.** Existence and cost of an undo path; count of downstream systems that depend on the affected state.

**Examples.**
- *Local code patch in a sandbox*: **reversible** — `git reset` or container teardown undoes everything.
- *Sent email, posted comment, deployed staging change*: **costly** — partial undo possible, full reputation/state restoration is not.
- *Settled financial transaction, dropped database, executed missile launch*: **irreversible** — no undo at any cost.

Reversibility is the dimension along which "evaluable in a benchmark" diverges most from "deployable in the world."

---

## 9. Context locality

**Scale.** Local / repo-scale / cross-system.

**Instrumentation.** Number of distinct files, services, or knowledge sources that must be consulted to complete a successful trajectory.

**Examples.**
- *LeetCode-style problems*: **local** — the function under test and its docstring suffice.
- *Real-world repo bugs*: **repo-scale** — multiple files, the test suite, and conventions encoded across the project.
- *Production incident spanning microservices*: **cross-system** — logs in one service, schema in another, deploy history in a third.

A leaderboard score on local-context tasks transfers poorly to repo-scale tasks, and almost not at all to cross-system tasks. Treating "coding ability" as a single quantity hides this.

---

## 10. Ambiguity load

**Scale.** Low / medium / high.

**Instrumentation.** Information-completeness ratio of the input; intent specificity (how much of the goal must be inferred rather than stated).

**Examples.**
- *"Solve x² = 4"*: **low** — input fully specifies the problem.
- *"Make the homepage feel faster"*: **medium** — actionable, but the agent must guess what the user means by *feel*, what trade-offs are acceptable, and what counts as *enough*.
- *"Help us understand customer churn"*: **high** — half the work is converting the prompt into a specific question.

Ambiguity load measures how much of the task is *task definition* the agent must do for itself.

---

## 11. Verification hardness

**Scale.** Cheap / expensive / undecidable.

**Instrumentation.** Cost ratio of verification to production for one task instance.

**Examples.**
- *Sorted-output verification* or *code-passes-test*: **cheap** — verify in O(n) where production is O(n log n) or worse.
- *Architectural design review, multi-component code review*: **expensive** — a senior engineer-hour per artifact.
- *Long-horizon ethics or safety judgment*: **undecidable in-task** — no in-horizon protocol that all evaluators would accept.

Verification hardness composes badly with low oracle availability. When both are high, reported scores measure the rater pool more than the agent.

---

## 12. Coordination requirement

**Scale.** Solo / human-in-loop / multi-agent.

**Instrumentation.** Count of non-actor decision-makers whose actions are required on the critical path to completion.

**Examples.**
- *Code patch passing a test suite*: **solo** — no other actor required.
- *Pair-programming workflow, IDE assistant*: **human-in-loop** — a human must accept, reject, or steer at decision points; latency and legibility become first-class.
- *Cross-team incident response, supply-chain operation*: **multi-agent** — multiple agents (and humans) coordinate; protocol design dominates capability.

Coordination requirement determines whether *reliability* and *legibility* are first-class success criteria or merely nice-to-have properties.

---

## 13. Regression risk

**Scale.** None / local / global.

**Instrumentation.** Count of invariants the task can violate while still satisfying its operational oracle (i.e., how often pass-by-oracle is failure-by-system).

**Examples.**
- *Pure function with full behavioral test coverage*: **none** — passing tests implies correctness within the task scope.
- *Refactor in a legacy codebase with partial coverage*: **local** — adjacent modules may break in untested ways.
- *Schema migration in a production system*: **global** — downstream services, ETL pipelines, and analytics dashboards may break in ways the migration's own oracle cannot see.

Regression risk is the dimension that makes a "passing" agent dangerous. It is what most current benchmarks structurally cannot measure, because their oracle is the only ground truth in the loop.

---

## 14. Evidence surface

**Scale.** Spec-only / behavior-visible / test-visible / source-visible / privileged.

**Instrumentation.** List which evidence channels the actor may inspect before and during the run: task statement, documentation, executable behavior, visible tests, hidden-test feedback, source code, logs, traces, production data, or human demonstrations.

**Examples.**
- *Black-box CLI reproduction*: **behavior-visible** — the actor may read docs and run the target executable, but cannot inspect source code or the hidden tests. The task is largely specification discovery.
- *Coding benchmark with public tests*: **test-visible** — the actor can inspect issue text, repo state, and some tests; hidden tests remain outside the evidence surface. The task is patching under partial oracle visibility.
- *Reference implementation control*: **source-visible** — the actor may inspect or reuse the reference source. This is no longer the same task as a cleanroom reconstruction, even if the final executable is evaluated by the same harness.

Evidence surface is distinct from state observability. State observability asks how much of the world-state required for success is visible. Evidence surface asks which *kinds of proof or guidance* the task permits the actor to use. Opening visible tests, source code, or production logs changes the task, not merely the convenience of solving it.

---

## 15. Spec recoverability

**Scale.** High / Low-discriminable / Non-discriminable.

**Instrumentation.** For each failing test case: count distinct hypotheses (changes to the implementation) that could account for the observed output diff, given only the actor's allowed evidence surface. High = 1–2 hypotheses. Low-discriminable = small enumerable set, narrowable by targeted discriminating probes. Non-discriminable = hypothesis space not enumerable or too large for feasible probe coverage under the allowed evidence.

Note: spec recoverability is always measured relative to an evidence surface (dimension 14). The same task can be non-discriminable at behavior-visible evidence and fully recoverable at source-visible evidence. Changing the evidence surface changes this dimension — it changes the task.

**Examples.**
- *Format-conversion tool with documented grammar (e.g., YAML↔JSON)*: **high** — output diff on a failing case directly identifies the missing format rule. A complete behavioral specification is recoverable from input/output pairs.
- *Static analysis tool with configurable suppression rules*: **low-discriminable** — a failing case narrows to a small hypothesis set (which suppression option is wrong); a few discriminating probes isolate the rule.
- *Code clone detection where group sort order depends on internally-ordered AST node type constants*: **non-discriminable** (at behavior-visible evidence) — any of 49! constant orderings is observationally equivalent under feasible probing. The correct ordering is an implementation-contingent artifact, not a semantic specification.

Spec recoverability interacts directly with routing decisions in spec-discovery tasks (cleanroom benchmarks, tool reimplementation). High-recoverability tasks reward iterative probing. Non-discriminable tasks require a route switch to higher-evidence approaches before implementation begins. Continuing to probe a non-discriminable task burns budget without narrowing the hypothesis set.

A related subtype: **implementation-contingent oracle artifacts** — oracle scoring requirements that pin to historical implementation choices with no semantic necessity. These are structurally non-discriminable under behavior-visible evidence, and cleanroom failure on such tasks is a task structure property, not a model capability signal.

**Interface dependence**: spec recoverability is always relative to the declared evidence surface (dim 14). A task non-discriminable under behavior-visible evidence may be fully recoverable under source-visible evidence. Changing the evidence surface changes the task's claim boundary, not merely its convenience.

**Interface refinement**: before declaring non-discriminable, check whether any targeted probe — using only currently allowed evidence channels — can produce different signatures under competing hypotheses. If no such probe exists within the allowed evidence surface, the task is non-discriminable at the current level. Switching to a wider evidence surface is a claim change, not a solution to the original task as defined.

---

## How dimensions compose

Two tasks may share every primitive yet differ across these dimensions in ways that determine which agents succeed and which fail. A task description is complete when it specifies both primitive configuration and dimensional position. [BENCHMARK-MAPS.md](./BENCHMARK-MAPS.md) maps existing benchmarks onto this space. [CASE-STUDIES.md](./CASE-STUDIES.md) traces how dimensional differences produce behavioral differences in agents.
