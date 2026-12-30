---
title: "Quick start"
description: "Mask plain text, JSON payloads, or streams in one command, check for leaks in CI, or tokenize values reversibly with a local encrypted vault."
---

## Mask stdin with the default preset

The `default` preset enables `secrets`, `credentials`, and checksum-validated `pii-strict`:

```bash
echo "token=ghp_1234567890abcdef1234567890abcdef1234" | redact
# token=[REDACTED:GITHUB_TOKEN]
```

## Combine packs, custom rules, and allowlists

Mix built-in packs with inline rules and regex allowlists so project identifiers stay intact:

```bash
cat payload.json | redact \
  --pack secrets \
  --pack pii-contact \
  --rule 'EMPLOYEE_ID=\bEMP-\d{6}\b' \
  --allow '\bPROJ-\d+\b' \
  --json
```

## Check for leaks in CI or hooks

`redact check` exits `0` when clean and `2` when any rule matches:

```bash
cat output.txt | redact check --preset pii --json
```

## Reversible tokenization

Use `--mode tokenize` to replace matches with deterministic session tokens (`[EMAIL_1]`) stored in an AES-256-GCM encrypted SQLite WAL vault (`~/.config/redact/vault.db`, override with `REDACT_VAULT_PATH`), then restore them later:

```bash
echo "Contact alice@example.com" | redact --pack pii-contact --mode tokenize --session demo
# Contact [EMAIL_1]

echo "Replied to [EMAIL_1]" | redact unmask --session demo
# Replied to alice@example.com
```
