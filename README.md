# Tervil's Agent Skills

Personal library of reusable AI agent skills, instructions, and permissively licensed third-party skills.

## Install

Install all skills using the [Skills CLI](https://skills.sh/):

```bash
npx skills add 123tervil/tervils-agent-skills
```

Install an individual skill:

```bash
npx skills add 123tervil/tervils-agent-skills@call-me-out
```

---

## Original Skills (`skills/`)

| Skill | Purpose |
| :--- | :--- |
| [`call-me-out`](./skills/call-me-out/SKILL.md) | Non-sycophantic critique that identifies factual errors, logical flaws, contradictions, mistaken assumptions, and mediocrity, and structures multi-decision choices into decision points and recommendations. |
| [`cherry-pick-google-task`](./skills/cherry-pick-google-task/SKILL.md) | Reads all open Google Tasks, picks the highest-confidence task the agent can finish with minimal input plus four runners-up, and starts only after approval. |
| [`decision-points-and-recommendations`](./skills/decision-points-and-recommendations/SKILL.md) | Turns a report, thread, or long context into up to 5 glanceable yes/no decisions with short recommendations and concise context. |
| [`kill-the-purple-prose`](./skills/kill-the-purple-prose/SKILL.md) | Plain-style editor that strips ornate, melodramatic, adjective/adverb-bloated, and thesaurus-heavy writing ("purple prose") down to concrete, direct prose without losing precision. |
| [`scan-personal-messages`](./skills/scan-personal-messages/SKILL.md) | Read-only triage of iMessage and WhatsApp (DMs and group chats) for unread/unreplied threads, pulling 10+ messages of context, matching your texting voice from sent messages, and returning decision points, recommendations, and draft replies. |
| [`teach-the-agent`](./skills/teach-the-agent/SKILL.md) | Role-reversal learning inspired by the (Feynman/protégé) method: brief foundational primer first, then the user spends ~80% of the session teaching the topic back while the agent probes as a sharp student. |

> **Note on always-on vs. on-demand behavior:** Skills are loaded on demand when triggered by context or explicit invocation. If you want a skill like `call-me-out` enforced on every turn, paste its body into your global system instructions (`GEMINI.md`, `AGENTS.md`, or custom instructions).

---

## Third-Party Skills (`skills/`)

All third-party skills below are copied unmodified under permissive or attribution-compatible upstream licenses (`MIT`, `Apache-2.0`, `CC-BY-4.0`). Each directory includes its verbatim upstream `LICENSE` file and an `ATTRIBUTION.md` linking back to the original author and source.

| Skill | Upstream Source | Author / Maintainer | License | Attribution |
| :--- | :--- | :--- | :--- | :--- |
| [`31-analyze-think-150`](./skills/31-analyze-think-150/SKILL.md) | [majiayu000/claude-skill-registry](https://github.com/majiayu000/claude-skill-registry) | [majiayu000](https://github.com/majiayu000) | `MIT` | [ATTRIBUTION](./skills/31-analyze-think-150/ATTRIBUTION.md) |
| [`anti-deception`](./skills/anti-deception/SKILL.md) | [ejentum/ejentum-mcp](https://github.com/ejentum/ejentum-mcp) | [Ejentum](https://github.com/ejentum) | `MIT` | [ATTRIBUTION](./skills/anti-deception/ATTRIBUTION.md) |
| [`asb-rude-qa`](./skills/asb-rude-qa/SKILL.md) | [asmartbear/asb-skills](https://github.com/asmartbear/asb-skills) | [Jason Cohen / A Smart Bear](https://github.com/asmartbear) | `CC-BY-4.0` | [ATTRIBUTION](./skills/asb-rude-qa/ATTRIBUTION.md) |
| [`assumption-challenger`](./skills/assumption-challenger/SKILL.md) | [alirezarezvani/claude-cto-team](https://github.com/alirezarezvani/claude-cto-team) | [Alireza Rezvani](https://github.com/alirezarezvani) | `MIT` | [ATTRIBUTION](./skills/assumption-challenger/ATTRIBUTION.md) |
| [`concentrate-forces`](./skills/concentrate-forces/SKILL.md) | [HughYau/qiushi-skill](https://github.com/HughYau/qiushi-skill) | [HughYau](https://github.com/HughYau) | `MIT` | [ATTRIBUTION](./skills/concentrate-forces/ATTRIBUTION.md) |
| [`consciousness-council`](./skills/consciousness-council/SKILL.md) | [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) | [AHK Strategies](https://github.com/ashrafkahoush-ux) / [K-Dense-AI](https://github.com/K-Dense-AI) | `MIT` | [ATTRIBUTION](./skills/consciousness-council/ATTRIBUTION.md) |
| [`contradiction-analysis`](./skills/contradiction-analysis/SKILL.md) | [HughYau/qiushi-skill](https://github.com/HughYau/qiushi-skill) | [HughYau](https://github.com/HughYau) | `MIT` | [ATTRIBUTION](./skills/contradiction-analysis/ATTRIBUTION.md) |
| [`criticism-self-criticism`](./skills/criticism-self-criticism/SKILL.md) | [HughYau/qiushi-skill](https://github.com/HughYau/qiushi-skill) | [HughYau](https://github.com/HughYau) | `MIT` | [ATTRIBUTION](./skills/criticism-self-criticism/ATTRIBUTION.md) |
| [`find-skills`](./skills/find-skills/SKILL.md) | [vercel-labs/skills](https://github.com/vercel-labs/skills) | [Vercel Labs](https://github.com/vercel-labs) | `MIT` | [ATTRIBUTION](./skills/find-skills/ATTRIBUTION.md) |
| [`first-reader`](./skills/first-reader/SKILL.md) | [Shubhamsaboo/awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps) | [Shubham Saboo](https://github.com/Shubhamsaboo) & contributors | `Apache-2.0` | [ATTRIBUTION](./skills/first-reader/ATTRIBUTION.md) |
| [`frank`](./skills/frank/SKILL.md) | [huxleyli15/frank](https://github.com/huxleyli15/frank) | [huxleyli15](https://github.com/huxleyli15) | `MIT` | [ATTRIBUTION](./skills/frank/ATTRIBUTION.md) |
| [`good-strategy-bad-strategy`](./skills/good-strategy-bad-strategy/SKILL.md) | [wondelai/skills](https://github.com/wondelai/skills) | [wondelai](https://github.com/wondelai) | `MIT` | [ATTRIBUTION](./skills/good-strategy-bad-strategy/ATTRIBUTION.md) |
| [`grill-me`](./skills/grill-me/SKILL.md) | [mattpocock/skills](https://github.com/mattpocock/skills) | [Matt Pocock](https://github.com/mattpocock) | `MIT` | [ATTRIBUTION](./skills/grill-me/ATTRIBUTION.md) |
| [`interview-me`](./skills/interview-me/SKILL.md) | [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | [Addy Osmani](https://github.com/addyosmani) | `MIT` | [ATTRIBUTION](./skills/interview-me/ATTRIBUTION.md) |
| [`investigation-first`](./skills/investigation-first/SKILL.md) | [HughYau/qiushi-skill](https://github.com/HughYau/qiushi-skill) | [HughYau](https://github.com/HughYau) | `MIT` | [ATTRIBUTION](./skills/investigation-first/ATTRIBUTION.md) |
| [`logic-check`](./skills/logic-check/SKILL.md) | [zfifteen/skills-catalog](https://github.com/zfifteen/skills-catalog) | [zfifteen](https://github.com/zfifteen) | `MIT` | [ATTRIBUTION](./skills/logic-check/ATTRIBUTION.md) |
| [`no-ai-slop`](./skills/no-ai-slop/SKILL.md) | [petergyang/no-ai-slop](https://github.com/petergyang/no-ai-slop) | [Peter Yang](https://github.com/petergyang) | `MIT` | [ATTRIBUTION](./skills/no-ai-slop/ATTRIBUTION.md) |
| [`reflect`](./skills/reflect/SKILL.md) | [alirezarezvani/claude-skills](https://github.com/alirezarezvani/claude-skills) | [Alireza Rezvani](https://github.com/alirezarezvani) | `MIT` | [ATTRIBUTION](./skills/reflect/ATTRIBUTION.md) |
| [`scientific-critical-thinking`](./skills/scientific-critical-thinking/SKILL.md) | [davila7/claude-code-templates](https://github.com/davila7/claude-code-templates) | [davila7](https://github.com/davila7) | `MIT` | [ATTRIBUTION](./skills/scientific-critical-thinking/ATTRIBUTION.md) |
| [`summarize`](./skills/summarize/SKILL.md) | [HKUDS/nanobot](https://github.com/HKUDS/nanobot) | [HKUDS](https://github.com/HKUDS) | `MIT` | [ATTRIBUTION](./skills/summarize/ATTRIBUTION.md) |
| [`the-jury`](./skills/the-jury/SKILL.md) | [tech-leads-club/agent-skills](https://github.com/tech-leads-club/agent-skills) | [Felipe Rodrigues](https://github.com/felipfr) / [Tech Leads Club](https://github.com/tech-leads-club) | `CC-BY-4.0` *(code: `MIT`)* | [ATTRIBUTION](./skills/the-jury/ATTRIBUTION.md) |
