---
title: "@khanglvm/redact"
description: "Mask secrets, credentials, and personal data before AI agents or downstream tools read them. @khanglvm/redact ships a Rust library (redact-core), a standalone CLI (redact), a Node.js and TypeScript SDK, and an installable coding-agent skill (npx skills add khanglvm/redact) backed by the same linear-time matching engine."
---

Built-in rule packs and custom consumer packs use the same plugin schema, so any CLI or pipeline can combine built-in detection with domain-specific patterns, opt-in Office/PDF file masking, opt-in image OCR, and opt-in external ML/NER plugins.

## Where to start

- [Install](/redact/install) the CLI, Rust library, Node.js SDK, or agent skill.
- Run your first redaction, Office/PDF masking, OCR scan, and reversible tokenization in the [Quick start](/redact/quickstart).
- Compose built-in packs, TOML/JSON plugins, or external ML/NER sidecars in [Packs and custom rules](/redact/packs).
- Look up every CLI command, flag, and SDK method in the [Reference](/redact/reference).
- Wire it into coding agents and wrapper CLIs with the [For agents](/redact/agents) guide.
