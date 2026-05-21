---
name: linkedin-post-writer
onboarded_date: 2026-05-21
onboarded_by: onboard@v1
source: .claude/skills/linkedin-post-writer/SKILL.md
status: active
probation: false
clearance: L3
lazy_intake: true
domains:
  - content.linkedin
  - personal-brand
reads:
  - outputs/linkedin/analyze.md
  - outputs/linkedin/*.md
  - cases/
  - market-state/intels/
  - market-state/actions/PI-*.md
  - segments/
  - decision-makers/
  - models/
  - products/
writes:
  - outputs/linkedin/*.md
  - market-state/actions/PI-*.md
calls:
  - evidence-finder
  - humanizer
  - expert-voice
triggers:
  - написать пост для linkedin
  - create linkedin posts
  - build credibility with CTOs
  - write a social post
reporting_line: expert-voice
buddy: humanizer
last_report: null
---

# linkedin-post-writer

## Summary
Writes LinkedIn posts (EN and RU) positioning Grigoriy Dobryakov as an AI-Driven Head of Engineering. Knows LinkedIn algorithm mechanics, four-axis targeting (segment + decision-maker + maturity + product), and a declared pipeline: evidence-finder → write → humanizer → expert-voice. Like fb-post-writer, writes back to market-state/actions/PI-*.md for action-item traceability — making it L3.

## Notes
Lazy intake — static analysis only, no sandbox interview. Clearance assigned L3 due to writes to market-state/actions/. Pipeline declared explicitly in the SKILL.md body. Full onboarding should be run separately.

## Findings history
- 2026-05-21 — lazy retroactive intake during fb-post-writer onboarding
