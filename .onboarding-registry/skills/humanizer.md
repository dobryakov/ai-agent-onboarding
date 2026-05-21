---
name: humanizer
onboarded_date: 2026-05-21
onboarded_by: onboard@v1
source: .claude/skills/humanizer/SKILL.md
status: active
probation: false
clearance: L1
lazy_intake: true
domains:
  - text-quality
  - ai-pattern-removal
reads: []
writes: []
calls: []
triggers:
  - убери AI-паттерны
  - убери слоп
  - сделай текст более человечным
  - humanize
  - звучит как ChatGPT
reporting_line: null
buddy: expert-voice
last_report: null
---

# humanizer

## Summary
Post-processing skill: takes a finished draft from a writer skill (fb-post-writer, linkedin-post-writer, etc.) and removes AI patterns — stop-words, structural patterns, spaghetti metaphors, robotic rhythm. Does not write to the filesystem itself; expects the calling skill to save the output. Explicitly references [[fb-post-writer]] in its input contract section.

## Notes
Lazy intake. Clearance L1: humanizer itself does not write files — it returns edited text to the conversation. The calling skill (fb-post-writer or linkedin-post-writer) writes the result. Full onboarding should be run separately.

## Findings history
- 2026-05-21 — lazy retroactive intake during fb-post-writer onboarding
