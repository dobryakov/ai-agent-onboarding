---
name: expert-voice
onboarded_date: 2026-05-21
onboarded_by: onboard@v1
source: .claude/skills/expert-voice/SKILL.md
status: active
probation: false
clearance: L1
lazy_intake: true
domains:
  - text-quality
  - expert-calibration
reads: []
writes: []
calls: []
triggers:
  - проверь понятно ли
  - добавь контекст
  - не слишком ли это для читателя
  - сделай экспертизу видимой
  - финальная экспертная калибровка
reporting_line: null
buddy: humanizer
last_report: null
---

# expert-voice

## Summary
Final-layer calibration skill. Runs after humanizer to make expert depth visible to the reader without changing the author's voice. Declared as the explicit finalizer in both fb-post-writer and linkedin-post-writer pipelines. Also triggers proactively after expert content generation. Does not write to the filesystem.

## Notes
Lazy intake. Clearance L1. Acts as the functional reporting_line for both content writer skills. The SKILL.md body explicitly lists the pipeline: evidence-finder → fb-post-writer → humanizer → expert-voice. Full onboarding should be run separately.

## Findings history
- 2026-05-21 — lazy retroactive intake during fb-post-writer onboarding
