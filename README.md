# Tervil's Agent Skills

Personal library of reusable AI agent skills and system instructions.

## Install

Install all skills or an individual skill using the [Skills CLI](https://skills.sh/):

```bash
npx skills add 123tervil/tervils-agent-skills
```

Install a specific skill:

```bash
npx skills add 123tervil/tervils-agent-skills@call-me-out
```

## Skills

| Skill | Purpose |
| :--- | :--- |
| [`call-me-out`](./skills/call-me-out/SKILL.md) | Non-sycophantic critique that identifies factual errors, logical flaws, contradictions, mistaken assumptions, and mediocrity, and structures multi-decision choices into decision points and recommendations. |

> **Note on always-on vs. on-demand behavior:** Skills are loaded on demand when triggered by context or explicit invocation. If you want a skill like `call-me-out` enforced on every turn, paste its body into your global system instructions (`GEMINI.md`, `AGENTS.md`, or custom instructions).
