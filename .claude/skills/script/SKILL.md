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
   - Read `rules/storytelling.md` for story arc requirements
   - Check `rules/platform-specs.md` for $0 constraints (duration, word count)

2. **Story foundation (do this BEFORE picking framework or writing anything):**
   Using the client brief, answer these questions internally. Do NOT output them — they shape the script silently.

   **Awareness level (determine FIRST):**
   - **Problem Unaware** — Viewer doesn't know they have a problem. They've normalized the pain. DEFAULT TO THIS unless brief says otherwise.
   - **Problem Aware** — Viewer knows something's wrong but doesn't know the fix.
   - **Solution Aware** — Viewer knows solutions exist, hasn't picked one.
   - **Product Aware** — Viewer knows this product, hasn't tried it.

   **Hidden benefit:**
   - **Obvious benefit:** What the product does. (one sentence)
   - **Hidden benefit:** How life FEELS after — the thing they'll stop doing that they currently think is normal. (one sentence)
   - The hidden benefit MUST be the emotional core of the script. The obvious benefit can appear in the solution section but should never drive the story.

   **Character & arc:**
   - **Who am I?** One sentence. Identity, not demographics. ("I'm someone who thinks lying awake running through tasks is just what running a business feels like.")
   - **What do I want?** One sentence. The life outcome, NOT the product. ("I want to stop feeling behind before my day starts.") NOTE: For problem-unaware scripts, the character DOESN'T KNOW what they want yet — they've never experienced the alternative. Frame as what they'll discover, not what they're seeking.
   - **What's stopping me?** One sentence. The REAL blocker. For problem-unaware: "I don't even know this is a problem — I've accepted it as normal."
   - **What's the epiphany?** One sentence. Must be an IDENTITY REFRAME — changes how the character sees themselves, not just what they do. "I'm not bad with money, I just couldn't see it." NOT "I needed a better budgeting app."
   - **What's the resistance?** Pick one: dismissal, ego, fatigue, reluctance, OR normalization (for problem-unaware — "this is just how it is"). Normalization is the strongest form of resistance because the viewer IS the resistance.
   - **What's the tension loop?** What unexplained or incomplete thing can the hook introduce that the viewer needs resolved?

   If any answer is vague, sharpen it before proceeding. Every answer must be specific to THIS client's product and audience.

3. **Pick framework:**
   - Default: Hook → Problem → Solution → CTA
   - If pain point is strong: use PAS (Problem → Agitate → Solution)
   - If story-heavy: use Story Arc (Situation → Conflict → Resolution)

4. **Generate hooks:**
   - Create 3 hook variations using different hook types from `rules/script-frameworks.md`
   - Each hook: max 10 words, mid-thought energy
   - At least 1 hook must contain a tension loop (something unexplained that resolves later)
   - Label each with hook type

5. **Write full script** using the best hook:
   - **Story layer first:** Map the Epiphany Bridge beats onto the framework sections:
     - Hook/Problem = backstory + desire + wall
     - Transition = the epiphany moment (the realization, NOT the product discovery)
     - Solution = the vehicle (product enters AFTER the epiphany)
     - CTA = the result, understated, mid-story energy

   - **Awareness-level writing rules:**
     - **Problem Unaware (default):** Use the Mirror Scene technique. Problem section paints the viewer's "normal" using second person ("you know that thing where..."). Include the false belief ("this is just what [X] feels like"). Then crack it with the identity reframe. Do NOT name competitor products — the viewer doesn't think they need a solution, so comparisons mean nothing. Show the hidden benefit as the result, not the obvious benefit.
     - **Problem Aware:** First person. Show the struggle, then the discovery. Can name the problem directly.
     - **Solution Aware:** Can reference competitors or alternatives tried. "I'd used X, Y, Z..." The epiphany is about WHY this one is different.
     - **Product Aware:** Overcome the final objection. "I kept seeing this everywhere and finally tried it..."

   - **Scene enforcement:** Every problem beat must be a scene (WHERE + WHEN + WHAT), never a statement. "I was stressed" → rewrite. "I'm in my car at 11pm because I forgot the invoice" → pass.
   - **Resistance beat:** Include the resistance moment from step 2. For problem-unaware scripts, normalization IS the resistance — "this is just how it is."
   - **Hidden benefit enforcement:** The result section must express the hidden benefit as a behavioral change or feeling. NEVER describe what the product does — describe what the character STOPPED doing or STARTED feeling. "I stopped lying in bed running through lists" NOT "it organized my tasks."
   - **Identity reframe enforcement:** The epiphany must change how the character sees themselves. "That's not busy. That's no system." NOT "I needed a better tool."
   - **Show don't tell:** Read every line. If any line DESCRIBES a feature, rewrite it as a behavior or feeling the viewer can picture.
   - **Transformation contrast:** Problem must be MORE vivid/specific than the result. Vivid problem + understated result = earned. Vague problem + big result = infomercial.
   - Apply ALL rules from CLAUDE.md (voice DNA, anti-patterns)
   - Enforce `rules/banned-words.md` — zero violations
   - Enforce `rules/humanization.md` — FaceTime energy mandatory
   - Hit word count target from `rules/platform-specs.md`
   - Include at least 3 specific details (prices, times, names, numbers)
   - CTA = friend advice, never sales pitch
   - End mid-story — cut while energy is rising. No summary. No neat wrap-up.

6. **Self-check before output (ALL must pass or rewrite):**

   **Banned Word Scan:**
   - Scan entire script for any word in `rules/banned-words.md` — if found, rewrite that line

   **Salesy Test:**
   1. Would someone say this on FaceTime? If no → rewrite
   2. Any line sound like a press release? If yes → delete
   3. CTA = friend advice? "You should try it" = pass. "Shop now!" = fail
   4. 3+ specific details present? If no → add
   5. Skepticism before endorsement? If no → add

   **Scene Test:**
   1. Epiphany present? A realization moment BEFORE the product enters? If no → add
   2. Identity reframe? Does the epiphany change self-perception, not just behavior? "I needed a better tool" = fail. "That's not busy. That's no system." = pass. If surface-only → deepen
   3. Every problem beat is a scene (WHERE + WHEN + WHAT)? Any bare statement → rewrite as scene
   4. Tension loop in hook or first problem line? If nothing feels incomplete → rewrite hook
   5. Resistance shown? Character didn't want the product OR (problem-unaware) normalized the problem as "just how it is"? If neither → add
   6. One want, one obstacle — statable in one sentence each? If not → simplify
   7. Ends mid-story? If it wraps up neatly → cut last line
   8. Transformation earned? Problem more vivid than result? If result > problem → dial back result or sharpen problem
   9. Hidden benefit present? Result expressed as behavioral change or feeling, NOT a feature? "It organized my tasks" = fail. "I stopped lying in bed running through lists" = pass. If feature-result → rewrite as behavior
   10. Show don't tell? Any line DESCRIBING what the product does instead of SHOWING how life changed? If describing → rewrite as behavior or feeling

   **Platform Check:**
   - Word count within target from `rules/platform-specs.md`
   - Read aloud mentally — FaceTime or press release?

7. **Output format:**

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
- Awareness level: unaware / problem-aware / solution-aware / product-aware
- Hidden benefit: one-line — the feeling or behavior change, not the feature
- Epiphany: one-line — must be an identity reframe
- Resistance type: dismissal / ego / fatigue / reluctance / normalization
- Tension loop: one-line summary of the open question
```

8. Ask: "Want me to rework any hook, adjust the tone, or generate for another platform?"
