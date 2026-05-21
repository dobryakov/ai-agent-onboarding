---
name: fb-post-writer
onboarded_date: 2026-05-21
onboarded_by: onboard@v1
source: .claude/skills/fb-post-writer/SKILL.md
status: active
probation: true
probation_runs_remaining: 10
clearance: L3
lazy_intake: false
domains:
  - content.facebook
  - personal-brand
reads:
  - outputs/facebook/analyze.md
  - outputs/facebook/*.md
  - market-state/intels/
  - market-state/actions/PI-*.md
  - cases/
  - .claude/skills/fb-post-writer/operational-template
  - .claude/skills/fb-post-writer/post-frontmatter-template
writes:
  - outputs/facebook/*.md
  - market-state/actions/PI-*.md
calls:
  - humanizer
triggers:
  - написать пост для фейсбука
  - написать пост для соцсетей
  - создать контент для личного бренда
  - написать провокационный или экспертный текст для публикации
  - придумать тему или формат поста
reporting_line: expert-voice
buddy: humanizer
last_report: reports/fb-post-writer-2026-05-21.md
---

# fb-post-writer

## Summary
Writes Facebook posts in Russian — provocative in form, expert in substance, implicitly selling the author as a domain authority. Implements four voice modes and a 15-step process including analyze.md consultation, voice selection, hook provocation scaling (P1/P2/P3), fact-checking (with web_search), identity masking of third parties, anti-stamp comparison, humanizer handoff contract, and optional PI-task back-linking. Clearance is L3: step 15 writes back to `market-state/actions/PI-*.md` when a post is initiated from an action item, touching shared state that action-planner and action-update also modify.

## Notes
- **L3 clearance justified by step 15**: The write to `market-state/actions/` is conditional (only when the post originates from a PI task) and is an append (adds a `## Исполнение` line). Still touches shared state — L3 applies.
- **Trigger-001 (warn)**: The description phrase "написать пост для соцсетей" is broad enough to overlap with linkedin-post-writer for generic "social post" requests. In practice, the platform context usually disambiguates, but ambiguous requests may activate both.
- **Tool-001 (warn)**: Writes to `market-state/actions/PI-*.md` without a coordination protocol. action-planner and action-update also write to this directory. Risk: concurrent modifications during an action-planning session could clobber the fb-post-writer append or vice versa.
- **Calls-001 (info)**: evidence-finder declares it runs automatically before Facebook posts, but fb-post-writer's SKILL.md does not have an explicit step 0 for evidence-finder (unlike linkedin-post-writer, which does). This asymmetry means evidence-finder may or may not be invoked depending on how the harness resolves skill precedence.
- **Sandbox probe 1 confirmed**: skill correctly reads analyze.md, writes output with full frontmatter, defers humanizer/expert-voice to separate invocations, uses web_search for fact-checking. No undeclared writes observed.
- **Probation**: set to true (10 runs). Watch for PI-task back-links landing correctly and for trigger ambiguity with linkedin-post-writer.

## Findings history
- 2026-05-21 — initial onboarding — see [report](../reports/fb-post-writer-2026-05-21.md)
