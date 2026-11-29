# instructions

Reusable AI assistant instructions for implementation, testing, independent reviews, subagent orchestration, and session context preservation. The files are Markdown prompts and agent/skill definitions, primarily written for **Claude Code**; this repository is not an application or an executable toolchain.

This README covers the committed agents, commands, and skill. Local drafts, versioned backup files, and uncommitted additions are outside its scope.

## Contents

### Agents

| File / registered name | Role | Output |
| --- | --- | --- |
| [`agents/implementation.md`](agents/implementation.md) · `implementation` | Implements scoped changes using existing patterns, incremental validation, and pragmatic KISS/DRY/SOLID/YAGNI principles. | Implementation summary with changed files, decisions, integration points, actual validation, limitations, and a testing handoff. |
| [`agents/test.md`](agents/test.md) · `test` | Creates and runs unit, integration, edge-case, and error-path tests; diagnoses failures and coverage gaps. | Test report with actual execution results, coverage when collected, failures, gaps, and commands that could not run. |
| [`agents/review.md`](agents/review.md) · `review` | Performs read-only code review for quality, security, performance, maintainability, and architectural consistency. | Severity-ranked findings with locations, impact, concrete fixes, and an Approve / Request Changes / Block recommendation. |
| [`agents/design-reviewer.md`](agents/design-reviewer.md) · `design-reviewer` | Independently critiques a design, plan, RFC, ADR, or architecture change—not line-level code. | Verdict, strengths, severity-ranked findings, open questions, and explicit assumptions. |

### Commands

| File / command | Purpose |
| --- | --- |
| [`commands/delegate.md`](commands/delegate.md) · `/delegate <agent> <task>` | Delegates work and handles blocked results without the coordinator taking over the task. |
| [`commands/design-review.md`](commands/design-review.md) · `/design-review <artifact>` | Coordinates a cold design review, persists the report, and reconciles open findings from prior reviews. |
| [`commands/session.md`](commands/session.md) · `/session <session-id> <session-title> [purpose]` | Starts a tracked session with a user-stated purpose and periodic snapshot reminders. |
| [`commands/session-snapshot.md`](commands/session-snapshot.md) · `/session-snapshot [intent]` | Appends a checkpoint to the active session and writes ready-to-use compact instructions. |
| [`commands/export-session.md`](commands/export-session.md) · `/export-session [session-id] [reason]` | Writes a standalone conversation summary and compact instructions, even without a tracked session. |

### Skill

[`skills/delegating-subagents/SKILL.md`](skills/delegating-subagents/SKILL.md) defines the orchestration behavior to apply whenever delegating work or handling blocked, failed, or partial subagent results. `/delegate` explicitly requests that workflow; the skill makes the same discipline reusable beyond that command.

## Setup and compatibility

For Claude Code, install the definitions into the corresponding directories:

| Repository source | Project-local destination | User-wide destination |
| --- | --- | --- |
| The four `agents/*.md` definitions | `.claude/agents/` | `~/.claude/agents/` |
| The five command definitions listed above | `.claude/commands/` | `~/.claude/commands/` |
| `skills/delegating-subagents/` (including `SKILL.md`) | `.claude/skills/delegating-subagents/` | `~/.claude/skills/delegating-subagents/` |

Copy only the definitions you want to use. Folder READMEs are documentation, not command definitions. Install `design-reviewer` alongside `/design-review`; `/delegate` requires its target agent to be registered. There is no installer or bundled runtime configuration.

**Adapt the definitions to your environment before use:**

- Agent frontmatter pins `claude-sonnet-5-5[1m]` for implementation, test, and code review, and `claude-opus-5-5[1m]` for design review. The design-review command requests `opus`. Check availability and replace model IDs if needed; support for fields such as `effort` and `omitClaudeMd` depends on the host/version.
- All four agents set `omitClaudeMd: true`. Pass relevant project constraints and conventions explicitly rather than assuming the agent automatically receives `CLAUDE.md` context.
- Implementation and test prompts assume a preconfigured sandbox, command allowlists, allowed package registries, and language tooling. **The prompts do not grant permissions or install tools**, and this repository does not supply `.claude/settings.json` or an LSP configuration. Configure these in the target project; non-interactive subagents cannot rely on approval dialogs.
- Implementation and test agents detect Go, Python, or JS/TS tooling, follow project-specific commands first, and prefer Makefile targets. They may add or extend Makefile targets for repeated validation; include any restrictions on build-file changes in the task scope.
- `review` and `design-reviewer` have only Read/Grep/Glob tools. They analyze artifacts; they do not edit files or execute tests. The coordinator persists design-review reports.
- Some handoff templates mention research or polish agents. Those definitions are not included here; provide the context yourself or register your own agents.

For another assistant host, use the prompt bodies as guidance and translate the frontmatter, tools, command invocation, and skill registration to that host's conventions. Claude Code slash commands such as `/status`, `/compact`, and `/effort` are host features, not implementations supplied by this repository.

## Delegated implementation, testing, and review

A typical sequence is:

```text
/delegate implementation Implement the agreed change in the specified files; validate it and report limitations.
/delegate test Add and run tests for the changed behavior using the implementation summary.
/delegate review Review the changed code using the implementation summary and test report.
```

Each task should include its scope, relevant paths, constraints, prior handoff information, and a definition of done. Provide that context explicitly to each agent; do not assume separate runs share memory.

Both `/delegate` and the `delegating-subagents` skill use this loop:

1. Spawn the requested agent with a self-contained task.
2. Classify its result as **DONE** or **BLOCKED**. Blocked commands, `COULD NOT EXECUTE`, an explicit blocked status, or incomplete work count as blocked. A completed search that finds nothing is not a blocker.
3. On BLOCKED, diagnose the cause and make orchestration-only fixes: supply context, arrange permissions, provide missing configuration, or narrow the scope.
4. Respawn the same agent role with the prior blocker, what changed, and any partial work. Fresh runs need that information explicitly.
5. Allow **at most two respawns**, each with a material change. If still blocked, or the only remaining fix is doing the delegated work yourself, stop and escalate to the user with the diagnosis and options.

The coordinator must not silently finish the agent's code, tests, or validation. Reports must distinguish what actually ran from what could not run; a completed edit is not proof of successful validation.

## Cold design reviews

```text
/design-review docs/proposed-architecture.md
```

The input can be a document path, RFC/PR link, or a description of the design or change. For a more rigorous pass, set `/effort high` beforehand; the command does not set session effort itself.

The coordinator gives `design-reviewer` a neutral, self-contained artifact with the problem, constraints, and current-system context. It must **not** pass conversation history, its own conclusions, or prior review findings. An optional report structure may organize findings, but must not steer the verdict.

The reviewer examines soundness, assumptions, failure modes, scale, data consistency, interfaces, operability, security, complexity, reversibility, rollout, and alternatives. Missing context is reported as questions and assumptions, with a provisional verdict when appropriate.

Reports are stored in the target project's `_reviewer/design/` directory:

- `<YYYY-MM-DD>-<slug>.md`: the returned review report; revisions receive a new entry rather than overwriting the prior report.
- `INDEX.md`: an index containing each review's date, subject, and verdict.

For follow-ups, the coordinator checks every prior open finding against the **current design**, marking it resolved, still-present, regressed, superseded, or indeterminate. Silence in a new cold review is not evidence that an old issue was fixed. The user receives the new findings, reconciliation, and an assessment of the design's trajectory.

## Session tracking and context preservation

### Start and checkpoint a session

Get the full session ID from `/status`, then run:

```text
/session <session-id> "Feature X" Implement the agreed Feature X scope
```

`/session` replaces title spaces with hyphens, creates `<title-with-hyphens>_<session-id>.md` in the working directory, and records the active session information in conversation memory. It suggests snapshots roughly every 3–5 prompts, at milestones and topic shifts, before compaction, and before risky operations.

During the work:

```text
/session-snapshot Validate the implementation before review
```

A snapshot requires an initialized session. It appends a numbered checkpoint containing:

- User-stated **Intent**, plus a drift note when it clearly differs from the original Purpose.
- Executive summary, decisions and rationale, and dead ends/pivots.
- Prompt history since the previous snapshot, including goals, actions, outcomes, and status.
- Files changed, open questions/blockers, and a self-contained **Resume Context**.

Sections with nothing to report are omitted. The Resume Context leads with the original purpose and current intent, then captures progress, key files, and the immediate next step. A companion `<session-file>.compact.md` is overwritten with the latest compact instructions.

Read that companion file and use its `/compact Preserve session context ...` instruction when compacting. The prompts instruct the assistant to reread the latest Resume Context after compaction; this is prompt-driven behavior, not an external persistence service. For a new conversation, explicitly point the assistant to the saved file.

### Export without initializing a session

```text
/export-session
```

Use this for an emergency pre-compact export or a standalone session document. It records an **Export Reason** and summarizes the full conversation history available to the assistant, with the same core sections as a snapshot. It is a structured summary, not a verbatim transcript or a recovery mechanism for already-lost context.

The export uses the active session ID from memory first, otherwise an optional supplied ID. With an ID, it creates:

```text
_sessions/session-export-<YYYY-MM-DD>-<HHMMSS>_<session-id>.md
_sessions/session-export-<YYYY-MM-DD>-<HHMMSS>_<session-id>.md.compact.md
_sessions/latest_<session-id>.compact.md
```

Without an ID, the export filename omits `_<session-id>` and the predictable latest file is `_sessions/latest.compact.md`. Timestamped exports retain their own companion files; the `latest` file is overwritten on each export for that session.

### User-stated intent

All three session commands accept intent inline or pause to ask for it when omitted:

| Command | Captured field | Meaning |
| --- | --- | --- |
| `/session` | Purpose | Original goal, recorded in the session header. |
| `/session-snapshot` | Intent | Current focus or reason for the checkpoint. |
| `/export-session` | Export Reason | Why the conversation is being exported now. |

When prompted, reply with `-`, `.`, `n`, `no`, or `skip` to record `(not provided)` and continue. An empty Enter is not a usable reply. Snapshot and export drift notes compare the new intent with the original Purpose when it is known. If intent was skipped, Resume Context falls back to the inferred goal rather than an empty goal statement.

### Generated files and privacy

Session notes and compact instructions are written in the target project's working directory; standalone exports go under `_sessions/`, and design reviews go under `_reviewer/design/`. These files may contain sensitive project details, conversation content, and local paths. Review them before sharing or committing, and add the relevant paths to the target project's `.gitignore` if they should remain local.

## License

[MIT](LICENSE), copyright © 2026 gilwo.
