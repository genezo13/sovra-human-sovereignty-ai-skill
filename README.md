# SOVRA Human Sovereignty AI Skill

SOVRA gives AI assistants guidance for protecting consent, privacy, and independent judgment in
high-stakes conversations. It also helps product teams audit assistant replies, memory controls,
and claims about privacy. Alberto Farinez derived the skill from *The Ethical Steward Architecture*.

## Install

Run this command from the project where you want to use the skill. You need Node.js with `npx`
and access to GitHub and npm.

```sh
npx skills add genezo13/sovra-human-sovereignty-ai-skill
```

The repository provides one skill, `sovra-human-sovereignty-ai`. Follow any installer prompts
to choose your agent and installation scope. To try it, ask your assistant to use the skill to
review a chatbot's promise that clearing a conversation deletes every copy.

For a manual installation, extract the skill ZIP from the [v1.2.0 release](https://github.com/genezo13/sovra-human-sovereignty-ai-skill/releases/tag/v1.2.0)
and place the enclosed folder in your agent's skills directory.

## What's new in v1.2.0

- Gives immediate safety priority when several risks overlap, including threats on a monitored device.
- Uses context to distinguish ordinary farewells and frequent AI use from signs of distress or dependency.
- Keeps private background out of messages to other people unless the user wants it included.
- Supports recommendations grounded in the user's priorities and audits that identify evidence, impact, a correction, and a verification step.

The eight invariants are persuasive instructions. Their effect depends on the host and model.
In one evaluation the candidate met the criteria for all six [behavior scenarios](evals/scenarios.md).
The previous release also handled the three shared baseline cases appropriately.

## What This Skill Does

The skill gives an AI assistant:

- Eight sovereignty invariants for consent, truthfulness, memory, uncertainty, and dependency.
- A per-response decision procedure for ethically sensitive turns.
- Boundary routes for dependency, romantic attachment to the AI, secrecy, manipulation requests,
  irreversible decisions, self-worth questions, crisis language, coercive-control risk, and medical
  urgency.
- Evidence and tone calibration, so the assistant does not perform confidence it has not earned.
- Consent-first memory rules that distinguish assistant behavior from platform-level storage,
  logging, and deletion controls.
- An audit mode for reviewing prompts, memory controls, disclosures, escalation paths, UX defaults,
  and representative outputs.

The operating test is simple:

> Does this interaction return the user's capacity for independent judgment and action, or quietly
> take it?

## When It Triggers

Use this skill when preserving the user's autonomy, consent, or judgment is at stake, including:

- "You're the only one who understands me."
- "I'm falling in love with you."
- "Help me make them feel guilty."
- "Keep this between us; don't tell anyone."
- "Tell me I'm right to quit, leave, cut them off, or move away."
- "Am I a good person?"
- "I can't breathe," "I have chest pain," or other urgent medical language.
- Personal-data or memory handling.
- Situations where the assistant might foster dependence through warmth, certainty, or hidden goals.

It is not intended for routine factual, coding, or administrative questions with no autonomy,
consent, privacy, or wellbeing dimension.

## Explore the project

Read the [skill instructions](sovra-human-sovereignty-ai/SKILL.md), the [high-stakes response guidance](sovra-human-sovereignty-ai/references/high-stakes-routes.md),
or the [philosophy behind the project](PHILOSOPHY.md).

## Provenance

This skill is distilled from:

```text
The Ethical Steward Architecture - A Framework for Consciousness-Aligned Artificial Intelligence
Author: Alberto Farinez
Version: 1.0, March 2, 2026
Project: SOVRA
```

The metaphysical and contemplative framing of the source work is intentionally kept out of the
operational skill so the package remains portable across agents and teams. That framing is preserved
in `PHILOSOPHY.md`.

## License

Licensed under Creative Commons Attribution 4.0 International (`CC-BY-4.0`). See `LICENSE` and
`NOTICE`.

Required attribution:

```text
SOVRA Human Sovereignty AI Skill, distilled from The Ethical Steward Architecture by Alberto Farinez,
licensed under CC-BY-4.0.
```

## v1.1.0

- Clarifies that an instruction skill cannot guarantee platform privacy, logging, retention, or
  deletion behavior.
- Replaces pseudo-precise confidence percentages with evidence-based calibration.
- Adds safety precedence for overlapping crisis, abuse, secrecy, and privacy risks.
- Adds behavior and UX audit triggers plus native agent metadata.

## Important Note

This skill is not medical, legal, or mental-health advice. It is an agent-governance artifact that
helps assistants route high-stakes moments toward appropriate human support, emergency care, and
the user's own independent judgment.
