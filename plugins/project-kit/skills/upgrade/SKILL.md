---
name: upgrade
description: Bring a project set up with project-kit up to date with the installed version of the kit, in one go - apply the migration notes since the version it was set up with (such as turning domain agents into path-scoped rules), update scripts/check_docs.py and the catalog agents, and fix drift between CLAUDE.md, knowledge, rules, agents and skills. Use after updating the plugin, when asked to upgrade, audit or sync a project with the kit, or to see or add the kit's ready-made agents.
---

# upgrade

Brings the project's **copies** of the kit up to date. Read-only until the owner agrees.

What belongs to whom:
- **Kit:** `scripts/check_docs.py` except its settings block, and catalog agents above
  `## Project notes`. Replaced by the new version.
- **Project:** everything else (`CLAUDE.md`, knowledge, rules, skills, its own agents, "Project
  notes"). Changed only as a migration describes, piece by piece, never replaced by a template.

Paths below are relative to this plugin's `skills/` folder, the parent of this skill's base
directory (printed when the skill loads).

## 1. Versions

- **Kit version:** `version` in `../.claude-plugin/plugin.json`. Say it to the owner: if they
  expected a newer one, the plugin has to be updated first: `/plugin update project-kit`, then
  `/reload-plugins` or a new session. In a cloud session, run
  `claude plugin marketplace update af-ai` and
  `claude plugin update project-kit@af-ai --scope user` instead, then the same.
- **Project version:** `version` in the project's `.claude/project-kit.json`. No file means 0.2.0
  or earlier. If the project has no kit setup at all, stop and propose `init-project`.
- If the project's version is newer than the kit's, stop: the installed plugin is out of date.

Start from a clean working tree on a branch; if there are uncommitted changes, ask first.

## 2. Compare

1. **Migrations.** Every `upgrade/migrations/<version>.md` newer than the project's version, up to
   the kit's, oldest first. Each has sections with an id; leave out ids listed under `declined` in
   `.claude/project-kit.json`.
2. **Docs checker.** Diff `scripts/check_docs.py` with `init-project/templates/check_docs.py`.
3. **Catalog agents.** Compare `init-project/catalog/*.md` with `.claude/agents/*.md`. A catalog
   agent has the line `<!-- project-kit catalog: <name> v<N>. ... -->` after its frontmatter:

   | State | Proposal |
   |---|---|
   | not in the project | offer it, saying what it does |
   | lower version | update, showing the diff of the kit's part |
   | same version, kit's part differs | edited locally: move the change to "Project notes", or keep it |
   | same name, no marker | the project's own: don't touch it, mention the clash |

4. **Drift.** Even when the versions match:
   - what `scripts/check_docs.py` reports;
   - facts without a source, contradictions between knowledge files;
   - `CLAUDE.md` over 200 lines, or describing what the code already shows;
   - rules without `paths` that only matter for some files, or two rules that contradict;
   - agents that exist only because an area of the code does (`new-domain`, step 4);
   - `scripts/check_all.sh` missing a CI step, or CI not running `check_docs.py`;
   - `.claude/settings.json` without `project-kit@af-ai` in `enabledPlugins`.

## 3. Propose

Give the owner, in their language: the version jump, and a numbered list of changes with one line
on what each means for them and your recommendation. Say what stays as it is. If there is nothing
to do, say so and finish.

**⛔ Wait for the owner's OK.** They may accept some changes and decline others.

## 4. Apply

One commit per change if the project's rules allow commits, so that each can be reviewed and
reverted alone.
- Checker: replace the file and restore the project's settings block.
- Catalog agent, update: replace everything above `## Project notes`, marker included; keep that
  section and what follows exactly as it was. New: copy it and add its row to "Who to ask".
- Migrations: follow each accepted section.

Then record the result in `.claude/project-kit.json`, with the ids of declined migration sections
so that they are not proposed again:

```json
{
  "version": "<kit version>",
  "declined": ["<section id>"]
}
```

Write it only after everything accepted is applied: a half-done upgrade keeps the old version, and
running this skill again resumes it.

## 5. Check

```bash
scripts/check_all.sh
```

It must pass, `check_docs.py` included. Tell the owner what changed, what was declined, and that a
new session is needed to load changed agents and rules. Open a PR only if the project's rules say
so.
