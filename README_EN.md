# 产品需求分析skill

[简体中文](README.md) · [Examples](examples/02-room-booking.md) · [Changelog](CHANGELOG.md) · [MIT license](LICENSE)

A Codex skill for writing and reviewing product requirements documents (PRDs). Start with an idea, interview notes, a prototype, or an existing specification. Ask for a one-page change, a review, a version comparison, or separate specifications for teams responsible for knowledge retrieval, agent behavior, and evaluation.

The instructions, templates, and worked examples are in Chinese. The skill follows the language of your request. You can ask for the deliverable in English.

## Install in Codex

1. Download and extract the repository. Find the folder that directly contains `SKILL.md`.
2. Copy that folder to **one** of the locations below. Keep the folder name `product-requirements-analysis-skill` and its contents intact. Check for an existing copy before replacing anything.
3. Type `$product-requirements-analysis-skill` in Codex to select the skill. Restart Codex if it does not appear.

| Scope | Entry file after installation |
|---|---|
| One project | `.agents/skills/product-requirements-analysis-skill/SKILL.md` under the project root |
| Current user | `~/.agents/skills/product-requirements-analysis-skill/SKILL.md` |

[Configuration](agents/openai.yaml) disables implicit invocation. Mention the skill explicitly in your request. See the [official Codex guide](https://developers.openai.com/codex/skills/).

## Try it

```text
$product-requirements-analysis-skill
Every time a language lesson advances, learners have to set the playback speed again.
Keep a manual speed selection for the same account, course, and playback session.
Reset to 1.0× on a change of account or course, or when the session ends.
Write a one-page PRD in English. Include one failure that a UI-only test would miss.
```

A useful answer checks the speed of the first audio segment in the next lesson. The speed label alone cannot prove that playback is correct.

| Worked example | What to look for |
|---|---|
| [Lesson playback](examples/01-playback-speed.md) | A small deterministic change with explicit reset conditions |
| [Study room booking](examples/02-room-booking.md) | Evidence for eligibility, limited agent discretion, confirmation, and recovery after a timeout |
| [Podcast chapter drafts](examples/03-podcast-chapters.md) | A handoff to a coding assistant and a simulated trace that exposes a validation gap |

## How to work with it

- Ask for an [assessment of your materials](references/source-map.md) before drafting if versions disagree. For review only, ask for the location, consequence, counterexample, and proposed edit while keeping the original document intact.
- Keep a simple change in one [product brief](assets/product.md). Split out [agent behavior](assets/agent.md) and [knowledge retrieval](assets/rag.md) when different people own the decisions or update them on different schedules.
- Ask for [acceptance cases](assets/validation.md) and, when needed, [engineering evidence](assets/engineering.md). Mark unexecuted tests and missing observations as unverified.

The repository contains writing instructions and fictional examples. Access to external documents depends on the tools and permissions available in your session. Use only authorized inputs. Keep private links, credentials, personal data, and raw logs out of public issues and contributions.

Released under the [MIT license](LICENSE).
