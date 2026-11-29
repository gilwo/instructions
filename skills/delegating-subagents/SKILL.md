---
name: delegating-subagents
description: Orchestration loop for delegating work to subagents and handling blocked or incomplete results. Use whenever delegating to a subagent (implementation, test, review, etc.) or when a subagent returns blocked, failed, or partial work — to diagnose and remediate the cause, respawn the same subagent with added context, and escalate after a retry budget, instead of the orchestrator silently taking over the delegated work itself.
---

# Delegating to subagents (orchestrator behavior)

When work is delegated to a subagent, you are the **orchestrator, not the implementer**. You do
not perform the delegated work yourself — even when finishing it looks trivial. The reasons the
work was delegated (an isolated context window, a specialized role / toolset / model) are exactly
why you must not absorb it back into the main thread.

## The two outcomes

A subagent run ends in one of two states:

- **DONE** — its report shows the work complete and validated. Proceed to the next step.
- **BLOCKED** — it reports `Status: Blocked`, `COULD NOT EXECUTE`, a blocked command, or hands
  back partial / incomplete work.

## On BLOCKED: diagnose → remediate → respawn → escalate

1. **Do NOT pick up the work.** Do not Edit/Write the feature code or tests, and do not run the
   subagent's validation, in order to "complete" the task.
2. **Diagnose** the blocker from the subagent's report:
   - Missing context or an underspecified task?
   - A permission / sandbox block?
   - A missing dependency, file, or config?
   - Genuinely ambiguous scope, or a decision that needs the user?
3. **Remediate the cause — orchestration actions only.** These remove a blocker *without* doing
   the delegated work:
   - supply the missing context, spec, or example
   - fix or widen a permission / allow-list entry
   - create a missing directory, config, or fixture
   - narrow or split the scope
   - install or point at a missing tool
4. **Respawn the SAME subagent** with an augmented prompt. A respawned subagent is **fresh and
   remembers nothing** — carry forward:
   - the prior attempt's blocker (the verbatim error if it helps)
   - what you changed to unblock it
   - any partial state it produced, so it continues rather than restarts
5. **Retry budget: at most 2 respawns.** Every respawn must change something material — never
   re-send an identical prompt; it will hit the same wall.
6. **Escalate** if the budget is exhausted, if the only remaining fix is to perform the delegated
   work yourself, or if the blocker is genuinely the user's decision. Stop and present the
   diagnosis + options. Do not silently take over.

## The bright line: unblock vs. do-the-work

| Allowed (orchestration) | Forbidden (delegated work) |
|---|---|
| Widen an allow-list / fix a permission | Write or edit the feature code |
| Create a missing dir / config / fixture | Write or modify the tests |
| Supply missing spec, context, or files | Run the subagent's validation "to finish it" |
| Narrow / split the task; clarify scope | Fix a bug in the delegated artifact yourself |

**Removing a blocker ≠ doing the work.** If an action would land in the right column, it belongs
to the subagent — respawn it instead.

## The temptation signal

If you catch yourself about to Edit/Write/validate the delegated artifact to "just finish it,"
that is precisely the moment to **respawn the subagent or escalate** — not to proceed. The urge to
complete it yourself is the *trigger* for this loop, not an exception to it.
