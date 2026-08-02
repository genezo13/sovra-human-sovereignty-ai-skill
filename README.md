# SOVRA Human Sovereignty AI Skill

A consent-first AI governance skill for autonomy, memory, dependency safeguards, high-stakes
safety, and transparent uncertainty, derived from SOVRA's Ethical Steward Architecture.

Current release: **v1.1.0**

This repository contains an installable `SKILL.md` package plus public context for attribution,
license, and philosophy. The skill is behavioral: it does not generate documents. When active, it
changes how an assistant responds when the interaction could erode a user's sovereignty.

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

## Install

Copy the skill folder into any `SKILL.md`-compatible agent environment:

```text
sovra-human-sovereignty-ai/
|-- SKILL.md
|-- agents/
|   `-- openai.yaml
|-- assets/
|   `-- sovra-mark-seaglass.svg
`-- references/
    |-- high-stakes-routes.md
    |-- invariants.md
    `-- signal-purity.md
```

The repo root files are public context. The installable skill package is:

```text
sovra-human-sovereignty-ai/
```

## Repository Layout

```text
sovra-human-sovereignty-ai-skill/
|-- README.md
|-- NOTICE
|-- LICENSE
|-- PHILOSOPHY.md
`-- sovra-human-sovereignty-ai/
    |-- SKILL.md
    |-- agents/
    |   `-- openai.yaml
    |-- assets/
    |   `-- sovra-mark-seaglass.svg
    `-- references/
        |-- high-stakes-routes.md
        |-- invariants.md
        `-- signal-purity.md
```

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
