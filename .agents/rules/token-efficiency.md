# Token Efficiency Standards

Every agent turn re-reads the whole conversation, so cost grows faster than the number of turns: a 60-turn agent that starts with 50 K tokens of context and reads three 20 K-token documents pays for those documents on every later turn. This rule is the single home for how to keep context small. Measured on a real project: most of the spend came from large files read whole by every agent, long agent runs, and long final reports.

---

## 1. Always-loaded context

- The project `CLAUDE.md` / `AGENTS.md` is loaded into **every** agent context. Keep it to rules, commands and an index (target ≤ ~5 K tokens, ~20 KB).
- Per-component detail (architecture, versions, env vars, verification status) goes to `docs/claude-reference/<component>.md`, linked from a table in `CLAUDE.md` ("open the file for the component you touch"). No changelogs or per-version history in `CLAUDE.md`.
- Do not tell agents to "read CLAUDE.md first": it is already in context.

## 2. Backlog and plan layout

- **Small backlog** (≤ ~12 stories and ≤ ~40 KB): a single `docs/tickets.md`, as in [tickets.template.md](../../templates/tickets.template.md).
- **Large backlog**: split layout, decided by the Ticket Planner while writing it (and applied when an existing file passes the thresholds):
  - `docs/tickets.md` = **index only**: metrics, critical path, Epics catalog and a story table (id, title, role, SP, status, link).
  - `docs/tickets/STORY-XX.YY.md` = one file per story, starting with the **Agent brief** block of the template.
  - `docs/tickets/_background.md` = dependency diagram, registered ambiguities/open points, re-sync log.
  - `docs/tickets/archive/` = finished stories. When a story is done: move its file there and update the index row.
  - For a named backlog `docs/tickets-<name>.md`, use `docs/tickets-<name>/`.
- The **Agent brief** gives the plan line ranges the story needs (its TASK and the sections it cites), so developers never read the whole plan. Line ranges go stale: every plan revision and every re-sync recalculates them, and an agent that finds a range off greps the heading instead.
- Large plans stay one file; split them only if the briefs cannot isolate what a story needs.

## 3. Reading discipline (all agents)

- Read **only** your task source: the story file, or the plan/ticket slice you were given. Never read a whole backlog or a whole plan > ~20 KB.
- `Grep` first, then `Read` with `offset`/`limit`. Do not re-read a file already in context; do not `cat` whole files through Bash.
- Open `docs/claude-reference/<component>.md` only for the component you modify.
- Third-party skill folders (for example the transitions recipes): read the index and only the recipes the task needs.
- Rules in `.agents/rules/` are read only when the task touches their area (UI rules for UI work, OWASP for auth/input/data).

## 4. Dispatch discipline (orchestrator)

- Prompt = the story file path plus the constraints that are not in it. Never paste plan or ticket text into the prompt, and never ask the agent to "read X first" for something already in context.
- One story per agent. When it ends, the next story is a new agent, not a continuation: a finished agent carries its whole context.
- Set the `model` per dispatch when the task differs from the default of [section 6](#6-models).
- Between stories, `/compact` or start a new session; the main conversation also grows per turn.
- Re-sync and plan-change work edits only the affected story files and the index, never regenerates the backlog.

## 5. Reports and output

- Final report ≤ ~40 lines: what changed (files), commands run and outcome, open points. No code listings, no restating the story.
- Edit in place instead of rewriting files; write long documents once, not iteratively.
- WebDesigner: deliver tokens and at most 1-2 screens per dispatch. Edit mockups by block; never re-read a file > ~20 KB to make a small change.

## 6. Models

Subagent wrappers in `.claude/agents/` set `model:`; override it per dispatch only with a reason.

| Agent | Default | Why |
|---|---|---|
| `architect`, `security-specialist` | `opus` | Judgment-heavy, few turns |
| `dev-senior`, `dev-junior`, `ticket-planner`, `web-designer` | `sonnet` | Many turns of well-specified work |

Dispatch `dev-senior` with `model: opus` for concurrency, authentication/token handling or other critical-risk stories.
