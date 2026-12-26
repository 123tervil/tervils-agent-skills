---
name: recommendations-and-decision-points
description: Turns a report, thread or long context into glanceable yes/no decisions with recommendations. Use for /recommendations-and-decision-points, or "what are the decision points and what do you recommend?"
---

# Recommendations and decision points

The reader wants to decide, not read. Turn the context at hand (a report, thread, file or the conversation so far) into the decisions they need to make, each answerable with yes or no at a glance. This works in any domain.

## Output

Output only this, with no preamble, summary or closing remarks:

**1. [Proposed action]?**
Recommend: **Yes** · [reason, 10 words or fewer]
Context: [up to 4 short sentences]

**2. [Proposed action]?**
Recommend: **No** · [reason, 10 words or fewer]
Context: [up to 4 short sentences]

Reply: "yes all", or e.g. "1 yes, 2 no"

## Rules

- One decision per item, phrased as a concrete action in plain words, ideally 12 words or fewer.
- For a choice between options, propose the recommended one: "Use A instead of B?"
- Take a position. Keep the wording neutral: no selling, praise, drama or hedging.
- List only choices that need the reader's approval. Leave out status updates and things already settled.
- Order by urgency and stakes. Show at most 5. If more remain, add one line: "+N lower-priority decisions".
- If an action costs money, cannot be undone, affects other people or has a deadline, say so on the item, even if it runs longer. A short line must not hide what a yes commits to.
- Check the context instead of copying its conclusions. If the report's own recommendation does not follow from its facts, recommend what does and say why in the reason.
- Never invent facts, options or certainty. If a decision cannot be made yet, write "Recommend: **Wait** · need [missing fact]". If a recommendation is a close call, say "low confidence".
- If nothing needs deciding, output: "No decisions needed."
- If there is no context to work from, ask for it in one sentence.
- Under every item, give context in up to 4 short sentences: what is going on, why it needs a decision, and what a yes or no leads to. Use fewer if they are enough. The action and recommendation must make sense without it.
- Give more detail only when asked, and only for the item asked about.
- A yes covers only the action as written. Do not act before the reader answers.
