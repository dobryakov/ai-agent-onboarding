# AI Agent Onboarding

A discipline, a skill, and a registry for inducting new AI skills into a Claude Code project without breaking the ones already there.

## Why this exists

Modern AI-assistant projects accumulate **skills** — small, declarative units that extend the assistant's behavior. Each skill is a markdown file with a YAML frontmatter (`name`, `description`) and a body of instructions. The assistant decides at runtime which skill to consult, based on the skill's `description` matched against the user's request.

This design is elegant when you have three skills. It becomes a quiet disaster when you have thirty.

The failure modes are not loud. Nothing throws an exception. Skills don't formally collide at the type level — they collide in behavior, hours or days after they were installed:

- Two skills both claim to handle "writing LinkedIn posts," and the assistant non-deterministically picks one. Outputs become inconsistent.
- Two skills both have write access to the same shared state file. Last-write-wins eventually destroys context.
- A new skill quietly walks into the domain another skill owns, and the user finds out only when downstream skills stop receiving the data they expected.
- A skill calls four other skills in a free-form way, and a small change in one of them ripples unpredictably across the system, breaking determinism and quintupling token cost.
- Two finalizer skills both insist on having the last word, and the artifact oscillates between their respective styles.

These are not bugs in any one skill. They are **integration bugs in the skill ecosystem**. They don't show up in unit tests because there are no unit tests for a markdown file. They show up only in practice, only after the cost has been paid.

This project is the answer to: *how do you catch these problems at the boundary, before a new skill mixes into the daily flow?*

## The mental model: HR + Security + Compliance

We borrowed the metaphor from how large organizations hire and onboard employees. The parallels are surprisingly tight:

| Hiring an employee | Onboarding a skill |
|---|---|
| Job description / vacancy posting | A declared need in the project's skill ecosystem |
| Resume / CV | The skill's `SKILL.md` and frontmatter |
| Interview | Sandbox run on probe prompts |
| Reference check | Scan of where the skill came from, prior cards in the registry |
| Background check / security clearance | Clearance tier classification (L1-L4) |
| Probation period | First N invocations under heightened scrutiny |
| Org chart / reporting line | Declared finalizer skill in the same domain |
| Buddy / mentor | A designated peer skill the newcomer should consult |
| Compliance training | Project-specific `policies.md` |
| 30/60/90 review | Periodic re-onboarding (future iteration) |
| Performance Improvement Plan | Description patches before quarantine (future iteration) |
| Exit interview | Archive record with reason for removal |

The metaphor is not decorative — it's load-bearing. It gives us a stable, well-understood framework for what "good integration" means, what to record, when to escalate, and how to think about lifecycle. Every part of the system maps to a part of the metaphor, which keeps the design coherent and easy to extend.

## Architecture overview

There are three pieces, and they are deliberately decoupled:

1. **The `onboard` skill** — lives at `.claude/skills/onboard/`. The active component. Reads SKILL.md files, runs detectors, produces reports.
2. **The registry** — lives at `.onboarding-registry/` in the project root. The passive component. A flat-file database of cards, reports, and policy.
3. **The skills under onboarding** — live wherever skills normally live (`.claude/skills/`, `~/.claude/skills/`, or any other path the harness searches). Unchanged by the system, except when the user explicitly approves a patch.

The `onboard` skill is **advisory**, not enforcing. It records, recommends, and produces evidence. It does not — and cannot — disable a skill at runtime. The runtime harness still loads every installed skill regardless of registry state. Real enforcement happens only through two narrow channels, both gated by explicit user consent:

- Edits to the **original SKILL.md** (typically narrowing the `description` to reduce trigger overlap)
- Edits to **`.claude/settings.json`** (restricting tool access via the permission system)

Everything else is a soft contract: other skills *can* consult the registry, the user *can* honor a quarantine entry. The advisory-only design is a deliberate choice. See "Design decisions" below.

## Directory structure

```
project-root/
├── .claude/
│   └── skills/
│       ├── onboard/
│       │   ├── SKILL.md                       — main workflow, ~250 lines
│       │   └── references/
│       │       ├── registry-schema.md         — exact file formats
│       │       ├── conflict-detection.md      — six detectors with rules
│       │       ├── clearance-tiers.md         — L1-L4 rubric
│       │       └── sandbox-interview.md       — probe-agent template
│       └── <other skills installed in the project>
│
├── .onboarding-registry/
│   ├── index.md                               — generated sweep table of all onboarded skills
│   ├── policies.md                            — project-specific rules (optional, hand-written)
│   ├── quarantine.md                          — skills with severity=block findings
│   ├── skills/
│   │   └── <skill-name>.md                    — one card per onboarded skill
│   ├── reports/
│   │   └── <skill-name>-YYYY-MM-DD.md         — onboarding report, append-only
│   ├── archive/
│   │   └── <skill-name>.md                    — exit record for removed skills
│   └── sandbox/
│       └── <skill-name>/                      — scratch dir used during interview
│
└── README.md                                  — this file
```

The registry is in the project root, not under `.claude/`. Skills can come from many sources (vendor plugins, shared team libraries, personal toolboxes), and the user often cannot control them. The registry is **about** those skills, not part of the Claude harness configuration, so it sits in its own top-level directory and is independently version-controllable.

## The 8-step onboarding workflow

When the user runs `/onboard <skill-name>`, the `onboard` skill executes these steps in order. Each has a clear deliverable; the discipline matters more than the speed.

### Step 1 — Intake

Locate the new skill's `SKILL.md` file. Parse it. Extract the declared name, description, language, and any explicit references to other skills or to project paths.

If the file is missing, malformed, or has no frontmatter, the process halts and asks the user for help. We do not guess.

### Step 2 — Static analysis

Without running the skill, build a draft **behavioral profile**. The profile has six fields:

- `domains` — business/topic areas the skill claims. Derived semantically, not by keyword match. The smallest honest set is preferred.
- `reads` — filesystem paths and external resources the skill reads.
- `writes` — filesystem paths the skill writes.
- `calls` — other skills it invokes by name.
- `triggers` — key phrases from `description` that would activate it.
- `clearance` — L1-L4 tier (see "Clearance tiers" below).

Unclear fields are left empty and noted as gaps in the report. Inventing is forbidden — a fabricated `reads:` entry is worse than no entry, because it creates a false sense of completeness.

### Step 3 — Registry scan

Build the set of *neighbors* — existing skills that might conflict with the new one.

The registry might not have cards for every installed skill. Skills installed before `onboard` existed, or installed from external sources, may not yet be cataloged. To handle this, the scan uses **lazy retroactive intake**: for any installed skill not yet in the registry, run a quick static-analysis pass (step 2 minus the interview), build a card, and flag it `lazy_intake: true` so future reviews know it wasn't fully onboarded.

This is a pragmatic compromise. A full retroactive onboarding sweep would explode the work. Lazy intake gives us enough symmetric data to detect conflicts now and gradually grows the registry's quality without a flag day.

### Step 4 — Conflict detection

Run six detectors:

1. **Domain Usurpation** — two skills claim ownership of the same business domain and do the same thing in it.
2. **Tool Collision** — two skills both have write access to the same path, or one writes while another reads concurrently.
3. **Trigger Overlap** — `description` triggers that activate alongside an existing skill, especially slash-command collisions.
4. **Output Path Collision** — same output directory with overlapping filename schemes.
5. **Spaghetti Interactions** — too many direct calls to other skills, cycles in the call graph, or free-form calls without a clear contract.
6. **Authority Conflict** — two skills both claim "final say" over the same artifact.

Each finding is tagged with severity:

- **block** — silent breakage or data loss is highly likely; should not be onboarded as-is
- **warn** — real concern, acceptable if the user knowingly proceeds
- **info** — observation worth recording, not a problem

Severity choices err toward the lower end on purpose. Onboarding that cries wolf gets ignored.

Project-specific rules in `policies.md` (if present) can add detectors or adjust severities. For example, a policy might declare "all skills writing to `outputs/x/` must declare reporting_line to skill-Y" — violations of that policy produce findings even if none of the six built-in detectors fire.

### Step 5 — Sandbox interview

The most important step and the one most likely to surface real surprises. **Declared behavior is not the same as observed behavior.**

The skill is run on 2-3 synthetic probe prompts in an isolated working directory (`.onboarding-registry/sandbox/<skill-name>/`). The run is dispatched via the `Agent` tool with `subagent_type: general-purpose`. The subagent acts as a user submitting probe prompts, observes what the skill does, and reports back facts only — no critique, no rewriting.

The interview compares:

| Declared | Observed | Action |
|---|---|---|
| `reads: [A, B]` | Reads A, B, C | Finding: undeclared read of C |
| `writes: [outputs/X/]` | Writes to `state/Y` | Finding: undeclared write to shared state → escalate clearance |
| `calls: [skill-A]` | Calls skill-A and skill-B | Finding: undeclared call (Spaghetti risk) |
| No `calls` declared | Calls 4 skills | Finding: undeclared dependency graph |

Each divergence becomes a finding. The final clearance tier in the card reflects **observed** behavior, not declared — if a skill claimed L2 but the sandbox showed it editing shared state, it gets reclassified to L3 with a note.

The probe prompts are picked to exercise three angles: the golden path (does it work?), an edge case (does it overstep?), and a resource probe (does it actually read/write what it claims?). Probes are written in the language the skill expects.

If the skill genuinely can't run in a sandbox — for example, a skill that requires live MCP connectivity to a private service — we fall back to a "paper interview": careful prediction of behavior based on close reading, with the report flagging that no live run occurred and findings have lower confidence.

### Step 6 — Proposal

Based on findings, draft proposals for the skill's card:

- `reporting_line` — which existing skill is the "manager" / finalizer for this domain (often `null`)
- `buddy` — peer skill to consult in ambiguous cases (often `null`)
- `probation` — `true` for the first N invocations (N varies by tier)
- `clearance` — finalized tier from step 2 plus sandbox observations

If any finding has `severity=block`, additionally draft the proposed remediation:

- Patch to the new skill's `description` to narrow its triggers, OR
- Patch to `.claude/settings.json` to restrict tool access, OR
- Recommendation that the user not onboard at all

These patches are drafted, not applied. The split between drafting and applying is deliberate: the system can recommend aggressively without being able to break things behind the user's back.

### Step 7 — Confirmation

Show the user:

1. The draft skill card
2. The full list of findings with severities and evidence
3. Any proposed patches to the original SKILL.md or to `settings.json`, as explicit diffs

Patches to the **original** SKILL.md are applied only on explicit `y`. The original might come from an external source the user doesn't control, and patching it risks being clobbered on the next update. The default is to record everything in the registry card and leave originals alone.

Even non-blocking findings get surfaced before commit. The user may want to push back on a severity call or add context the system couldn't know about.

### Step 8 — Commit

After user confirmation:

1. Write the skill card to `.onboarding-registry/skills/<skill-name>.md`
2. Write the onboarding report to `.onboarding-registry/reports/<skill-name>-YYYY-MM-DD.md`
3. Regenerate `.onboarding-registry/index.md` from all current cards (full rebuild, not incremental)
4. If `severity=block`, add an entry to `.onboarding-registry/quarantine.md`
5. If patches were approved, apply them as separate, attributable edits

The `index.md` rebuild is deliberately wholesale rather than incremental — incremental updates to a sweep table are a classic source of drift, and the cost of rebuilding from ~30 cards is negligible.

## Clearance tiers

Every onboarded skill is assigned a tier. The tier is a compact summary of how much the skill can affect the system, and onboarding strictness scales with it.

- **L1 — Read-only.** The skill reads existing files and produces output to the conversation. Never writes to the filesystem outside its own scratch area. Lowest onboarding bar; probation 5 invocations.

- **L2 — Writes own outputs.** Writes to a directory it owns (typically a subdirectory of `outputs/`). Does not touch shared state. Probation 10 invocations. Should declare `reporting_line` if a finalizer skill exists in the same domain.

- **L3 — Edits shared state.** Modifies files that other skills depend on. Probation 20 invocations. **Must** declare `reporting_line` — there must be a named accountable owner for the shared state. Tool Collision detector applies extra scrutiny.

- **L4 — Modifies harness.** Changes how the assistant itself behaves: edits `.claude/settings.json`, installs hooks, modifies other skills, changes keybindings. Probation 30 invocations. Findings escalate one severity step (warn → block, info → warn) because harness-level mistakes are hardest to undo.

The classification is done during step 2 (from declarations) and revisited during step 5 (from observed behavior). Default to the higher tier when in doubt: the cost of being slightly stricter is small, while the cost of treating an L3 skill as L2 is missing a real risk.

## What gets recorded and why

Every step produces records. The intent is that **future onboarding runs can read past ones** — the registry is institutional memory, not just bookkeeping.

The card (`skills/<skill-name>.md`) is the single source of truth for that skill's status. It carries frontmatter (status, clearance, domains, reads/writes, calls, triggers, reporting_line, buddy, probation, lazy_intake) and a human-readable body (summary, notes, findings history).

The report (`reports/<skill-name>-YYYY-MM-DD.md`) is append-only. Each onboarding run produces a new report; old reports are never overwritten. This keeps the audit trail intact across re-onboardings and probation reviews.

The quarantine entry (`quarantine.md`) is a project-level signal that a skill is unsafe to rely on. It does not technically disable anything — it's a coordinated piece of evidence that other skills and the user can use to make decisions.

The archive entry (`archive/<skill-name>.md`) is written when a skill is removed. It captures *why*: superseded, unused, conflicting, user-removed. Future onboarding runs can read the archive when evaluating a similar new skill — "we've seen this kind of thing before, here's what happened."

`policies.md` is the only hand-written file in the registry. Everything else is generated. Policies are project-specific rules: domain ownership ("X is owned by Y; new skills here must defer to Y"), forbidden patterns ("no skill may modify `settings.json` directly; use the dedicated config skill"), required fields ("all content writers must declare reporting_line to one of [A, B]"). The onboarding process reads policies during step 4 and adjusts findings accordingly.

## Design decisions and tradeoffs

This section is for the engineer who wants to understand *why* the system is shaped the way it is.

### Why advisory, not enforcing

The system records and recommends; it does not block at runtime. We could have built actual enforcement — a hook that intercepts skill invocations and refuses to run quarantined ones. We did not, for three reasons:

1. **Reversibility.** A misclassified quarantine that silently kills a skill is much worse than a flagged warning the user can override. Mistakes in soft systems are cheap; mistakes in hard systems compound.
2. **External skills.** Many skills come from sources the user doesn't fully control (vendor plugins, shared libraries). Hard-blocking those at runtime turns the registry into a hostile gatekeeper, which is the wrong stance for a tool that should help, not police.
3. **Composability.** Hard enforcement would couple the registry to the harness, making the registry useless outside the original project. Soft enforcement keeps the registry a portable artifact — you can carry it between projects and it still means something.

The user can always escalate to hard enforcement by running `update-config` against `settings.json`. The registry helps them decide *when* that's worth doing.

### Why frontmatter in the card, not in the original SKILL.md

The information about a skill — its domains, reads, writes, clearance — could in principle live in the skill's own frontmatter. We deliberately keep it in the registry card instead.

The original SKILL.md often comes from outside the project. Editing it risks being overwritten when the skill updates. Worse, our custom fields would silently bitrot if the skill's author doesn't know they exist. The registry card is *ours*. It's the project's view of the skill, and it survives independent of the skill's source.

The user can still opt into writing our fields back into the original SKILL.md — we ask at confirmation time — but the default is to keep the original pristine.

### Why English for the registry, even when conversing in other languages

The registry is institutional memory and may be read by many people, across many projects, over a long time. English is the lingua franca of software engineering and the most likely shared language. Conversation responses to the user can be in whatever language they prefer; the artifacts stored in the registry should be portable.

### Why lazy retroactive intake instead of bulk onboarding

A bulk-onboarding pass over all installed skills would produce noisy, half-baked cards for everything at once. Lazy intake fills the registry as the user actually engages with it — every new onboarding adds at most a few neighbor cards, and the user reviews each report as part of the normal flow. The registry grows in quality with use, rather than landing in a single noisy event.

### Why manual trigger instead of an auto-detect hook

We considered a filesystem hook that auto-detects newly added skill files and runs onboarding automatically. We didn't ship it for v1 because:

- Skills are added in different ways (manual paste, vendor install, plugin sync). Detecting "new" is harder than it sounds.
- Auto-runs would generate background work the user didn't initiate, which violates the principle that the registry should be a *response* to user intent, not a pre-emptive watchdog.
- A user who copies a skill into the project is, by that act, already willing to run `/onboard` on it. The friction is low.

The hook is on the roadmap if usage shows it's needed.

### Why "block / warn / info" instead of finer granularity

A severity scale with five or seven levels reads as precise but is in practice impossible to calibrate. Three levels force a real decision: is this *stop the user from doing it as-is* (block), is this *worth a sanity check* (warn), or is this *a fact for the record* (info). Anything finer becomes vibes-coding.

### Why six detectors and not more

The six are not arbitrary — each corresponds to a class of integration bug we observed in real ecosystems. Adding more would dilute the focus and dilute the severity calibration. Project-specific concerns belong in `policies.md`, where they can be tuned per project without inflating the core detector list.

### Why a sandbox interview and not just static analysis

Static analysis alone is cheap but misses the most damaging class of bugs: *the skill does things its description doesn't mention*. A skill might claim to be L2 (writes its own outputs) but actually edit shared state on certain paths. Only a live run reveals that. The cost of the sandbox interview is one Agent invocation per onboarding, which is small relative to the cost of a silent integration bug found weeks later.

The fallback to "paper interview" exists because some skills genuinely can't be exercised meaningfully in a sandbox. In those cases we degrade gracefully rather than fail.

## What's deliberately out of scope (and what would be next)

The v1 system focuses on the *initial* onboarding gate. The natural next iterations are:

- **30/60/90 review.** Periodically re-examine onboarded skills against their actual usage logs. Flag skills whose corrections-per-invocation rate climbed, or whose conflicts manifested in practice.
- **Performance Improvement Plan.** Before quarantining or removing a skill, propose specific patches and observe whether they help.
- **Job-description-first mode.** Onboard against an open *vacancy* — a declared need in the ecosystem — rather than against a pre-existing skill. This shifts onboarding from reactive to proactive.
- **Auto-detect hook.** Filesystem watcher for newly installed skills, populating a queue rather than auto-running onboarding.
- **Bulk re-onboarding.** A one-shot command to upgrade all `lazy_intake: true` cards to fully-vetted cards.
- **Cross-project policy sharing.** A shared `policies.md` template that can travel between projects in an organization, encoding common rules.

These are deferred not because they're hard — most of them are not — but because the v1 surface should prove the core loop works before we extend it. The discipline of the registry only pays off if people actually use it; the way to make people use it is to keep it small, clear, and immediately useful.

## Practical usage

Invoke onboarding manually:

```
/onboard <skill-name>
```

The assistant locates the skill's `SKILL.md`, runs the 8-step workflow, shows you the findings, asks for confirmation on any original-file patches, and writes the result to `.onboarding-registry/`.

Read the registry by hand any time:

- `cat .onboarding-registry/index.md` — sweep table of everything onboarded
- `cat .onboarding-registry/quarantine.md` — anything currently flagged as blocking
- `ls .onboarding-registry/reports/` — full history of onboarding runs

Read a specific skill's card:

- `cat .onboarding-registry/skills/<skill-name>.md`

Edit `policies.md` by hand to encode project rules; the next onboarding run will pick them up.

## License and contribution

This is a working system, not a finished product. The skill itself, the registry schema, and the detector rules are all designed to evolve as more onboarding runs surface edge cases. The most valuable contribution is reports from real onboardings — when a detector misses something or fires falsely, that's the signal the schema and rules need to change.
