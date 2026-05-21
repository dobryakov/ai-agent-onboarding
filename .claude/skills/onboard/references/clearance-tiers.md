# Clearance tiers

Every onboarded skill is assigned a clearance tier L1-L4. The tier determines how strict onboarding is and how much the user should trust the skill to act without confirmation.

The analogy is corporate security clearance: not every employee has access to every system, and the higher the access, the more vetting required before you grant it.

## L1 — Read-only

The skill only reads existing files and produces output to stdout or to the conversation. It never writes to the filesystem (or only writes to scratch / temp directories it owns).

**Examples in this project:** `book-search-helper`, `evidence-finder` (when it returns inline results), `librarian`.

**Onboarding requirements:**
- Static analysis only; sandbox interview optional
- Probation: 5 invocations
- No `reporting_line` required
- Lowest risk — quarantine only on egregious findings (e.g., trigger overlap with a slash command)

## L2 — Writes own outputs

The skill writes to a directory it owns — typically a subdirectory of `outputs/` or a per-skill scratch area. It does not touch shared state or files owned by other skills.

**Examples in this project:** `linkedin-post-writer` (writes to `outputs/linkedin/`), `cv-writer` (writes to `outputs/resume/`), `fb-post-writer`.

**Onboarding requirements:**
- Static analysis + sandbox interview required
- Probation: 10 invocations
- Should declare `reporting_line` if a finalizer skill exists in the same domain
- Output Path Collision is the primary detector to focus on

## L3 — Edits shared state

The skill modifies files that other skills also depend on — typically `market-state/`, project-level indexes, or cross-skill knowledge bases.

**Examples in this project:** `update-market-state`, `action-planner`, `action-update`, `chronographer` (writes to per-platform output directories that other skills read).

**Onboarding requirements:**
- Static analysis + sandbox interview required
- Probation: 20 invocations
- **Must** declare `reporting_line` — there must be a named accountable owner for the shared state
- Tool Collision is the primary detector
- `policies.md` rules apply more strictly at this tier

## L4 — Modifies harness

The skill changes how Claude itself behaves — edits `.claude/settings.json`, installs hooks, modifies other skills, or changes keybindings.

**Examples in this project:** `update-config`, `keybindings-help`, the `onboard` skill itself.

**Onboarding requirements:**
- Static analysis + sandbox interview required
- Probation: 30 invocations
- **Must** have explicit user approval recorded in the onboarding report (not just an implicit "the user added this skill")
- Authority Conflict and Spaghetti Interactions detectors get extra scrutiny
- A finding at any level escalates one severity step (warn → block, info → warn) because harness-level mistakes are hardest to undo

## How to classify

During step 2 (static analysis), assign a tier based on what the skill's body and frontmatter declare. During step 5 (sandbox interview), revisit the tier in light of observed behavior:

- If the skill claimed L2 but the sandbox showed it writing to `market-state/`, that's a tier mismatch — finding with `severity=warn` (or `block` if writes were destructive).
- If the skill claimed L4 but the sandbox showed it only reading, that's also a finding — but `severity=info`. It's safer than declared, not less safe.

The final tier in the card should reflect **observed behavior**, not declared behavior. Note the mismatch in the report's "Notes" section so future onboarding has the context.

## When in doubt

Default to the higher tier. The cost of treating an L2 skill as L3 is a slightly more thorough onboarding. The cost of treating an L3 skill as L2 is missing a real risk.
