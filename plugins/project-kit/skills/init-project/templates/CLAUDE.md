# CLAUDE.md: {{PROJECT_NAME}}

Working rules for every Claude session in this repo, and where its knowledge lives. The
[README](README.md) describes the project.

## Working agreement with the owner

- Flow: **research → spec → plan → implement → verify**, in small increments, with the skill
  `project-kit:feature`. **Wait for the owner's OK on the spec (`docs/specs/NNN-<slug>.md`) and
  again on the plan before implementing.** Trivial changes (nothing to decide) skip the spec: a
  short plan, OK, implement. Work too big for one spec is charted first with
  `project-kit:wayfinder`.
- Ask the owner only what would lead to materially different work or is hard to undo, with a
  recommended answer. Decide the rest and say what you assumed. Facts are looked up, never asked.
  A full interview (`project-kit:grilling`) is for when the owner asks for one. Explain in {{OWNER_LANGUAGE}}; say what
  something means, not just its name.
- {{BRANCH_AND_PR_RULES}}
- {{HOW_THE_OWNER_TESTS}}

## Non-negotiable rules

{{NON_NEGOTIABLE_RULES}}
N. **All checks green before pushing:** `scripts/check_all.sh` (skill `check-all`).
N. **Language:** code, comments, README, CLAUDE.md, rules, skills and knowledge files are in
   English. {{USER_FACING_LANGUAGE_RULE}}

## Where knowledge lives

| Topic | File |
|---|---|
| Architecture, install, contributing | `README.md` |
{{KNOWLEDGE_ROWS}}

Read the matching file before answering or designing in its area. Each area with its own
constraints also has a rule, `.claude/rules/<area>.md`, which loads by itself when you open its files.

**Keep knowledge current.** When you learn something not obvious from the code, such as a
measurement, an API quirk, a CI failure cause or an owner decision, add it to the matching file
in the same PR with `project-kit:add-knowledge`.

## Who to ask

The main session does the work itself, so that whoever plans a change also carries it out.
Delegate to a subagent when it pays for the context it has to rebuild: independent work in
parallel, a search or a log whose output you won't need again, or a review by someone who did not
write the change.

| Agent | Use it for |
|---|---|
{{AGENT_ROWS}}

## Skills for repetitive work

| Skill | Use it to |
|---|---|
| `check-all` | Run every CI check locally with one summary. |
{{SKILL_ROWS}}

## Commands

```bash
scripts/check_all.sh
```

```bash
python scripts/check_docs.py
```
{{EXTRA_COMMANDS}}
