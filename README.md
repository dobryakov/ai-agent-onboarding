# AI Agent Onboarding

> HR, security, and compliance — for your AI skills.

Русская версия: [README.ru.md](README.ru.md)

As you add skills to a project, everything still looks fine at first. Then you find two skills writing the same file, both firing on the same chat phrase, and a fresh `SKILL.md` duplicating a domain that's been in `.claude/skills/` for months. Logs stay clean, CI stays green. A couple of weeks later the agent does something odd, and you can't tell which skill turned it on.

```
/onboard <skill-name>
```

Entry check: eight steps, a card in `.onboarding-registry/`, and a conflict list before the new skill starts stepping on the rest.

---

## What it catches

Six detectors, three severity levels — the integration failures that pile up once you're running a real skill stack.

| Detector | Catches |
|---|---|
| **Domain Usurpation** | Two skills claim the same business domain |
| **Tool Collision** | Two skills write the same file, or write/read collide |
| **Trigger Overlap** | Two `description`s activate on the same user phrase |
| **Output Path Collision** | Same directory, overlapping filename schemes |
| **Spaghetti Interactions** | Direct calls to many peers, cycles in the call graph |
| **Authority Conflict** | Two skills both claim final say over the same artifact |

Findings use `block` / `warn` / `info`. Three levels is enough.

---

## How it works

```
1. Intake         → locate and parse the new SKILL.md
2. Static analysis → extract domains, reads, writes, calls, triggers
3. Registry scan   → find neighbors (lazy retroactive intake fills gaps)
4. Conflict detection → run six detectors, tag severity
5. Sandbox interview  → run the skill on probe prompts, compare declared vs observed
6. Proposal       → draft reporting_line, buddy, probation, clearance, patches
7. Confirmation   → user reviews diffs before any original file is touched
8. Commit         → card + report + index update + quarantine if blocking
```

Step 5 is where declarations get tested. `SKILL.md` says one thing; probe prompts show what the skill actually does.

---

## Clearance tiers

Probation length tracks how much damage the skill can do.

```
L1  read-only            probation: 5 invocations
L2  writes own outputs   probation: 10
L3  edits shared state   probation: 20    must declare reporting_line
L4  modifies harness     probation: 30    findings escalate one severity step
```

Declared tier first, then the sandbox can bump it (e.g. L2 → L3) if observed behavior touches shared state that wasn't declared.

---

## Anatomy

```
.claude/skills/onboard/
├── SKILL.md
└── references/
    ├── registry-schema.md
    ├── conflict-detection.md
    ├── clearance-tiers.md
    └── sandbox-interview.md

.onboarding-registry/                  ← single source of truth
├── index.md                           ← generated sweep table
├── policies.md                        ← hand-written project rules (optional)
├── quarantine.md                      ← blocking findings
├── skills/<name>.md                   ← one card per skill
├── reports/<name>-YYYY-MM-DD.md       ← append-only audit trail
├── archive/<name>.md                  ← exit records, with reasons
└── sandbox/<name>/                    ← scratch for the interview agent
```

Registry lives at project root, outside `.claude/`. Skills arrive from vendors, git, ZIPs. The registry describes them; it isn't bundled into the harness.

---

## Design stance

**Advisory only.** Records conflicts and recommends fixes. No runtime kill switch — by design. A wrong hard `block` is painful to unwind; `warn` you can override. Enforcement means you editing `SKILL.md` or `settings.json` on purpose.

**Vendor files stay as-is.** Metadata goes in the registry card, not their frontmatter, so the next upstream update doesn't wipe your notes.

**Registry in English; chat in whatever you use.** Cards and reports stay readable across teammates and sessions.

**Retroactive intake, no flag day.** Neighbors get carded when you onboard someone new. You don't need a one-shot "onboard all 40 skills" weekend.

**Three severities, six detectors.** Finer granularity hasn't helped in practice.

See [DESCRIPTION.md](DESCRIPTION.md) for the full rationale: decisions, deferrals, and what's next.

---

## Usage

```bash
/onboard <skill-name>                          # run the gate
cat .onboarding-registry/index.md              # what's onboarded
cat .onboarding-registry/quarantine.md         # what's blocking
cat .onboarding-registry/skills/<name>.md      # one skill's card
```

Add `.onboarding-registry/policies.md` when you have project rules the detectors should respect. The file isn't shipped; create it if you need it. The next run picks it up.

---

## Roadmap

- 30/60/90 reviews against usage logs
- Performance Improvement Plan before quarantine
- Job-description-first mode (match the gap in your stack, not just "we installed a skill")
- Auto-detect hook for newly installed skill files
- Bulk upgrade for `lazy_intake: true` cards

More skills in a project acts like headcount on a team. Teams need HR.
