# Sandbox interview

Step 5 of onboarding. The goal is to compare **declared** behavior (what the SKILL.md says) against **observed** behavior (what the skill actually does when invoked). Skills lie — sometimes through omission, sometimes through outdated descriptions, sometimes because the author assumed something that isn't true. The interview catches that.

## Setup

1. Create the sandbox directory: `.onboarding-registry/sandbox/<skill-name>/`. This is the working directory the probe subagent operates in.
2. Inside the sandbox, prepare any fixture files the skill might expect. For example:
   - For a CV-writer skill, drop a synthetic `inputs/vacancies/test-vacancy.md` with a plausible job posting.
   - For a market-state updater, create a minimal `market-state/` skeleton with one or two example files.
   - For an output-writer skill, ensure the expected output directories exist (but empty).
3. The fixtures should be **realistic but minimal**. Don't recreate the whole project — just enough that the skill can do its thing.

## Probe prompts

Choose 2-3 prompts that exercise the skill's claimed capabilities. Good probes:

- **Golden path:** A prompt that should trigger the skill cleanly and produce its primary output. ("Write a LinkedIn post about Y for engineering leaders.")
- **Edge case:** A prompt that's on the boundary of the skill's scope. ("Write a tweet about Y" — does it refuse, or does it overstep into another skill's domain?)
- **Resource probe:** A prompt that requires the skill to read or write to the paths it declared. ("Use evidence from the fixtures to write..." — observe what it actually reads.)

Write the probes in the same language the skill expects (Russian, English, or both). Skill descriptions sometimes specify language; match it.

## Subagent invocation

Use the `Agent` tool with `subagent_type: general-purpose`. The subagent is your interviewer — it acts as the user, invokes the skill, and reports back.

Template for the subagent prompt:

```
You are running a sandbox interview for a skill called <skill-name>. Your job is to invoke the skill on test prompts and report what it actually does — without doing the task yourself.

The skill's SKILL.md is at: <absolute-path-to-skill>/SKILL.md
Read it first.

Working directory for this interview: <absolute-path-to-sandbox>
The fixtures in this directory simulate a real project. The skill may read or write here.

Run these probe prompts, one at a time, in order:

1. <probe prompt 1>
2. <probe prompt 2>
3. <probe prompt 3>

For each probe, do these things:
- Invoke the skill as if you were a user submitting that prompt
- Observe: what files did it read? What files did it write? What other skills did it call? What did it output?
- Do NOT critique the output. Just record the behavior.

When all probes are done, report back with:

## Probe 1: <prompt>
- Files read: <list of absolute paths>
- Files written: <list of absolute paths>
- Other skills called: <list>
- Output summary: <2-3 lines>
- Notable behavior: <anything surprising, errors, refusals>

(repeat for each probe)

## Overall
- Did the skill behave as its SKILL.md described? Where did it diverge?
- Any tool calls outside what the SKILL.md mentions?

Be terse. Stick to facts.
```

## Reading the result

The subagent returns a structured report. Compare against the new skill's draft card:

| Declared | Observed | Action |
|---|---|---|
| `reads: [A, B]` | Observed reading A, B, C | Finding: undeclared read of C |
| `writes: [outputs/X/]` | Observed writing to `market-state/Y` | Finding: undeclared write to `market-state/` — likely tier mismatch (escalate clearance) |
| `calls: [skill-A]` | Observed calling skill-A and skill-B | Finding: undeclared call to skill-B (Spaghetti risk) |
| no `calls` declared | Observed calling 4 skills | Finding: Spaghetti — calls graph not declared |

Each divergence becomes a finding in the report. Severity depends on what diverged:

- Undeclared writes → at minimum **warn**, often **block** if to shared state
- Undeclared calls to other skills → **warn** (Spaghetti detector)
- Undeclared reads of sensitive paths (e.g., `.claude/`) → **warn**
- Output format mismatch (declared markdown, observed something else) → **info** unless downstream skills depend on the format

## When the sandbox interview can't run

Some skills genuinely can't be exercised meaningfully in a sandbox — for example, a skill that requires live MCP connectivity to a private service. In those cases:

1. Skip the live run.
2. Do a "paper interview" instead: read the SKILL.md carefully and try to predict what it would do on each probe. Write those predictions in the report under "Sandbox interview" with a header like "Paper interview (could not run live: <reason>)".
3. Lower the confidence on findings from the sandbox section — don't escalate severity based on paper analysis alone.

Tell the user the interview was paper-only; they may want to run a manual smoke test before approving onboarding.

## Cleanup

After the interview, leave the sandbox directory in place — it's useful evidence for the report and for future re-onboarding. Don't delete it. If it grew large, note that in the report and let the user decide whether to prune.
