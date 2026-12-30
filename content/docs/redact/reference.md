---
title: "Reference"
description: "Commands, flags, Rust library types, and Node.js SDK methods provided by @khanglvm/redact."
---

## CLI commands

| Command | Purpose |
| :--- | :--- |
| `redact [mask]` | Mask stdin or `--input <file>` and write to stdout or `--output <file>` |
| `redact unmask --session <id>` | Restore tokenized placeholders from a named session |
| `redact check [files...]` | Scan stdin or files; exit `0` when clean, `2` when matches are found |
| `redact explain` | Print JSON report with byte offsets, rule IDs, categories, and replacements |
| `redact packs [--json]` | List built-in packs |
| `redact presets [--json]` | List built-in presets |
| `redact rules [--preset <id>] [--pack <id>] [--json]` | List rules in a preset or pack |
| `redact sessions list\|delete\|purge` | Inspect or remove local vault sessions |
| `redact serve-stdio` | Persistent NDJSON stdio worker used by SDKs |

## Common masking flags

- `--preset <name>`: built-in preset (`default`, `secrets`, `pii`, `strict`).
- `-p, --pack <id-or-path>`: repeatable built-in pack ID or path to a `.toml` or `.json` pack file.
- `-c, --config <path>`: TOML or JSON config file combining preset, packs, rules, and allowlists.
- `-r, --rule <CATEGORY=REGEX>`: repeatable inline regex rule.
- `--disable <rule-id>`: disable a specific rule ID.
- `--allow <regex>` / `--allow-value <value>`: preserve matching spans or exact values.
- `--placeholder <template>`: custom replacement template containing `{category}` (default `[REDACTED:{category}]`).
- `--mode <redact|tokenize>` and `--session <name>`: stateless redaction or reversible tokenization.
- `--json`, `--json-fields <csv>`, `--exclude-fields <csv>`: walk JSON string leaves while preserving machine keys.
- `--stream`: line-by-line constant-memory streaming (buffers multi-line PEM blocks up to 16 KB).
- `--report-stderr`: print `[redacted: ...]` summary to stderr when matches occur.

## Rust API (`redact_core`)

```rust
use redact_core::{JsonPolicy, Masker, RuleSpec};

let masker = Masker::builder()
    .use_preset("default")?
    .add_rule(RuleSpec::regex("emp-id", "EMPLOYEE_ID", r"\bEMP-\d{6}\b"))
    .allow_pattern(r"\bPROJ-\d+\b")
    .build()?;

let out = masker.mask_str("PROJ-42 EMP-102938");
assert_eq!(out.text, "PROJ-42 [REDACTED:EMPLOYEE_ID]");
```

- `Masker::preset(name)`: cached read-only singleton for built-in presets.
- `Masker::mask_str(&str)`: returns `MaskOutcome` with `Cow::Borrowed` on clean text (zero heap allocation).
- `Masker::mask_json(&mut serde_json::Value, &JsonPolicy)`: masks string leaves in place.
- `Masker::mask_stream(reader, writer)`: constant-memory streaming for large logs.
- `Masker::mask_str_with_store` and `Masker::unmask_str`: reversible tokenization backed by `Vault` or `MemoryTokenStore`.

## Node.js and TypeScript SDK

```js
import { createMasker, mask, maskJson, check, unmask } from "@khanglvm/redact";

const masker = createMasker({
  packs: ["secrets", "pii-contact"],
  rules: [{ category: "EMPLOYEE_ID", pattern: /\bEMP-\d{6}\b/ }],
  allowPatterns: [/\bPROJ-\d+\b/],
});

const { text, report } = await masker.mask("PROJ-12 EMP-102938 alice@example.com");
masker.close();
```

`createMasker` keeps one warm native `redact serve-stdio` worker process with compiled masker caching for repeated async calls. `mask`, `maskJson`, `check`, and `unmask` provide synchronous one-shot wrappers.

## Storage and security

- Reversible sessions are stored in `~/.config/redact/vault.db` (override with `REDACT_VAULT_PATH`) using SQLite WAL.
- Values are encrypted with AES-256-GCM using a 32-byte key stored beside the database with mode `0600` (or supplied via base64 `REDACT_VAULT_KEY`).
- Deterministic lookups use keyed HMAC-SHA256 so plaintext values are not written to SQLite indexes.
