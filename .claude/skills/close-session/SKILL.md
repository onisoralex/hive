---
name: close-session
description: Perform an end-of-session handoff for the Hive — update state, record decisions, close the log, flag archives, update app AI context, spawn a developer for code comments, and spawn QA for a data-integrity audit of touched write paths.
---

Perform an end-of-session handoff for the Hive. Work through these steps in order. Do not skip steps, even if a project had little activity.

## Step 1 — Scope the session

- List the `projects/` directory to identify all projects.
- For each project, read `mind/state.md` and the last 20 lines of `mind/log.jsonl` to determine which projects were active this session.
- Run `git log --oneline -10` and `git diff --stat HEAD~5..HEAD` to see what files actually changed.
- Work only on projects that had activity. List them before proceeding.

## Step 2 — Update state

For each active project, update `projects/<name>/mind/state.md`:
- Move tasks that completed this session from Active to Done.
- Update any tasks that are partially done with a one-line status note.
- Add anything newly blocked to Blocked with a reason.
- If Active is now empty, say so explicitly — don't leave stale tasks there.

## Step 3 — Record decisions

For each active project, open `projects/<name>/mind/decisions.md`. For every significant decision made this session that is not already recorded, append an entry:

```
## <topic> — <date>
**Decision:** <what was decided>
**Rejected:** <what was considered and not chosen, or "nothing significant">
**Why:** <rationale>
```

Skip decisions that are already captured or that are obvious from the code.

## Step 4 — Close the log

For each active project, append a session-close entry to `projects/<name>/mind/log.jsonl`:

```json
{"ts":"<ISO 8601>","type":"note","msg":"Session closed. <one sentence on what was accomplished and what is next.>","project":"<name>"}
```

## Step 5 — Flag archive candidates

For each active project, check whether `projects/<name>/workspace/<worker>/` contains any task folders (not just `.gitkeep`). If so, list them and note they are candidates for archiving via `tools/archive-workspace.sh <project>`. Do not run the script.

## Step 6 — Update app AI context

For each active project that has an `app/AGENTS.md` (or `app/CLAUDE.md`):
- If a genuinely non-obvious architectural fact emerged this session that isn't already captured there, add it to the relevant section.
- If the user expressed a new preference, corrected a convention, or gave feedback on your approach — update the relevant section in place.
- Do not duplicate content that's already there. Do not copy current-state information — that belongs in `mind/state.md`.
- Skip this step if nothing new emerged that the file doesn't already cover.

## Step 7 — Spawn developer for code comments

Read `workers/developer/CLAUDE.md`. Then, from the git diff in Step 1, collect all source code files that were added or modified this session (exclude markdown, JSON config, `.env`, `.gitignore`, and lockfiles).

If there are any such files, generate a task slug `code-comments-<YYYYMMDD-HHMMSS>` and spawn a Developer agent with this prompt structure:

```
[full workers/developer/CLAUDE.md contents]

---TASK---
slug: code-comments-<slug>
output: projects/<project>/workspace/developer/code-comments-<slug>/
context: none

Review the following files that were modified or created this session. For each file, add comments only where the WHY behind a decision is non-obvious — a hidden constraint, a subtle invariant, a workaround, behavior that would surprise a reader. Do not comment what the code does. Do not add docstrings or block comments. One short inline comment per non-obvious point, maximum.

Files to review:
<list of files with absolute paths>
```

Spawn with `run_in_background: true`. Log the spawn in `mind/log.jsonl`. You do not need to wait for the result before proceeding to Step 8.

## Step 8 — Spawn QA for data-integrity audit

Skip this step if no file changed this session touches a write path (API route handlers, DB queries or schema, migrations, client code that saves/deletes/syncs data, caches feeding saves). Pure styling, docs and read-only changes do not need it; say "skipped: no write paths touched".

Otherwise, for each active project with such changes:
- Read `workers/qa/CLAUDE.md` and `C:\Users\aonisor\.claude\skills\data-integrity-audit\SKILL.md` and `CHECKLIST.md` (same folder).
- Generate a task slug `data-integrity-audit-<YYYYMMDD-HHMMSS>` and spawn a QA agent with `run_in_background: true`, using this prompt structure:

```
[full workers/qa/CLAUDE.md contents]

[full data-integrity-audit SKILL.md and CHECKLIST.md contents]

---TASK---
slug: data-integrity-audit-<slug>
output: projects/<project>/workspace/qa/data-integrity-audit-<slug>/
context: none
repo: <repo path from project.md>

Run the data-integrity audit on the write paths touched by these files this session, plus every endpoint and client handler they connect to: <list of files with absolute paths>. Read-only: do not modify application code and do not commit. Reproduce only against disposable test data and clean it up. Write findings to summary.md in the output path using the skill's report format.
```

- Log the `spawn` in `mind/log.jsonl`. Do not wait for the result before Step 9; when it returns, surface any `data-loss` or `corruption` finding to the user in the report and add each one to `mind/state.md` under Blocked (or as a new Active task if the user wants it fixed now). Never state an `[inferred]` finding as fact — attribute it to the worker.

## Step 9 — Report

Output a structured summary:

**Projects touched:** list  
**Completed this session:** bullet list  
**Still active / in progress:** bullet list  
**Blocked:** bullet list or "none"  
**Archive candidates:** list or "none"  
**Developer spawned for:** list of files sent for comment review, or "none"  
**Data-integrity audit:** projects audited and any findings so far, or "skipped: no write paths touched"  
**Next session should start with:** 2–3 bullets on where to pick up
