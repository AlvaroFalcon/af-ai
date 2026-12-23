---
name: feature
description: Take a request from idea to verified change with the Research → Spec → Plan → Implement → Verify flow - product check, research, a short round of the questions that matter, a spec in docs/specs with acceptance criteria, a plan in small steps, implementation in the main session and one independent verification against the spec, with the owner's OK after the spec and after the plan. Use for any new feature or non-trivial change; it routes work too big for one spec to wayfinder.
---

# feature

The main session runs this flow and does the work: what it learns while researching is what makes
its plan good, and whoever writes the plan carries it out. Subagents come in at two points only,
`researcher` for big or parallel searches and `verifier` at the end. If the project lacks one, use
a general-purpose subagent with the same brief.

## 0. Triage

- **Trivial** (a typo, a one-line fix, a rename, a config value; nothing to decide): skip the
  spec. Give a two-line plan, wait for OK, implement, run the checks. Done.
- **Too big or too foggy for one spec** (several sessions, many open decisions, unclear
  destination): propose `project-kit:wayfinder` to the owner and stop here. The map's
  destination is the spec(s) that come back to step 3.
- Otherwise continue.

## 1. Is it worth it?

Do the product check in `product-check.md`, next to this file (the skill's base directory is
printed when it loads), and bring the verdict to the owner in a few lines. The owner decides
whether to accept it. A dropped request ends here; record the reason with
`project-kit:add-knowledge` if it is a product decision worth keeping. Open questions go to step 3.

## 2. Research

Find the facts the decisions wait on: what exists in the code, what the knowledge files say, how
third parties behave. Do it yourself, so the context is there when you plan. Send `researcher`
only when the search is wide enough to flood the conversation, or when independent questions can
run in parallel. Keep the findings with their sources and paths.

## 3. Spec (`docs/specs/`)

1. Sort the open questions from steps 1 and 2:
   - **Ask** only when different answers would lead to materially different work, or the choice is
     hard to undo, or it touches a non-negotiable rule. One short round, numbered, each with a
     recommended answer and worded so that "yes" accepts it. If nothing qualifies, don't ask.
   - **Decide the rest yourself** and write each one under Assumptions, with its reason.
   - If the idea is still too vague to write acceptance criteria, offer the owner a full interview
     with `project-kit:grilling`; start it only if they say yes.
2. Write `docs/specs/NNN-<slug>.md` from the `spec.md` next to this file. `NNN` is the next free
   number; create `docs/specs/` if needed. Write it in the repository's language (the one
   `CLAUDE.md` sets, otherwise the one its docs use), not the one of the chat. Fill Problem, Value,
   Research, Decisions, Assumptions, Acceptance criteria and Out of scope; leave Plan and
   Verification for later. Acceptance criteria are observable and checkable: what a user or a test
   can see, not how it is built.
3. Status `draft`. Show the owner the spec (or its link) with a three-line summary and **the list of
   assumptions**, so that they can correct any of them before the OK.

**⛔ Wait for the owner's OK on the spec.** Change it and ask again if they change anything; an
assumption they correct becomes a decision. Then set Status `agreed` and write the date.

## 4. Plan

Write the spec's Plan table yourself:
- small steps, each leaving the project working and reviewable on its own;
- ordered by dependency, then by what lets the owner see or test something soonest;
- every acceptance criterion covered by a step, and every step serving a criterion;
- how each step is checked, with the test that should fail before the change written first.

Show it to the owner with the risks, and with any question the spec leaves open.

**⛔ Wait for the owner's OK on the plan.** Then Status `planned` and the date.

## 5. Implement

Status `in progress`. Take the steps in order, in this session:
- After each step run the check that step names. The full `scripts/check_all.sh` (or the project's
  equivalent from `CLAUDE.md`) runs once in step 6, not after every step.
- Steps that are independent, touch different files and are big enough to be worth it may go to
  parallel subagents, each with the spec's path and its step.
- Anything learned that is not obvious from the code goes to knowledge in the same change
  (`project-kit:add-knowledge`).

If a step shows that the spec is wrong or incomplete, stop and bring it to the owner: change the
spec first, then the plan, then the code.

## 6. Verify (`verifier`)

Give `verifier` the spec's path and the base branch, and nothing about how you built it: its value
is that it did not see the work. It runs the full checks and judges each acceptance criterion.
Write its result into the Verification section.

Fix what fails and have only the failed criteria and the checks run again. If something still
fails after that second pass, bring it to the owner instead of looping.

Then Status `done`, and tell the owner, in their language: what changed, what was verified, and
exactly what they should test themselves.

Commit on a branch and open the PR with `project-kit:create-pr` (it links the spec and copies its
acceptance criteria), unless the project's rules say otherwise.
