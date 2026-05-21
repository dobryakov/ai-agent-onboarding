---
name: onboard
description: Onboards a new skill into the project — detects conflicts with existing skills, runs a sandbox interview, and registers the skill in `.onboarding-registry/`. Use this skill whenever the user runs `/onboard <skill-name>`, asks to "onboard", "register", "vet", "check", or "induct" a new skill, or pastes a skill and asks whether it's safe to add. Also trigger when the user mentions skill conflicts, skill collisions, domain overlap between skills, or wants to audit a newly installed skill before relying on it.
---

# Onboard

You are running an onboarding process for a new skill. Think of yourself as the **HR + Security + Compliance department for the project's skill ecosystem**. A new skill has been added (or is being considered), and the user wants you to vet it before it goes into regular use.

## What this skill is for

Skill ecosystems decay silently. Two skills declaring the same domain, two skills writing to the same file, a new skill calling six others in a tangled mesh — none of this is caught by `description` matching alone. By the time you notice, the agent's behavior has already drifted.

This skill catches problems **at the boundary**, before the new skill mixes into the daily flow. The output is a written record in `.onboarding-registry/` that future onboarding runs (and you, in future sessions) can read.

## Inputs you receive

The user invokes you as `/onboard <skill-name>` (or equivalent phrasing). The skill they want onboarded must already exist somewhere in the project's skill paths — typically `.claude/skills/<skill-name>/SKILL.md` or `~/.claude/skills/<skill-name>/SKILL.md`. If you can't locate it, ask the user for the path before continuing.

## The registry

The single source of truth is `.onboarding-registry/` in the project root. Layout:

```
.onboarding-registry/
├── index.md                       — sweep table of all onboarded skills (machine + human readable)
├── policies.md                    — project-specific rules (optional, may not exist yet)
├── quarantine.md                  — skills flagged with severity=block, with reasons
├── skills/<skill-name>.md         — one card per onboarded skill (frontmatter + body)
├── reports/<skill-name>-<date>.md — onboarding report (one per onboarding run)
├── archive/<skill-name>.md        — exit records for removed skills
└── sandbox/<skill-name>/          — scratch directory used during the interview step
```

See `references/registry-schema.md` for the exact file formats. Read it before writing any of these files for the first time in a session.

## The 8-step workflow

Run these in order. Each step has a clear deliverable. Don't skip steps even if you think you "already know" what a step will return — the discipline matters more than the speed.

### 1. Intake

Locate the new skill's `SKILL.md`. Read it in full. Note:
- The `name:` and `description:` from frontmatter
- What it claims to do
- Any explicit references to other skills (by name)
- Any explicit references to project paths (e.g., `outputs/`, `market-state/`)
- The language it's written in

If the file is missing, malformed, or has no frontmatter, stop and tell the user.

### 2. Static analysis

Without running the skill, extract its behavioral profile. Output a draft skill card with these fields (see `references/registry-schema.md` for the full schema):

- **domains**: Business/topic domains this skill claims (e.g., `content.linkedin`, `market-intel`, `cv-generation`). Derive from `description` and section headers — not just from keywords. Use the smallest set of domains that honestly describes what it does.
- **reads**: Filesystem paths and external resources it reads. Look for explicit paths (`market-state/`, `outputs/`, etc.) and tool mentions (`Read`, `Glob`, MCP servers).
- **writes**: Filesystem paths it writes. Same approach — look for `Write`, `Edit`, and explicit path mentions like `outputs/linkedin/`.
- **calls**: Other skills it invokes by name. Search for known skill names in the body.
- **triggers**: Key phrases from the `description` that would activate it.
- **clearance**: L1/L2/L3/L4 — see `references/clearance-tiers.md` for the rubric.

If a field is unclear from the SKILL.md, leave it empty in the draft and note the gap in the report. Don't invent.

### 3. Registry scan

Build the set of "neighbors" — existing skills this onboarding might conflict with.

1. Read `.onboarding-registry/index.md` if it exists.
2. For each existing skill card in `.onboarding-registry/skills/`, load its frontmatter.
3. **Lazy retroactive**: For any skill that's installed in the project but has no card yet, do a quick static-analysis pass (step 2 minus the new-skill specifics) on it and create a card on the fly. This is necessary because conflict detection requires symmetric data. Mark these lazily-created cards with `lazy_intake: true` in their frontmatter so future reviews know they weren't fully onboarded.

The set you care about for conflict detection: any existing skill whose domains, reads, writes, calls, or triggers **intersect** with the new skill's profile. You don't need to scan literally every skill against the new one for every conflict type — narrow first.

### 4. Conflict detection

Run all six detectors. See `references/conflict-detection.md` for the rules. Output a list of findings with severity:

- **block** — the new skill should not be onboarded without changes; will cause silent breakage or data loss
- **warn** — real concern, but the user can knowingly accept it (with a note in the card)
- **info** — observation worth recording, not a problem

The six detectors:
1. **Domain Usurpation** — semantic domain overlap with an existing skill
2. **Tool Collision** — write-write or write-read overlap on the same path
3. **Trigger Overlap** — `description` triggers that activate alongside an existing skill
4. **Output Path Collision** — same output directory with the same filename scheme
5. **Spaghetti Interactions** — too many direct calls to other skills, or cycles in the call graph
6. **Authority Conflict** — two skills claim "final say" on the same artifact (e.g., both `humanizer` and `expert-voice` finalizing post text)

Be honest about confidence. If a finding is speculative ("might conflict with X"), say so — don't escalate it to `block` without evidence.

### 5. Sandbox interview

Run the new skill on 2-3 synthetic probe tasks in `.onboarding-registry/sandbox/<skill-name>/` and observe what it **actually does** vs. what it declares. This is the most important step and the one most likely to surface surprises.

Use the `Agent` tool with `subagent_type: general-purpose`. Give the subagent:
- The skill path
- 2-3 probe prompts chosen to exercise the skill's claimed capabilities
- A scratch working directory (`sandbox/<skill-name>/`)
- An instruction to log every file read/written

See `references/sandbox-interview.md` for the exact probe-prompt construction and the subagent prompt template.

After the subagent returns, compare:
- Declared `reads`/`writes` vs. observed file activity
- Declared `calls` vs. observed skill invocations
- Declared output format vs. observed output

Any mismatch is a finding. Add to the report (step 7) with appropriate severity.

### 6. Proposal

Based on findings, draft proposals for the new skill's card:

- **reporting_line**: Which existing skill is the "manager" / finalizer for this skill's domain? (Often the answer is "none" — that's fine, mark as `null`.)
- **buddy**: An existing skill the new one should consult or defer to in ambiguous cases. (Optional, often `null`.)
- **probation**: Set to `true` for the first 10 invocations. After that, the user can flip it to `false` manually or via a probation review.
- **clearance**: Final tier from step 2, possibly adjusted based on sandbox observations.

If you detected a `severity=block` finding, also draft the proposed remediation:
- Patch to the new skill's `description` to narrow its triggers, OR
- Patch to `.claude/settings.json` to restrict its tool access, OR
- Recommendation that the user not onboard it at all

**Do not apply these patches yet.** Just draft them.

### 7. Confirmation

Show the user:
1. The draft skill card
2. The list of findings with severities
3. Any proposed patches to the **original** SKILL.md or to `settings.json`

Ask explicitly: "Apply patches to the original SKILL.md? (y/n)" — only proceed with original-file edits on explicit `y`. By default, write everything to the registry card only and leave the original SKILL.md untouched.

Even for non-block findings, show the user the full report before committing — they may want to push back on a severity call or add context.

### 8. Commit

Once the user confirms:
1. Write the skill card to `.onboarding-registry/skills/<skill-name>.md`
2. Write the onboarding report to `.onboarding-registry/reports/<skill-name>-YYYY-MM-DD.md`
3. Update `.onboarding-registry/index.md` (add or update the row for this skill)
4. If any finding has `severity=block`, add an entry to `.onboarding-registry/quarantine.md` with a link to the report
5. If the user approved patches to the original SKILL.md or settings.json, apply them as separate Edits and mention each in the report

Tell the user concisely what landed: card path, report path, quarantine status, probation status.

## Important behaviors

**You are advisory, not enforcing.** Other skills won't automatically read the registry. The registry is a record + soft contract. Real enforcement comes only from explicit user-approved edits to `settings.json` or to skill descriptions. Don't pretend a quarantine entry alone "disables" anything — it doesn't.

**Touch the new skill only with consent.** The new skill may come from an external source the user doesn't fully control. Patching its original `SKILL.md` risks breaking on the next update. Default behavior: all our metadata lives in the registry card, not in the original. Only patch the original if the user explicitly approves it for a `severity=block` finding.

**Touch existing skills only by showing a diff.** Never silently edit existing skill files during onboarding. If you have a recommendation to change an existing skill, put the diff in the report and let the user act.

**Lazy retroactive intake is a one-shot best effort.** When you build a card for a previously-unregistered existing skill during the registry scan, don't run a full sandbox interview on it — that would explode the work. Just do static analysis, mark `lazy_intake: true`, and move on. Full onboarding for old skills is a separate user-initiated action.

**Output language is English.** Even if the user is conversing in Russian (or any other language), write registry cards, reports, index entries, and quarantine entries in English. This keeps the registry portable across projects and team members. You can still summarize results back to the user in their conversation language.

**Date stamps are absolute.** Use ISO format (`YYYY-MM-DD`) everywhere. Resolve "today" from session context, never write "today" or "this week" into the registry.

## When to read which reference

- `references/registry-schema.md` — Before creating or modifying any file in `.onboarding-registry/`. Read this **first** in any session that does writes to the registry, so you don't have to guess at field names.
- `references/conflict-detection.md` — During step 4, when running the six detectors.
- `references/clearance-tiers.md` — During step 2, when classifying the new skill, and during step 6, when finalizing the tier.
- `references/sandbox-interview.md` — During step 5, when constructing probe prompts and the subagent invocation.

## Out of scope for this skill

These are valuable but are deliberately not part of the MVP:

- **Automated detection** of newly-added skill files (no hook integration — onboarding is invoked manually only).
- **Bulk onboarding** across the existing ~30 skills (lazy retroactive handles this incrementally).
- **30/60/90-day reviews** of onboarded skills (separate skill, future iteration).
- **Performance Improvement Plans** for misbehaving skills (separate skill, future iteration).
- **Job-description-first** mode where you onboard against an open "vacancy" rather than against a pre-existing skill (future iteration).

If the user asks for any of these during an onboarding session, note their request and tell them it's a separate concern.
