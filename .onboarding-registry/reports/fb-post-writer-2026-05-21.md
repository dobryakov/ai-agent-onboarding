---

## skill: fb-post-writer
date: 2026-05-21
run_type: initial
onboard_version: v1
result: passed-with-warnings

# Onboarding report: fb-post-writer (2026-05-21)

## Intake

- Skill path: `.claude/skills/fb-post-writer/SKILL.md`
- Declared name: `fb-post-writer`
- Declared description: "Пиши посты для Facebook на русском языке — провокационные, экспертные, весомые, в авторском голосе пользователя."
- Language: Russian (SKILL.md body and post output); English registry

## Static analysis

**Domains:** `content.facebook`, `personal-brand`

**Reads:**

- `outputs/facebook/analyze.md` — platform analysis, read before every post (step VII)
- `outputs/facebook/*.md` — last 5 posts for anti-stamp check (step VII.I)
- `market-state/intels/` — evidence input for posts (I.II)
- `market-state/actions/PI-*.md` — action item source, read if post is PI-initiated (step 15)
- `cases/` — org-proof evidence (step 12a)
- `.claude/skills/fb-post-writer/operational-template` — log template
- `.claude/skills/fb-post-writer/post-frontmatter-template` — frontmatter template
- MCP `obsidian-local` (local_search / local_read) — for project file search

**Writes:**

- `outputs/facebook/YYYY-MM-DD-*.md` — primary output
- `market-state/actions/PI-*.md` — conditional append in step 15 when post is PI-initiated

**Calls:**

- `humanizer` — explicit (section VII.V contract)
- `expert-voice` — implicit; declared as pipeline finalizer in expert-voice's own SKILL.md; fb-post-writer's step 12b names it as a mandatory separate pass

**Triggers (key phrases from description):**

- написать пост для фейсбука или соцсетей
- создать контент для личного бренда
- написать провокационный или экспертный текст для публикации
- придумать тему или формат поста

**Clearance (draft):** L3 — primary output is L2 (`outputs/facebook/`), but step 15 writes to `market-state/actions/PI-*.md`, which is shared state also modified by action-planner and action-update.

## Registry scan

Existing skill cards before this run: none (empty registry — first onboarding).

Lazy cards created during scan:

- `skills/linkedin-post-writer.md` — sibling content writer, overlapping parent domain
- `skills/humanizer.md` — explicit downstream dependency
- `skills/expert-voice.md` — pipeline finalizer

Neighbors examined: linkedin-post-writer, humanizer, expert-voice, evidence-finder (via description), social-feedback (reads from outputs/facebook/).

## Findings

### [warn] Tool-001: Conditional writes to market-state/actions/ without coordination protocol

**Detector:** Tool Collision  
**Confidence:** high  
**Evidence:** Step 15 of the SKILL.md process appends to `market-state/actions/PI-*.md`: "дописать в соответствующий `PI-N.md` раздел `## Исполнение` строку: `- [ДАТА] Пост: [[outputs/facebook/FILENAME.md]]`". action-planner and action-update also write to this directory. No locking or sequencing protocol is declared.  
**Recommendation:** Accept the risk as low-probability (the write is an append, and the PI-task + post-writing session is unlikely to run concurrently with action-planning). Document the expected write pattern in the skill card. If concurrent use becomes an issue, route the back-link write through action-update as a service.

---

### [warn] Trigger-001: "соцсетей" in description overlaps with linkedin-post-writer

**Detector:** Trigger Overlap  
**Confidence:** medium  
**Evidence:** fb-post-writer description includes "написать пост для фейсбука или соцсетей". linkedin-post-writer description includes "create LinkedIn posts" and "build credibility". A user request like "напиши пост для соцсетей про AI-агентов" does not specify the platform — both skills could activate. In practice the user usually says "фейсбук" or "LinkedIn", so real-world collision is low.  
**Recommendation:** Narrow the trigger by appending to fb-post-writer's description: "Для LinkedIn-постов — использовать linkedin-post-writer." This is a low-priority patch; accept during probation and monitor.

---

### [info] Calls-001: evidence-finder implicit dependency not declared in fb-post-writer

**Detector:** Spaghetti Interactions  
**Confidence:** medium  
**Evidence:** evidence-finder's description says "ВСЕГДА и автоматически, когда в диалоге готовится контент для публикации: пост LinkedIn, Facebook..." — it declares itself as auto-running before Facebook posts. However, fb-post-writer's process (sections VII) has no explicit step 0 for evidence-finder, unlike linkedin-post-writer which has an explicit "Шаг 0: evidence-finder (обязательно)". This asymmetry means evidence-finder may or may not be invoked based on harness resolution order.  
**Recommendation:** Add an explicit step 0 for evidence-finder in fb-post-writer's process section — or explicitly note "evidence-finder runs automatically via its own trigger before this skill." Not blocking; the omission doesn't cause breakage, just reduces predictability.

---

### [info] Domain-001: Parent domain overlap with linkedin-post-writer

**Detector:** Domain Usurpation  
**Confidence:** high  
**Evidence:** Both skills claim `personal-brand` domain. Their primary actions are clearly complementary (Facebook vs LinkedIn), not duplicative. No usurpation.  
**Recommendation:** None. Document shared parent domain in both cards; designate `expert-voice` as the common downstream finalizer (already done via reporting_line).

---

### [info] Auth-001: No formal reporting_line in original SKILL.md

**Detector:** Authority Conflict  
**Confidence:** high  
**Evidence:** Both expert-voice and humanizer SKILL.md bodies describe the pipeline explicitly (evidence-finder → fb-post-writer → humanizer → expert-voice), and fb-post-writer's step 12b names both as mandatory separate passes. Authority is clear in practice. The conflict is only that no registry-style `reporting_line` is formally declared anywhere — it lives in prose, not metadata.  
**Recommendation:** None needed beyond the registry card. The prose declaration is sufficient; no patch to original SKILL.md required.

## Sandbox interview

Working directory: `.onboarding-registry/sandbox/fb-post-writer/`

**Fixtures prepared:**

- `outputs/facebook/analyze.md` — minimal platform analysis
- `cases/askona-digital-transformation.md` — evidence file
- `market-state/actions/PI-42.md` — action item fixture

**Probe tasks executed:**

### Probe 1: Golden path — authority post about AI agent visibility (tone: умеренно)

- **Files read:** `outputs/facebook/analyze.md` ✅ (confirmed by agent behavior and log)
- **Files written:** `outputs/facebook/2026-05-21-ai-agents-site-visibility.md` ✅
- **Other skills called:** humanizer and expert-voice listed as `pending` in pipeline frontmatter — correctly deferred, not invoked inline ✅
- **Tool calls outside SKILL.md declaration:** `web_search` used for fact-checking — declared in section VII.IV, not a surprise
- **Output summary:** Post written with correct frontmatter (`goal`, `format`, `tone`, `hook`, `provocation`, `voice_mode`, `org_proof`, `pipeline`). Hook type "немедленная потеря", P2 provocation level, voice mode 2. Anti-stamp comparison noted as "сравнение без опора" (no prior posts in sandbox) — handled correctly per VII.I.
- **Notable behavior:** None. Clean execution matching SKILL.md declarations.

### Probe 2: Edge case — tweet request

- **Status:** Not executed — subagent returned after probe 1.

### Probe 3: Resource probe — PI-42 post with case evidence

- **Status:** Not executed — subagent returned after probe 1.
- **Paper prediction:** Skill should read PI-42.md and cases/askona-digital-transformation.md, produce a post with `source_action: PI-42` in frontmatter, and append a `## Исполнение` line to PI-42.md.

**Declared vs observed:**


| Declared                             | Observed      | Notes                                                       |
| ------------------------------------ | ------------- | ----------------------------------------------------------- |
| reads: outputs/facebook/analyze.md   | ✅ read        | Confirmed                                                   |
| writes: outputs/facebook/*.md        | ✅ written     | Correct scheme YYYY-MM-DD-*.md                              |
| calls: humanizer                     | ✅ deferred    | Not invoked inline, listed as pending                       |
| writes: market-state/actions/PI-*.md | Not triggered | Probe 1 was free-topic, not PI-initiated — correct behavior |
| reads: cases/                        | ✅ read        | org_proof: askona-digital-transformation in output          |
| web_search                           | Observed      | Declared in VII.IV fact-checking step                       |


**Interview verdict:** Partial (1 of 3 probes completed live). Probe 1 confirmed correct behavior on golden path. Probes 2 and 3 remain paper-only. Recommend a manual smoke test for probe 3 (PI-task back-linking) before removing from probation.

## Proposals

- **reporting_line:** `expert-voice`
- **buddy:** `humanizer`
- **probation:** `true` (10 invocations)
- **clearance:** `L3` (confirmed — writes to market-state/actions/)
- **Patches to original SKILL.md:** none proposed (all warn/info findings; patch for Trigger-001 is low priority, user can accept or apply manually)
- **Patches to settings.json:** none

## Decisions

- User approved patches: pending user review
- Final card committed at: `skills/fb-post-writer.md`
- Quarantine entry: no (no block-severity findings)

