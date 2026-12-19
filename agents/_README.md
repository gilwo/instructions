<!-- Use this guide to select an agent and prepare its input. The main README covers installation and command workflows. -->

# Choose an agent and prepare its handoff

Choose by the result you need. Give the agent a self-contained task: the question, relevant artifacts, constraints, and what counts as done. Pass prior results explicitly rather than assuming the agent has seen the conversation. See the [main README](../README.md) for installation and commands; do not install this guide as an agent.

## Research and investigation

| If the question is… | Use | Include in the handoff |
| --- | --- | --- |
| **How does this work?** You need an answer backed by external sources. | [`engineering-research`](engineering-research.md) | The question, target version and environment, and facts you need verified. |
| **Which option should we choose?** You need a decision, not just a list of differences. | [`engineering-compare`](engineering-compare.md) | Candidates (including the status quo), hard constraints, priorities, workload, and migration limits. |
| **Is this assertion true?** You need a verdict under stated conditions. | [`engineering-verify-claim`](engineering-verify-claim.md) | The exact assertion, its source, applicable versions, and conditions under which it must hold. |
| **Why did this happen?** You observed a symptom and need its cause. | [`engineering-diagnose-issue`](engineering-diagnose-issue.md) | Expected and actual behavior, reproduction steps, logs, configuration, versions, and recent changes. |

For example, “Does this client guarantee delivery order?” calls for claim verification. “Why did our client deliver messages out of order after a restart?” calls for diagnosis. If the task is to add a regression test to your change, use `test` instead. If the answer is in your own repository's conventions, inspect the repository or use the host's `Explore` agent when available.

A self-contained comparison request:

```text
/delegate engineering-compare Choose between a PostgreSQL-backed job queue and RabbitMQ for a billing service. We already operate PostgreSQL 16. Jobs require at-least-once delivery; peak load is 2,000 jobs/s. Minimize operational work first and migration cost second. Return a sourced decision memo. If the evidence cannot separate the options, name the measurement we need.
```

Research agents return reports, not patches. Research, comparison, and verification label evidence as Verified, Corroborated, Reported, or Inferred. Diagnosis records which hypotheses the evidence supports or rules out. An unresolved conclusion can satisfy an investigation; failure to perform a **required** check is a blocker. Include relevant versions, limits, and priorities up front so the agent need not guess or wait for clarification.

## Implementation, testing, and review

| Task | Use | Include in the handoff |
| --- | --- | --- |
| Implement an agreed change. | [`implementation`](implementation.md) | Scoped paths, acceptance criteria, repository conventions, allowed validation commands, and relevant research conclusions. Specify whether build-file changes are in scope: the prompt may add Makefile targets for repeated checks. |
| Test implemented behavior or explain a failing test. | [`test`](test.md) | Changed paths, implementation summary, critical cases, fixtures, test commands, and coverage requirements. State any limits on adding test targets. |
| Assess implemented code without modifying it. | [`review`](review.md) | Requirements, diff or changed files, project conventions, and actual test results. A review is not a substitute for a test run. |
| Critique a proposal before or during implementation. | [`design-reviewer`](design-reviewer.md) | A neutral design artifact, the problem, constraints, and current system. **Exclude** conversation history, your conclusions, and prior reviews. |

A typical handoff is `implementation` → `test` → `review`. Pass the implementation summary to testing, then pass both the summary and the test report to review. No `polish` agent is supplied. Use [`/design-review`](../commands/design-review.md) rather than invoking the design reviewer directly when you need the coordinator to save and reconcile reports. For blocked work, follow the [delegation skill](../skills/delegating-subagents/SKILL.md) rather than finishing the task in the coordinator.

## Model and tool limits

- **Engineering agents** set `model: inherit` and list `Read, Grep, Glob, Bash, WebSearch, WebFetch`. They do not list `Edit` or `Write`, but **Bash can still write files**. The prompts call for isolated, non-destructive experiments and disclosure of unavailable sources or failed checks. Enforce filesystem and network limits in the host sandbox.
- **Implementation and test** pin `claude-sonnet-5-5[1m]` and expect the target project to provide language tools and approved validation commands. A prompt that mentions a tool or permission does not configure it.
- **Code and design review** list only `Read, Grep, Glob`. The code reviewer pins `claude-sonnet-5-5[1m]`; the design reviewer pins `claude-opus-5-5[1m]`. Neither can run tests or write its report to disk with those tools.
- **Delivery and review agents** (`implementation`, `test`, `review`, `design-reviewer`) set `effort: xhigh` and `omitClaudeMd: true`. Check support in your host. Pass relevant project rules in the handoff rather than relying on automatic `CLAUDE.md` context.
