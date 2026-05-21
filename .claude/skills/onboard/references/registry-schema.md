# Registry schema

Exact file formats for everything written under `.onboarding-registry/`. Read this before creating or editing any registry file — guessing at field names will produce an inconsistent registry that's hard to query later.

## skills/&lt;skill-name&gt;.md — skill card

One file per onboarded skill. Single source of truth for that skill's profile in the project.

```markdown
---
name: <skill-name>
onboarded_date: 2026-05-21
onboarded_by: onboard@v1
source: <path-or-URL-where-the-skill-came-from>
status: active | quarantined | probation | archived
probation: true | false
probation_runs_remaining: 10            # only if probation: true
clearance: L1 | L2 | L3 | L4
lazy_intake: false                       # true if this card was auto-created during a registry scan
domains:
  - <domain.subdomain>
reads:
  - <path-or-resource>
writes:
  - <path-or-resource>
calls:
  - <other-skill-name>
triggers:
  - <key phrase from description>
reporting_line: <skill-name | null>      # who has "final say" over this skill's domain
buddy: <skill-name | null>               # consult-first skill in ambiguous cases
last_report: reports/<skill-name>-YYYY-MM-DD.md
---

# <skill-name>

## Summary
One-paragraph plain-English description of what this skill does and when.

## Notes
Anything the onboarding process flagged but did not block on. Caveats, known overlaps, deferred concerns.

## Findings history
- 2026-05-21 — initial onboarding — see [report](../reports/<skill-name>-2026-05-21.md)
```

## reports/&lt;skill-name&gt;-YYYY-MM-DD.md — onboarding report

One per onboarding run. Append-only — never overwrite a prior report; create a new one with a new date.

```markdown
---
skill: <skill-name>
date: 2026-05-21
run_type: initial | re-onboarding | probation-review
onboard_version: v1
result: passed | passed-with-warnings | blocked
---

# Onboarding report: <skill-name> (2026-05-21)

## Intake
- Skill path: <path>
- Declared name: <name>
- Declared description: <first line>
- Language: <en | ru | mixed>

## Static analysis
(populated draft card here, before sandbox observations)

## Registry scan
- Neighbors identified: <skill-1>, <skill-2>, ...
- Lazy cards created during scan: <skill-3>

## Findings

### [block | warn | info] <finding-id>: <short title>
**Detector:** <one of the six>
**Confidence:** high | medium | low
**Evidence:** <what we observed that supports this finding>
**Recommendation:** <what the user should do>

(repeat for each finding)

## Sandbox interview
- Probe tasks: <list>
- Declared vs observed reads: <diff>
- Declared vs observed writes: <diff>
- Declared vs observed calls: <diff>
- Notable behavior: <anything surprising>

## Proposals
- reporting_line: <skill | null>
- buddy: <skill | null>
- probation: true | false
- clearance: L<n>
- Patches to original SKILL.md: <diff or "none">
- Patches to settings.json: <diff or "none">

## Decisions
- User approved patches: yes | no | partial
- Final card committed at: skills/<skill-name>.md
- Quarantine entry: yes | no
```

## index.md — sweep table

Generated/updated by the onboarding skill. Never hand-edit.

```markdown
# Onboarding registry index

Last updated: 2026-05-21

| Skill | Status | Clearance | Domains | Probation | Last report |
|---|---|---|---|---|---|
| <name> | active | L2 | content.linkedin, personal-brand | no | [2026-05-21](reports/<name>-2026-05-21.md) |
| <name> | quarantined | L3 | market-intel | n/a | [2026-05-21](reports/<name>-2026-05-21.md) |
```

When updating, regenerate the whole table from the cards in `skills/` — don't try to patch a single row.

## quarantine.md — block-severity skills

```markdown
# Quarantine

Skills onboarded with at least one `severity=block` finding. Other skills should consider these unsafe to collaborate with until the block is resolved.

## <skill-name>
- **Onboarded:** 2026-05-21
- **Reason:** <short summary of the blocking finding>
- **Report:** [reports/<skill-name>-2026-05-21.md](reports/<skill-name>-2026-05-21.md)
- **Resolution:** <what would need to change to remove from quarantine>
```

## archive/&lt;skill-name&gt;.md — exit record

Written when a skill is removed from the project. The onboarding skill doesn't create these automatically — the user does, or a future offboarding skill.

```markdown
---
skill: <skill-name>
archived_date: <date>
last_active_card: <snapshot of the final card frontmatter>
reason: superseded | unused | conflicting | user-removed
replacement: <skill-name | null>
---

# Archive: <skill-name>

## Why removed
<short explanation>

## Lessons for future onboarding
<what to flag if a similar skill is proposed in the future>
```

## policies.md — project-specific rules

Optional. Hand-written by the user or evolved over time. If present, the onboarding skill **reads it during step 4** (conflict detection) and uses it to adjust severities or to add project-specific detectors.

Example structure:

```markdown
# Onboarding policies for this project

## Domain ownership
- `market-intel` is owned by `lead-intel` and `vacancy-intel`; new skills in this domain must defer to them.
- `outputs/linkedin/` write access requires reporting_line set to `linkedin-post-writer`.

## Forbidden patterns
- No new skill may modify `.claude/settings.json` directly; use `update-config` instead.

## Required fields
- All content-writing skills must declare a `reporting_line` of `expert-voice` or `humanizer`.
```

If `policies.md` does not exist, that's fine — proceed with the default detectors only.
