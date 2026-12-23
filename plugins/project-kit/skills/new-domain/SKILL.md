---
name: new-domain
description: Add a new area to a project set up with the kit - its knowledge file, a path-scoped rule in .claude/rules when its files have constraints, and its row in CLAUDE.md - without overlapping existing ones. Also decides whether a custom subagent is justified. Use when work starts on something no knowledge file covers. Not for a single fact (add-knowledge) or a sub-feature of an existing area.
---

# new-domain

## 1. Check that it really is new

Read the "Where knowledge lives" table in `CLAUDE.md` and the `paths` of every rule in
`.claude/rules/`. If an existing area already covers most of the files and questions, extend its
knowledge file and rule instead. Otherwise write down the boundary: which files and facts move to
the new area and what stays with the neighbours.

**Present the proposal to the owner before creating anything.**

## 2. Create the knowledge file

`docs/knowledge/<domain>.md`, from the `knowledge.md` template of the `init-project` skill (in
this plugin, `skills/init-project/templates/`). Seed it with what is already known, with sources,
and the reasons behind any decision taken.

## 3. Create the rule, if its files have constraints

`.claude/rules/<domain>.md`, from the `rule.md` template. It loads by itself when a session opens
a file matching its `paths`, so it costs nothing the rest of the time.
- Keep it under about 20 lines: constraints the code doesn't show, each with its reason, and a
  pointer to the knowledge file. Facts go in the knowledge file, procedures in a skill.
- Always give it `paths`; without them it loads in every session. Mark a pattern whose files don't
  exist yet with a trailing `# (planned)`.
- Skip the rule when the area has no files (a market, a regulation) or nothing to warn about: the
  knowledge file is enough.

## 4. Only if it is justified, an agent

An area of the code is not a reason for a subagent. It starts without the conversation, has to
gather the context again, and hands back only a summary. Propose one to the owner only when the
work needs at least one of these:
- running in parallel with other independent work;
- keeping a lot of output nobody needs again out of the main conversation;
- a reviewer who has not seen how the change was made;
- fewer tools than the main session, as a safety limit.

Then write `.claude/agents/<name>.md` from `agent.md`: `name` equals the file name, the minimum
tools, and `model: haiku` if the job is simple. Add its row to "Who to ask" in `CLAUDE.md`.

## 5. Register and check

Add the knowledge file's row to "Where knowledge lives" in `CLAUDE.md`. Then:

```bash
python3 scripts/check_docs.py
```

Tell the owner, in their language, what was added.
