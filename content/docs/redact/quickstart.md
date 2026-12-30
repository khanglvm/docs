---
title: "Quick start"
description: "Mask plain text, JSON payloads, binary documents, screenshots, or streams in one command, check for leaks in CI, or tokenize values reversibly with a local encrypted vault."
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

## Mask DOCX, XLSX, PDF, and screenshots

Binary `.docx` and `.xlsx` files are masked in place while preserving layout (including values split across XML runs). Add `--strip-metadata` to scrub author and company metadata. `.pdf` files are extracted to Markdown/text and masked so hidden text layers cannot leak. Pass `--ocr` to extract and mask text from images (in-process Apple Vision on macOS, `tesseract` on Linux and Windows):

```bash
redact -i report.docx -o report.masked.docx --preset pii --strip-metadata
redact -i sheet.xlsx -o sheet.masked.xlsx --preset pii --strip-metadata
redact -i resume.pdf -o resume.masked.md --preset pii
redact --ocr -i screenshot.png --preset default --report-stderr
```

## Check for leaks in CI or hooks

`redact check` scans stdin, text files, DOCX/XLSX/PDF documents, and (with `--ocr`) images. It exits `0` when clean and `2` when any rule matches:

```bash
cat output.txt | redact check --preset pii --json
redact check --preset pii --json report.docx sheet.xlsx
```

## Reversible tokenization

Use `--mode tokenize` to replace matches with deterministic session tokens (`[EMAIL_1]`) stored in an AES-256-GCM encrypted SQLite WAL vault (`~/.config/redact/vault.db`, override with `REDACT_VAULT_PATH`), then restore them later in text, `.docx`, or `.xlsx` files:

```bash
echo "Contact alice@example.com" | redact --pack pii-contact --mode tokenize --session demo
# Contact [EMAIL_1]

echo "Replied to [EMAIL_1]" | redact unmask --session demo
# Replied to alice@example.com

redact -i contract.docx -o contract.tok.docx --preset pii --mode tokenize --session demo
redact unmask -i contract.tok.docx -o contract.restored.docx --session demo
```
