# Conflict detection

How to run the six detectors during step 4 of onboarding. Each detector has: what it looks for, how to gather evidence, default severity, and how to write the finding into the report.

Severity rule of thumb:
- **block** — silent breakage or data loss is highly likely if onboarded as-is
- **warn** — real risk, but acceptable if the user knowingly proceeds
- **info** — observation worth recording, not a problem on its own

When a finding sits between two severities, prefer the lower one and explain your reasoning. Onboarding that cries wolf gets ignored.

## 1. Domain Usurpation

**What it is:** Two skills claim ownership of the same business domain. The new skill walks into territory another skill already covers, and neither defers to the other.

**How to detect:**
1. For each domain in the new skill's `domains` field, find existing cards in `.onboarding-registry/skills/` that share the domain or a parent/child of it.
2. Compare semantically, not literally — `content.linkedin` and `linkedin-posts` are the same. `market-intel` and `vacancy-intel` are sibling sub-domains of the same parent.
3. If overlap exists, examine each skill's claimed actions in the domain:
   - Do they do the **same thing** (write a LinkedIn post)? → high-severity conflict
   - Do they do **complementary things** (one writes, one critiques)? → low or no conflict
   - Is there an existing skill that already "owns" this and the new one duplicates it? → block-level

**Severity defaults:**
- New skill duplicates an existing skill's primary action in the same domain → **block**
- New skill overlaps but does something distinct → **warn**, propose `reporting_line` or `buddy` to the existing skill
- Overlap is theoretical only (shared parent domain, no action overlap) → **info**

**Recommendation pattern:** Suggest the new skill defer to the existing one via X-as-a-Service — call it rather than duplicate. For content/style overlaps, suggest a clear pipeline position so it's obvious which skill runs first.

## 2. Tool Collision

**What it is:** Two skills both have write access to the same file or directory, or one writes while another reads the same path concurrently. Last-write-wins eventually corrupts shared state.

**How to detect:**
1. Collect the `writes` field from every existing card and from the new skill's draft card.
2. Build pairs of (skill, path) for writes.
3. For each path the new skill writes: find existing skills that also write OR read the same path (or any ancestor).
4. Normalize paths — `outputs/linkedin/` and `outputs/linkedin` are the same; `outputs/linkedin/*.md` is contained in `outputs/linkedin/`.

**Severity defaults:**
- Two skills write to the **same exact file** (e.g., both edit `market-state/index.md`) → **block**
- Two skills write to the same directory but to clearly disjoint filename schemes (`A-*.md` vs `B-*.md`) → **info**
- One writes, another reads, with no synchronization → **warn**

**Recommendation pattern:** Namespace by filename scheme, route writes through a single skill (X-as-a-Service), or set an explicit pipeline order.

## 3. Trigger Overlap

**What it is:** The new skill's `description` activates on the same user phrases as an existing skill. The harness will pick one nondeterministically, which surprises the user.

**How to detect:**
1. Extract trigger phrases from the new skill's `description` (action verbs + objects, key nouns, slash commands).
2. For each existing card, do the same. Look for overlap.
3. Specifically check for slash-command collisions — two skills referencing the same `/<command>` is **block**.

**Severity defaults:**
- Same slash command → **block**
- Strong phrase overlap (the same user sentence would plausibly trigger either) → **warn**
- Domain-adjacent triggers that share some keywords but distinguishable by context → **info**

**Recommendation pattern:** Edit the new skill's `description` to narrow it (`Use ONLY for X. For Y, the user should call existing-skill instead.`). This is the most common case where you'll propose patching the original SKILL.md.

## 4. Output Path Collision

**What it is:** Two skills write to the same output directory with overlapping filename schemes, so their files mix or overwrite each other.

This is similar to Tool Collision but specific to user-facing outputs (the `outputs/` directory family) where ordering and ownership matter more.

**How to detect:**
1. From the new skill's `writes`, find paths under `outputs/`.
2. Match against existing skills' `writes` under the same prefixes.
3. Compare filename schemes (from examples or templates in the SKILL.md): `YYYY-MM-DD-{topic}.md` vs `JA-{N}.md` vs `{vacancy-id}.md`.

**Severity defaults:**
- Identical scheme, no namespacing → **warn** (block if files would deterministically overwrite)
- Different schemes in the same directory → **info**

**Recommendation pattern:** Add a sub-directory namespace (`outputs/linkedin/draft/` vs `outputs/linkedin/published/`) or a filename prefix.

## 5. Spaghetti Interactions

**What it is:** The new skill calls many other skills directly, especially in unstructured ways. This balloons token cost and breaks determinism — small changes in one skill ripple through the network unpredictably.

**How to detect:**
1. Count entries in the new skill's `calls` list.
2. For each called skill, check if a reverse call exists in **its** `calls` list — a cycle means deeper trouble.
3. Read the new skill's body and check how each call is described: is the input/output contract clear (`pass file path X, expect output at Y`), or is it free-form ("ask expert-voice to look at this")?

**Severity defaults:**
- Direct calls to 4+ other skills → **warn**
- Any cycle in the call graph → **block** (cycles break determinism and waste tokens)
- Free-form calls without a clear contract → **warn**
- 1-3 well-specified calls → **info**

**Recommendation pattern:** Replace direct calls with a single coordinator skill, or define the pipeline position explicitly (`pre-writer | writer | post-writer | finalizer`) so the order is implicit.

## 6. Authority Conflict

**What it is:** Two skills both claim "final say" over the same artifact. The user ends up with one's output, then another rewrites it, then a third — and nobody can answer "which version is authoritative?"

**How to detect:**
1. Look at each skill's body for words like "finalize", "the last step", "always run after", "should be the final pass".
2. Group by artifact type (a LinkedIn post, a CV, a market-state file).
3. If two or more skills claim the finalizer role for the same artifact, that's the conflict.

**Severity defaults:**
- Two finalizers, no pipeline order declared → **warn**
- Two finalizers in a domain where existing `policies.md` mandates a specific order → **block**
- One claims finalizer, another claims "reviewer/critique" → **info**

**Recommendation pattern:** Designate one as the finalizer and the other as a checker/reviewer. Add an explicit pipeline-position declaration to both cards. Consider proposing an entry in `policies.md` to lock it in.

## Project-specific detectors

If `.onboarding-registry/policies.md` exists, read it and apply any project-specific rules it declares. Common patterns:

- Domain ownership: certain domains are owned by named skills; new skills in those domains must declare a `reporting_line`.
- Forbidden patterns: e.g., "no skill may write to `.claude/settings.json` directly".
- Required fields: e.g., "all content writers must declare a `reporting_line`".

A finding from a policy rule should cite the policy by name in the report's Evidence section.
