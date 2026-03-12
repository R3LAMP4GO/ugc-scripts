---
name: script
description: Generate a UGC script from a client brief. Usage: /script <platform> <client-name>
---

Generate a FaceTime-energy UGC script.

**Platform:** $0
**Client:** $1

## Process

1. **Load context:**
   - Read `clients/$1.md` — if missing, tell user to run `/brief $1` first
   - Read `examples/winning-scripts.md` for tone calibration
   - Check `rules/platform-specs.md` for $0 constraints (duration, word count)

2. **Pick framework:**
   - Default: Hook → Problem → Solution → CTA
   - If pain point is strong: use PAS (Problem → Agitate → Solution)
   - If story-heavy: use Story Arc (Situation → Conflict → Resolution)

3. **Generate hooks:**
   - Create 3 hook variations using different hook types from `rules/script-frameworks.md`
   - Each hook: max 10 words, mid-thought energy
   - Label each with hook type

4. **Write full script** using the best hook:
   - Apply ALL rules from CLAUDE.md (voice DNA, anti-patterns, salesy test)
   - Enforce `rules/banned-words.md` — zero violations
   - Enforce `rules/humanization.md` — FaceTime energy mandatory
   - Hit word count target from `rules/platform-specs.md`
   - Include at least 3 specific details (prices, times, names, numbers)
   - Include skepticism-to-belief arc
   - CTA = friend advice, never sales pitch

5. **Self-check before output:**
   - Scan entire script for any word in `rules/banned-words.md` — if found, rewrite that line
   - Run the Salesy Test from CLAUDE.md — if any line fails, rewrite it
   - Verify word count is within platform target
   - Read it aloud mentally — does it sound like FaceTime or a press release?

6. **Output format:**

```
## HOOKS
1. [hook type]: "hook text"
2. [hook type]: "hook text"
3. [hook type]: "hook text"

## FULL SCRIPT (using hook #X)

[HOOK]
script text here

[PROBLEM]
script text here

[SOLUTION]
script text here

[CTA]
script text here

## METADATA
- Platform: $0
- Word count: X
- Est. duration: Xs
- Hook type: X
- Framework: X
- Client: $1
```

7. Ask: "Want me to rework any hook, adjust the tone, or generate for another platform?"
