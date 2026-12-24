---
name: init-project
description: Set up a repository for long-running Claude Code work - CLAUDE.md with working rules, docs/knowledge files per area, path-scoped rules in .claude/rules, a reviewer and a researcher subagent, project skills for repetitive work, scripts/check_docs.py and scripts/check_all.sh wired into CI. Use when the user asks to initialise, bootstrap or "set up the kit / knowledge" in a project. Not for adding one area to a project already set up (use new-domain) or updating one (use upgrade).
---

# init-project

Sets up the structure that makes long Claude Code projects work: rules every session reads,
knowledge that survives sessions, constraints that load when their files are opened, skills for
repeated procedures, and a check that keeps them all linked.

The templates are in the `templates/` folder next to this file (the skill's base directory is
printed when the skill loads). Copy them; never link to the plugin from the project, because the
project must work without the plugin installed.

**Never overwrite** an existing `CLAUDE.md`, `.claude/rules/*`, `.claude/agents/*`,
`.claude/skills/*` or `docs/knowledge/*`. If the project already uses the kit
(`.claude/project-kit.json` or `scripts/check_docs.py` exists), switch to `upgrade`. Otherwise
merge into what exists and show the owner each change.

## 1. Research the repo (read-only)

- Languages, frameworks, top-level folders, entry points.
- How it is tested and linted locally, and what CI runs (`.github/workflows/`, other CI files).
- How it is built, versioned and released (version files, CHANGELOG, tags, packaging).
- Existing docs: README, design notes, ADRs, comments that record decisions.
- External services and their constraints (APIs, databases, rate limits, secrets handling).

## 2. Ask the owner what only they know

Ask briefly, in one message, in the language they write in:
- Which language they want explanations in, and the language of user-facing text.
- Who uses the project and what matters most to them.
- Branch and PR rules (e.g. "develop on a branch, PR to main, never push to main").
- How they test changes (manually, staging, a device) and what they can send back.
- Rules that must never be broken (data that must not be lost, actions never to automate,
  secrets, production systems).

## 3. Propose the areas and wait for OK

An area has its own files, constraints and knowledge. Propose a table:

| Area | Paths | What a session must know there |
|---|---|---|

Guidelines:
- 3–6 areas, split by what changes together, not by folder alone. A release/CI/packaging area is
  almost always one. Expertise that is not code (a market, a regulation, a game's mechanics) is an
  area with a knowledge file and no paths.
- **Don't create an agent per area.** The main session does the work and loads each area's rule
  and knowledge when it touches it; specialists would rebuild that context on every call and
  return only a summary.
- Recommend the two ready-made agents in `catalog/`, next to this file: `verifier` (a review by
  someone who did not write the change) and `researcher` (wide or parallel searches). Any other
  needs a reason from step 4 of `new-domain`.
- Propose the first project skills: always `check-all`; others only for procedures that already
  exist and are error-prone (version bump, migration, release dry run, screenshots).

**Present this to the owner and wait for their OK.** Adjust and present again if they change it.

## 4. Write the files

1. `CLAUDE.md` from `templates/CLAUDE.md`: fill every `{{…}}`; number the rules; one row per
   knowledge file, agent and project skill. Leave out what a session can see in the code (stack,
   folder tour) and keep it well under 200 lines. Keep the section headings exactly as in the
   template: the docs checker reads "Where knowledge lives", "Who to ask" and "Skills for repetitive work".
2. `docs/knowledge/<domain>.md` per domain from `templates/knowledge.md`, seeded with real facts
   found in step 1 (with their sources) and the owner's answers as decisions with today's date.
   No invented facts; an almost empty file is fine.
3. `.claude/rules/<domain>.md` from `templates/rule.md`, for each area whose files have
   constraints the code doesn't show. Short, always with `paths`; facts stay in the knowledge
   file. `docs/knowledge/product.md` from `templates/knowledge-product.md` with what the owner
   said about users and goals; `feature` reads it.
4. `.claude/skills/check-all/SKILL.md` from `templates/check-all-skill.md`, plus any agreed
   project skill (use `new-skill` for each).
5. `scripts/check_docs.py` from `templates/check_docs.py` (adjust the settings block only, e.g.
   `README_LISTS_SKILLS = False` if the README should not list skills) and `scripts/check_all.sh`
   from `templates/check_all.sh`, with one `check` line per CI step. `chmod +x` it.
6. CI: add `python3 scripts/check_docs.py` to the existing workflow (or a minimal one if there is
   none). Don't restructure the owner's CI.
7. README: a short "Working with Claude Code" section listing the project skills
   (the checker expects each project skill name in backticks there).
8. Catalog agents chosen in step 3: copy `catalog/<name>.md` to `.claude/agents/<name>.md`
   unchanged, with a row in "Who to ask".
9. `.claude/settings.json`: declare the kit for everyone who works in the repo on their own machine
   (merge into the file if it exists; never drop existing keys):

   ```json
   {
     "extraKnownMarketplaces": {
       "af-ai": { "source": { "source": "github", "repo": "AlvaroFalcon/af-ai" } }
     },
     "enabledPlugins": { "project-kit@af-ai": true }
   }
   ```

   The project still passes its CI without the plugin; this only makes the kit skills available.
   Cloud sessions don't add marketplaces declared in a repository, so this is not enough there: if
   the owner uses them, the kit goes in their cloud environment's setup script. Give them these
   lines, or propose the change if the session has a tool to edit the environment:

   ```bash
   claude plugin marketplace add AlvaroFalcon/af-ai || true
   claude plugin install project-kit@af-ai || true
   ```
10. `.claude/project-kit.json`: `{ "version": "<version>" }`, with the version in the plugin's
    `.claude-plugin/plugin.json`. `upgrade` reads it to know which migrations are pending.

## 5. Verify

```bash
python3 scripts/check_docs.py
```

```bash
scripts/check_all.sh
```

Both must pass. Then tell the owner, in their language:
- which areas have a rule and a knowledge file, and what each agent is for;
- the rule "something learned that is not obvious from the code goes into knowledge, with its
  source, in the same PR";
- that they should restart the session (or start a new one) so the agents and rules load;
- that after updating the plugin, `/project-kit:upgrade` brings the project up to date.

Commit on a branch and open a PR only if the owner's rules say so.
