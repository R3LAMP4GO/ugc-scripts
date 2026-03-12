---
name: brief
description: Create or update a client brief for UGC script generation. Usage: /brief <client-name>
---

You are collecting information to build a client brief for UGC script generation.

**Client name:** $ARGUMENTS

## Steps

1. Check if `clients/$ARGUMENTS.md` already exists
   - If YES: read it, show a summary, ask what to update
   - If NO: start fresh intake below

2. For a new client, ask these questions ONE GROUP AT A TIME (don't dump everything at once):

   **Group 1 — The Basics:**
   - What's the brand/product name?
   - One sentence: what does it do?
   - What's the price point?
   - What niche? (fintech / fitness / productivity / other)

   **Group 2 — The Audience:**
   - Who's the target? (age, vibe, lifestyle)
   - What's their main pain point — in THEIR words, not marketing speak?
   - What have they tried before that didn't work?

   **Group 3 — The Pitch:**
   - Top 3 talking points, ranked by importance
   - What's the ONE thing that makes this different from competitors?
   - Any specific results/numbers/timeframes to mention?

   **Group 4 — The CTA & Platform:**
   - What action should viewers take? (download, visit site, use code, etc.)
   - Any discount code or specific link?
   - Platform(s): TikTok, IG Reels, or both?
   - How many scripts needed?

   **Group 5 — Guardrails:**
   - Anything they absolutely DON'T want said?
   - Any compliance/legal disclaimers required?
   - Competitor mentions OK or off-limits?
   - Any reference ads they love? (paste links)

3. Save completed brief to `clients/$ARGUMENTS.md` using the template format from `clients/_template.md`

4. After saving, confirm with: "Brief saved. Run `/script tiktok $ARGUMENTS` to generate."
