# twin-skill

A Claude Code skill that audits installed skills for conflicts — duplicated names and, more importantly, **twin skills**: two skills built for the same purpose whose approaches clash.

## The issue it addresses

Claude Code selects skills by how well their descriptions match the user's prompt. When two installed skills serve the same purpose but were built on different approaches, both remain reachable, and the agent silently picks the one whose description fits better — with no indication that the two approaches conflict. The failure is easy to miss because:

- The skills have **different names** (nothing flags them as related).
- Their descriptions may even look complementary while their procedures are mutually exclusive.
- The losing skill's rules are silently discarded, so behavior changes depending on which description happened to match the prompt.

A separate, simpler hazard is a **duplicated skill name across scopes**: the same `name` present in both user scope (`~/.claude/skills/`) and project scope (`.claude/skills/`), where project scope shadows user scope and the user-scope copy becomes unreachable dead weight.

## Purpose

`twin-skill` surfaces both hazards before they cause silent misbehavior. It is an **audit-only** skill: it reports findings and recommends which skill to disable — it never modifies, moves, or disables any skill itself.

## How to use it

Invoke it explicitly with `/twin-skill`, or let the agent reach it on its own — for example, when installing a new skill, when unsure which of several similar skills to use, or when asking about duplicate or conflicting skills.

**Usage**

| Invocation | Behavior |
|---|---|
| `/twin-skill` | Full audit of every skill in both scopes |
| `/twin-skill <name>` | Audits only the named skill and its twins |

**What it does, step by step**

1. **Build the inventory** — reads the YAML frontmatter (`name`, `description`) of every `SKILL.md` in user scope and project scope. Unreadable or missing files are reported as malformed, not analyzed.
2. **Name duplicates** — checks for duplicated `name` values in three passes: within user scope, within project scope, then across the two scopes (comparing frontmatter values, since a frontmatter `name` can deviate from its folder name). Cross-scope duplicates are flagged because project scope shadows user scope.
3. **Group by purpose** — clusters skills that serve the same purpose from their descriptions, ignoring names. A group can sit entirely within one scope or span both. Different-purpose skills are never compared further.
4. **Read the twins** — for each same-purpose group, compares descriptions first; only when they hint at a conflict does it read the full skill definitions and compare procedures. A **clash** means the approaches are mutually exclusive (following one means not following the other, e.g., test-first vs. code-first testing). Overlap without exclusivity — different facets of one domain, or complementary steps of one workflow — is explicitly not a clash.
5. **Report** — for every conflicting pair or group: the skill names and scopes, the shared purpose, the clashing instructions quoted one line each, and which skill to disable and why (keeping the one matching the user's workflow or the more specific task). When neither wins, it asks the user.

## Outcome

For a clean installation, the audit reports the inventory and confirms no name duplicates and no approach clashes. Where conflicts exist, the report lists each conflicting pair or group with quoted evidence and a concrete recommendation, phrased as:

> Disable by moving the skill's folder out of the skills directory (re-enable by moving it back).

Disabling stays in your hands: the skill only shows findings and recommends — you decide and act.

## Example finding

An audit of a real installation found, inside one tool's skill family, three conflicts that illustrate the problem:

| Conflict | Skill A | Skill B | The clash |
|---|---|---|---|
| Starting a change | `openspec-new-change` — *"Do NOT create any artifacts yet"* | `openspec-propose` / `openspec-ff-change` — *"Create every artifact in the required set"* | One prompt routes to 0 artifacts created, another to all 4 — decided silently by description match |
| One-shot generation | `openspec-propose` — hard planning-only stop, never implements in the same response | `openspec-ff-change` — no planning boundary, *"prefer making reasonable decisions to keep momentum"* | Near-duplicate bodies with divergent guardrails |
| Advancing a change | `openspec-continue-change` — *"Create ONE artifact per invocation"* | `openspec-ff-change` — all artifacts in one run | Overlapping natural-language triggers, incompatible step counts |

## Scope notes

- **Locations audited:** user scope `~/.claude/skills/` and project scope `.claude/skills/` (under the working directory).
- **Plugin skills** (under `~/.claude/plugins/`) sit outside both scopes but can also twin with a local skill; they are included only when requested.
- **Files:** `SKILL.md` (the skill definition) and this `README.md`.

## Security scan

Scanned with SkillSpector 2.12.0: risk score 0, severity LOW, zero findings across all static analyzers (artifact integrity, prompt injection, tool misuse, data exfiltration, memory poisoning, and others). The skill is pure markdown with no scripts, hooks, or tool permissions.
