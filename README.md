# af-ai

Claude Code plugins for working on long projects with Claude.

## project-kit

Sets up and maintains the structure that keeps long Claude Code projects coherent across
sessions. One main session does the work and loads what it needs when it needs it; subagents are
for parallel searches and independent review, following
[Anthropic's guidance](https://claude.com/resources/articles/building-agents-when-to-fold-subagents-into-your-main-agent-loop).
A project gets:

- **`CLAUDE.md`** holds the working agreement (research → spec → plan → implement → verify, with
  the owner's OK on the spec and on the plan), the non-negotiable rules, where each kind of
  knowledge lives, when to use a subagent, and which skill to use for repeated procedures.
- **`docs/knowledge/<domain>.md`**: facts that are not obvious from the code (measurements, API
  quirks, CI failure causes, owner decisions), one fact per bullet, each with its source.
- **`.claude/rules/<domain>.md`**: the constraints of an area of the code. Each has `paths`, so it
  loads by itself when a session opens those files and costs nothing otherwise.
- **`.claude/agents/`**: `verifier` and `researcher` (see the catalog below), and only those others
  that a subagent's cost is worth.
- **`.claude/skills/<name>/`**: project checklists for repeated procedures (version bump,
  migrations, release dry runs…).
- **`scripts/check_docs.py`**: fails CI when knowledge files, agents or skills are not linked from
  `CLAUDE.md`, a table names something missing, a cited path does not exist, or a rule's `paths`
  match nothing.
- **`scripts/check_all.sh`**: every CI check locally, with one summary.
- **`docs/specs/NNN-<slug>.md`**: one spec per change (problem, value, research, decisions,
  acceptance criteria, plan, verification), written by the `feature` skill.

### The flow

```
request ─► product check: worth it? exists? reuse? quick win?
              │
              ├─ trivial ──────────────► short plan ─► OK ─► implement
              ├─ fits one spec ─► research ─► key questions ─► SPEC ─► OK ─► PLAN ─► OK ─► implement ─► verify
              └─ too big / foggy ─► wayfinder map on GitHub issues ─► one decision per session ─► spec(s) ─┘
```

`feature` runs it, asking only what would change the result and listing the rest in the spec as
assumptions; `grilling` is the full interview, on request, in rounds with recommended answers;
`wayfinder` charts big efforts as a map issue with decision tickets as sub-issues (shown on a
GitHub Project board through its auto-add workflow).

### Install

In Claude Code 2.1.275 or later:

```
/plugin install project-kit --marketplace AlvaroFalcon/af-ai
```

Older versions:

```
/plugin marketplace add AlvaroFalcon/af-ai
```

```
/plugin install project-kit@af-ai
```

Restart the session so the skills load.

**Cloud sessions** don't see plugins installed on your machine, nor marketplaces declared in a
repository's `.claude/settings.json`. Add the kit to the environment's setup script:

```bash
claude plugin marketplace add AlvaroFalcon/af-ai || true
claude plugin install project-kit@af-ai || true
```

### Skills

| Skill | Use it to |
|---|---|
| `project-kit:init-project` | Set up a repo: research it, ask the owner's rules, propose the areas, then write `CLAUDE.md`, knowledge files, rules, `check-all`, the docs checker and the CI step. |
| `project-kit:add-knowledge` | Record a non-obvious fact in the right knowledge file, with its source, and propagate it. |
| `project-kit:new-domain` | Add a new area: knowledge file, path-scoped rule and its row in `CLAUDE.md`; an agent only when justified. |
| `project-kit:new-skill` | Turn a procedure done twice into a project skill. |
| `project-kit:feature` | Take a request through research → spec → plan → implement → verify, in the main session, with an independent verification at the end. |
| `project-kit:grilling` | On request: a full interview that settles every open decision, in rounds of numbered questions with recommended answers. |
| `project-kit:wayfinder` | Chart work too big for one spec as a map of decision tickets on GitHub issues, then resolve one per session. Invoked by the owner only. |
| `project-kit:create-pr` | Open or update the branch's PR with a fixed description (new, changed, to test, acceptance criteria, notes), after merging the base in and running the checks; links the spec. |
| `project-kit:upgrade` | Bring a project up to date with the installed kit: migrations, `scripts/check_docs.py`, catalog agents and drift, in one go. |

### Agent catalog

Finished agents, the same in every project. `init-project` copies them into `.claude/agents/` and
`upgrade` updates them; each one keeps a `## Project notes` section that belongs to the project.

| Agent | What it does |
|---|---|
| `researcher` | Read-only, for wide or parallel searches: the facts a decision waits on, from the code, the docs and the web, with sources. |
| `verifier` | Runs the checks and verifies each acceptance criterion with evidence; never edits. |

`grilling` and `wayfinder` are adapted from [mattpocock/skills](https://github.com/mattpocock/skills)
(MIT); see [THIRD_PARTY.md](plugins/project-kit/THIRD_PARTY.md).

Start a new project with: *"set up this repo with project-kit"* (the `init-project` skill).

The project gets **copies** of the templates, so it keeps working without the plugin, and the kit
never overwrites a project's own rules, knowledge or agents.

### Update a project to the latest kit

```
/plugin update project-kit
```

Then, in a new session in each project:

```
/project-kit:upgrade
```

In cloud sessions the plugin updates itself: the setup script's result is cached for about two days
and then the script runs again. To get a new version sooner, change anything in the script (a
comment is enough) and start a new session. Each project still needs
`/project-kit:upgrade` once per version; commit its changes and every other session gets them.

`upgrade` shows what would change and waits for your OK. The project's kit version is kept in
`.claude/project-kit.json`; a project without that file is treated as 0.2.0 or earlier. Coming
from 0.2.0, `upgrade` replaces `kit-audit` and `sync-agents`, and domain agents become rules
([migration notes](plugins/project-kit/skills/upgrade/migrations/0.3.0.md)).

## Developing this repo

```bash
uv run --with pytest python -m pytest -q tests
```

```bash
claude plugin validate .
```

See [CLAUDE.md](CLAUDE.md) for the rules.

## License

[GPL-3.0-or-later](LICENSE). Copyright (C) 2026 AlvaroFalcon. Projects set up with the kit keep
their own license for their own content.
