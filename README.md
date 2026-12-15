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
| [`teach-the-agent`](./skills/teach-the-agent/SKILL.md) | Role-reversal learning (Feynman / protege method): brief foundational primer first, then the user spends ~80% of the session teaching the topic back while the agent probes as a sharp student. |

> **Note on always-on vs. on-demand behavior:** Skills are loaded on demand when triggered by context or explicit invocation. If you want a skill like `call-me-out` enforced on every turn, paste its body into your global system instructions (`GEMINI.md`, `AGENTS.md`, or custom instructions).

---

## Vendored Third-Party Skills (`skills/vendor/`)

All vendored skills below are copied unmodified under permissive or attribution-compatible upstream licenses (`MIT`, `Apache-2.0`, `CC-BY-4.0`). Each directory includes its verbatim upstream `LICENSE` file and an `ATTRIBUTION.md` linking back to the original author and source.

| Skill | Upstream Source | Author / Maintainer | License | Attribution |
| :--- | :--- | :--- | :--- | :--- |
| [`31-analyze-think-150`](./skills/vendor/31-analyze-think-150/SKILL.md) | [majiayu000/claude-skill-registry](https://github.com/majiayu000/claude-skill-registry) | majiayu000 | `MIT` | [ATTRIBUTION](./skills/vendor/31-analyze-think-150/ATTRIBUTION.md) |
| [`anti-deception`](./skills/vendor/anti-deception/SKILL.md) | [ejentum/ejentum-mcp](https://github.com/ejentum/ejentum-mcp) | Ejentum | `MIT` | [ATTRIBUTION](./skills/vendor/anti-deception/ATTRIBUTION.md) |
| [`asb-rude-qa`](./skills/vendor/asb-rude-qa/SKILL.md) | [asmartbear/asb-skills](https://github.com/asmartbear/asb-skills) | Jason Cohen / A Smart Bear | `CC-BY-4.0` | [ATTRIBUTION](./skills/vendor/asb-rude-qa/ATTRIBUTION.md) |
| [`assumption-challenger`](./skills/vendor/assumption-challenger/SKILL.md) | [alirezarezvani/claude-cto-team](https://github.com/alirezarezvani/claude-cto-team) | Alireza Rezvani | `MIT` | [ATTRIBUTION](./skills/vendor/assumption-challenger/ATTRIBUTION.md) |
| [`concentrate-forces`](./skills/vendor/concentrate-forces/SKILL.md) | [HughYau/qiushi-skill](https://github.com/HughYau/qiushi-skill) | HughYau | `MIT` | [ATTRIBUTION](./skills/vendor/concentrate-forces/ATTRIBUTION.md) |
| [`consciousness-council`](./skills/vendor/consciousness-council/SKILL.md) | [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) | AHK Strategies / K-Dense-AI | `MIT` | [ATTRIBUTION](./skills/vendor/consciousness-council/ATTRIBUTION.md) |
| [`contradiction-analysis`](./skills/vendor/contradiction-analysis/SKILL.md) | [HughYau/qiushi-skill](https://github.com/HughYau/qiushi-skill) | HughYau | `MIT` | [ATTRIBUTION](./skills/vendor/contradiction-analysis/ATTRIBUTION.md) |
| [`criticism-self-criticism`](./skills/vendor/criticism-self-criticism/SKILL.md) | [HughYau/qiushi-skill](https://github.com/HughYau/qiushi-skill) | HughYau | `MIT` | [ATTRIBUTION](./skills/vendor/criticism-self-criticism/ATTRIBUTION.md) |
| [`find-skills`](./skills/vendor/find-skills/SKILL.md) | [vercel-labs/skills](https://github.com/vercel-labs/skills) | Vercel Labs | `MIT` | [ATTRIBUTION](./skills/vendor/find-skills/ATTRIBUTION.md) |
| [`first-reader`](./skills/vendor/first-reader/SKILL.md) | [Shubhamsaboo/awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps) | Shubham Saboo & contributors | `Apache-2.0` | [ATTRIBUTION](./skills/vendor/first-reader/ATTRIBUTION.md) |
| [`frank`](./skills/vendor/frank/SKILL.md) | [huxleyli15/frank](https://github.com/huxleyli15/frank) | huxleyli15 | `MIT` | [ATTRIBUTION](./skills/vendor/frank/ATTRIBUTION.md) |
| [`good-strategy-bad-strategy`](./skills/vendor/good-strategy-bad-strategy/SKILL.md) | [wondelai/skills](https://github.com/wondelai/skills) | wondelai | `MIT` | [ATTRIBUTION](./skills/vendor/good-strategy-bad-strategy/ATTRIBUTION.md) |
| [`grill-me`](./skills/vendor/grill-me/SKILL.md) | [mattpocock/skills](https://github.com/mattpocock/skills) | Matt Pocock | `MIT` | [ATTRIBUTION](./skills/vendor/grill-me/ATTRIBUTION.md) |
| [`interview-me`](./skills/vendor/interview-me/SKILL.md) | [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | Addy Osmani | `MIT` | [ATTRIBUTION](./skills/vendor/interview-me/ATTRIBUTION.md) |
| [`investigation-first`](./skills/vendor/investigation-first/SKILL.md) | [HughYau/qiushi-skill](https://github.com/HughYau/qiushi-skill) | HughYau | `MIT` | [ATTRIBUTION](./skills/vendor/investigation-first/ATTRIBUTION.md) |
| [`logic-check`](./skills/vendor/logic-check/SKILL.md) | [zfifteen/skills-catalog](https://github.com/zfifteen/skills-catalog) | zfifteen | `MIT` | [ATTRIBUTION](./skills/vendor/logic-check/ATTRIBUTION.md) |
| [`no-ai-slop`](./skills/vendor/no-ai-slop/SKILL.md) | [petergyang/no-ai-slop](https://github.com/petergyang/no-ai-slop) | Peter Yang | `MIT` | [ATTRIBUTION](./skills/vendor/no-ai-slop/ATTRIBUTION.md) |
| [`reflect`](./skills/vendor/reflect/SKILL.md) | [alirezarezvani/claude-skills](https://github.com/alirezarezvani/claude-skills) | Alireza Rezvani | `MIT` | [ATTRIBUTION](./skills/vendor/reflect/ATTRIBUTION.md) |
| [`scientific-critical-thinking`](./skills/vendor/scientific-critical-thinking/SKILL.md) | [davila7/claude-code-templates](https://github.com/davila7/claude-code-templates) | davila7 | `MIT` | [ATTRIBUTION](./skills/vendor/scientific-critical-thinking/ATTRIBUTION.md) |
| [`summarize`](./skills/vendor/summarize/SKILL.md) | [HKUDS/nanobot](https://github.com/HKUDS/nanobot) | HKUDS | `MIT` | [ATTRIBUTION](./skills/vendor/summarize/ATTRIBUTION.md) |
| [`the-jury`](./skills/vendor/the-jury/SKILL.md) | [tech-leads-club/agent-skills](https://github.com/tech-leads-club/agent-skills) | Felipe Rodrigues / Tech Leads Club | `CC-BY-4.0` *(code: `MIT`)* | [ATTRIBUTION](./skills/vendor/the-jury/ATTRIBUTION.md) |
