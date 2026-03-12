---
name: hooks
description: Generate scroll-stopping hook variations for A/B testing. Usage: /hooks <client-name> [angle]
---

Generate hook variations for A/B testing.

**Client:** $0
**Angle (optional):** $1

## Process

1. Read `clients/$0.md` for brand context, talking points, audience pain points
2. If angle "$1" provided, focus all hooks on that specific angle (e.g., "price", "time-saved", "frustration", "results", "comparison")
3. If no angle, generate hooks across multiple angles

4. **Generate 8-10 hooks** covering these types:
   - **Mid-thought entry**: "Okay so I've been using this for like a month and..."
   - **Frustration**: "I'm so done with [specific problem]"
   - **Skeptic convert**: "I really didn't think this would work but..."
   - **Specific flex**: "I [specific result] in [specific timeframe]"
   - **Insider tip**: "Nobody talks about this but..."
   - **Relatable moment**: "You know when you [specific scenario]?"
   - **Contradiction**: "I stopped [old way] and things actually got better"
   - **Before/after**: "[Timeframe] ago I was [problem]. Now..."

5. **Rules per hook:**
   - Max 2 sentences
   - Max 12 words per sentence
   - Must pass banned-words check
   - Must sound like mid-conversation, not an opening line
   - Specific > vague (numbers, names, scenarios)

6. **Output format:**

| # | Type | Hook | Words |
|---|------|------|-------|
| 1 | mid-thought | "..." | X |
| 2 | frustration | "..." | X |
| ... | ... | ... | ... |

7. After output: "Pick your top 3 and I'll build full scripts around them. Or give me a specific angle to explore."
