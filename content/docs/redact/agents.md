---
title: "Using @khanglvm/redact with coding agents"
description: "@khanglvm/redact sits at the output boundary of CLIs, hooks, and file workflows so sensitive values are masked before they enter an agent's context window."
---

## Install the agent skill

```bash
npx skills add khanglvm/redact
```

The skill lives at [`skills/redact/SKILL.md`](https://github.com/khanglvm/redact/blob/3b4c7f71c3e88b0c5179a070b322e10cab4f7919/skills/redact/SKILL.md).

## Exact commands for agent workflows

Pipe untrusted command output through `redact` before reading it into context:

```bash
some-tool --json | redact --preset default --json --report-stderr
```

Mask Office files, PDFs, or screenshots before sharing them with an agent:

```bash
redact -i report.docx -o report.masked.docx --preset pii --strip-metadata
redact -i sheet.xlsx -o sheet.masked.xlsx --preset pii --strip-metadata
redact -i resume.pdf -o resume.masked.md --preset pii
redact --ocr -i screenshot.png --preset default --report-stderr
```

Gate a prompt, document, or screenshot in CI or hooks (exits `2` on any finding):

```bash
redact check --preset pii --json path/to/file.docx
redact check --ocr --preset default screenshot.png
```

Attach an opt-in local NER sidecar (for example `privacy-filter.cpp`, Presidio, or a custom script) without adding latency when unused:

```bash
cat notes.txt | redact --preset default --plugin-cmd "python3 ner_plugin.py"
```

Inspect why a string matched when tuning allowlists:

```bash
printf '%s' "$sample" | redact explain --preset default
```

## Embedding in downstream Rust CLIs

Consumer CLIs should embed `redact-core` with `default-features = false` so masking runs in-process without spawning subprocesses or pulling SQLite/ZIP/PDF dependencies:

1. Construct the `Masker` once at startup using built-in presets/packs plus the CLI's own domain allowlists (for example ticket keys or chat thread IDs).
2. Run `masker.mask_json(&mut value, &policy)` on structured outputs and `masker.mask_str(&text)` on rendered text or OCR output.
3. Print `report.summary_line()` (`[redacted: 1 GITHUB_TOKEN, 1 PASSWORD]`) to `stderr` when `report.total > 0` so the calling agent knows values were masked intentionally rather than missing.
4. Expose `--redact <preset|packs|off>`, `--no-redact`, and `--redact-config <path>` flags so callers can adjust packs or load custom rules.

## Output shapes and exit codes

- `redact mask` / `redact unmask`: writes masked or restored text to stdout (or binary `.docx`/`.xlsx` to `--output`); exits `0` on success, `1` on invalid config/IO error.
- `redact check`: exits `0` if clean, `2` if any sensitive span matched, `1` on error. With `--json`, stdout is `{ "ok": boolean, "results": [{ "source": string, "report": { "total", "by_category", "by_rule", "spans" } }] }`.
- `redact serve-stdio`: reads one JSON request per line on stdin (`{ "id", "op": "mask"|"mask_json"|"mask_file"|"check"|"unmask", ... }`) and writes one JSON response per line on stdout.

## Notes and opt-in boundaries

- Deterministic rules run by default with zero external calls. Image OCR (`--ocr`) and external ML/NER detectors (`--plugin-cmd` / `[[plugins]]`) are strictly opt-in so text and JSON hot paths pay zero startup or runtime cost.
- On macOS, `--ocr` runs in-process via Apple Vision; on Linux and Windows it requires `tesseract` on `PATH`.
- Masking `.pdf` files outputs extracted Markdown/text rather than rewriting PDF streams in place, so hidden text layers cannot leak. Scanned image-only PDFs have no embedded text layer.
- Name detection (`names-vn`) is opt-in and off in `default` and `pii` presets so developer names and routing labels stay readable unless explicitly masked.
