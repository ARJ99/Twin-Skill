---
name: twin-skill
description: Find twin skills — installed skills that clash because they take different approaches to the same task, including the same skill name installed in both user and project scope. Use when installing a skill, when unsure which of several similar skills to use, or when the user asks about duplicate, conflicting, or overlapping skills.
---

# Twin-skill: detect conflicting skills

Skills are selected by how well their descriptions match the prompt, so two skills built for the same purpose can both be reachable, and the one whose description fits better silently wins even though their approaches clash. This skill finds those twins and recommends which one to disable.

Run the steps below against the two skill locations:

- **user scope**: `~/.claude/skills/`
- **project scope**: `.claude/skills/` under the working directory

Each skill is a folder holding a `SKILL.md` whose YAML frontmatter carries `name` and `description`. With a skill name given as the argument, audit that skill only; otherwise audit every skill in both scopes.

## 1. Build the inventory

Read only the frontmatter (the `---` block) of every `SKILL.md`. Record for each: name, scope, and the purpose as the description states it. A folder without a readable `SKILL.md` or frontmatter is reported as malformed, not analyzed.

## 2. Name duplicates

Check for duplicated `name` values in three passes: first within user scope, then within project scope, then across the two scopes. A duplicate within one scope is possible when a frontmatter `name` deviates from its folder name, so compare the frontmatter values, not the folder names. Across scopes, project scope shadows user scope for a duplicated name, so the user-scope copy is unreachable — recommend removing it or renaming one of the two, even when their content agrees. A name duplicate is a finding on its own; it needs no further analysis.

## 3. Group by purpose

Compare descriptions and cluster the skills that serve the same purpose, ignoring names. A same-purpose group can sit entirely within one scope or span both scopes — analyze both kinds. Skills with genuinely different purposes are not twins, whatever their names say. Only same-purpose groups continue to step 4; everything else is done.

## 4. Read the twins

For each same-purpose group, judge the approaches:

- If the descriptions show the same approach, stop: no conflict.
- If they differ, or the descriptions alone cannot tell, read both full `SKILL.md` bodies and compare the procedures: what each does step by step, what each mandates, and what each forbids.

A **clash** means the approaches are mutually exclusive — following one skill's procedure means not following the other's, such as two testing skills where one demands test-first red-green-refactor and the other prescribes code-first testing. Overlap without exclusivity — different facets of one domain, or complementary steps of one workflow — is not a clash.

## 5. Report

For every conflicting pair or group, list:

1. The skill names and their scopes.
2. The shared purpose, in one line.
3. The clashing approaches — one line per skill, quoting the instruction that conflicts.
4. Which skill to disable, and why: keep the one that matches the user's stated workflow or the more specific task; when neither wins on those, ask the user.

Recommend disabling by moving the skill's folder out of the skills directory (re-enable by moving it back). Plugin-provided skills (under `~/.claude/plugins/`) sit outside both scopes but can also twin with a local skill; include them only when the user asks.
