# AI assistant instructions

This repository contains Markdown instructions, not an application. Use them to set project rules, delegate engineering work, review designs, and preserve session context. The agent definitions, slash commands, and skill use Claude Code conventions.

## Install in a target project

Copy only the definitions you intend to use. The links below identify the installable files; folder guides and versioned backups are not definitions.

| Component | Project-local destination | User-wide destination |
| --- | --- | --- |
| Agent definition files | `.claude/agents/` | `~/.claude/agents/` |
| Slash command files | `.claude/commands/` | `~/.claude/commands/` |
| The entire `skills/delegating-subagents/` directory | `.claude/skills/delegating-subagents/` | `~/.claude/skills/delegating-subagents/` |

[`AGENTS.md`](AGENTS.md) is separate from those definitions. It sets project rules for communication, clarification, implementation, validation, documentation, and review. Place it where your host loads project instructions. If your host reads `CLAUDE.md` instead, reference or copy the rules there.

Before running an agent, check that the target host supports its model, tools, and frontmatter. Configure permissions, network access, language tools, and validation commands in the target project. The prompts do not install tools or grant access. For other hosts, adapt the definitions and invocation syntax rather than copying the Claude Code setup unchanged.

## Agents

| Agent | What it returns |
| --- | --- |
| [`engineering-research`](agents/engineering-research.md) | A sourced answer to an open engineering question, with confidence and limits. |
| [`engineering-compare`](agents/engineering-compare.md) | A decision memo comparing options under your constraints, including when the recommendation would change. |
| [`engineering-verify-claim`](agents/engineering-verify-claim.md) | A verdict on each assertion: confirmed, refuted, conditional, or unresolved. |
| [`engineering-diagnose-issue`](agents/engineering-diagnose-issue.md) | An explanation of observed behavior, the evidence for it, and possible mitigations. |
| [`implementation`](agents/implementation.md) | Scoped code changes, validation results, and a handoff for testing. |
| [`test`](agents/test.md) | Tests for the changed behavior, execution results or blockers, and coverage gaps. |
| [`review`](agents/review.md) | A read-only code review with prioritized findings and an approve, request-changes, or block recommendation. |
| [`design-reviewer`](agents/design-reviewer.md) | An independent critique of a design or plan, with a verdict, risks, and open questions. |

See the [agent selection and handoff guide](agents/_README.md) for inputs, examples, and tool limits.

## Delegation and design review

- [`/delegate <agent> <task>`](commands/delegate.md) sends a scoped task to a registered agent. The [delegation skill](skills/delegating-subagents/SKILL.md) supplies the same guidance when delegation starts without the command. If a run is blocked, the coordinator diagnoses the cause and retries the same role with the blocker, changed context, and partial results. Allow at most two respawns, each with a material change. Escalate sooner if the user must decide or the only alternative is to take over the work. A completed search with no findings is not a blocker.
- [`/design-review <artifact>`](commands/design-review.md) takes a design document path, RFC/PR link, or description. Install `design-reviewer` with the command. The coordinator gives the reviewer the design and constraints, **not** earlier findings. It saves the report in `_reviewer/design/<YYYY-MM-DD>-<slug>.md` and updates `_reviewer/design/INDEX.md`. On follow-up, it checks each prior finding against the current design. Silence in the new report does not mean the issue was fixed.

## Session tracking

| Command | When to use it | What it writes |
| --- | --- | --- |
| [`/session <session-id> <session-title> [purpose]`](commands/session.md) | Start tracking. Get the full ID from `/status`; quote a title that contains spaces. | `<title-with-hyphens>_<session-id>.md` in the working directory, with the original purpose. |
| [`/session-snapshot [intent]`](commands/session-snapshot.md) | Record a checkpoint in an active session. | A numbered entry in the session file and a replacement `<session-file>.compact.md` with the latest resume instructions. |
| [`/export-session [session-id] [reason]`](commands/export-session.md) | Save a standalone summary, even if you never ran `/session`. | A timestamped export and companion `.compact.md` under `_sessions/`. It also updates `latest_<session-id>.compact.md` there, or `latest.compact.md` if no ID is available. |

For example, start with `/session <session-id> "Queue migration" Preserve delivery order`. At a milestone, run `/session-snapshot Validate ordering after restart`. The checkpoint records decisions, dead ends, changes, blockers, and what to do next. Use the companion file's `/compact` instruction before compaction. In a new conversation, point the assistant to the saved file.

Each command asks for its purpose, intent, or reason if omitted. Reply `skip` to leave that field blank in substance (the file records `(not provided)`). Snapshots and exports note a shift in focus when the original purpose is known. An export uses the active session ID first, then a supplied ID. It summarizes the available conversation; it cannot recover context that is already gone.

**Privacy:** Session files, compact instructions, and design reviews may contain conversation details and local paths. Check them before sharing or committing. Use the target project's `.gitignore` for files that should remain local.

## License

[MIT](LICENSE), copyright © 2026 gilwo.
