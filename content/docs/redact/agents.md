---
title: "Using @khanglvm/redact with coding agents"
description: "@khanglvm/redact is designed to sit at the output boundary of CLIs, hooks, and MCP tools so sensitive values are masked before they enter an agent's context window."
---

## Exact commands for agent workflows

Pipe untrusted command output through `redact` before reading it into context:

```bash
some-tool --json | redact --preset default --json --report-stderr
```

Gate a prompt, log, or file before sending it to an external tool (exits `2` on any finding):

```bash
redact check --preset pii --json path/to/file.txt
```

Inspect why a string matched when tuning allowlists:

```bash
printf '%s' "$sample" | redact explain --preset default
```

## Embedding in downstream Rust CLIs

Consumer CLIs should embed `redact-core` with `default-features = false` so masking runs in-process without spawning subprocesses or pulling SQLite:

1. Construct the `Masker` once at startup using built-in presets/packs plus the CLI's own domain allowlists (for example ticket keys or chat thread IDs).
2. Run `masker.mask_json(&mut value, &policy)` on structured outputs and `masker.mask_str(&text)` on rendered text or OCR output.
3. Print `report.summary_line()` (`[redacted: 1 GITHUB_TOKEN, 1 PASSWORD]`) to `stderr` when `report.total > 0` so the calling agent knows values were masked intentionally rather than missing.
4. Expose `--redact <preset|packs|off>`, `--no-redact`, and `--redact-config <path>` flags so callers can adjust packs or load custom rules.

## Output shapes and exit codes

- `redact mask` / `redact unmask`: writes masked or restored text to stdout; exits `0` on success, `1` on invalid config/IO error.
- `redact check`: exits `0` if clean, `2` if any sensitive span matched, `1` on error. With `--json`, stdout is `{ "ok": boolean, "results": [{ "source": string, "report": { "total", "by_category", "by_rule", "spans" } }] }`.
- `redact serve-stdio`: reads one JSON request per line on stdin (`{ "id", "op": "mask"|"mask_json"|"check"|"unmask", ... }`) and writes one JSON response per line on stdout.

## Limits

- Detection is deterministic (regex, dictionaries, validators, entropy, and optional custom `DetectorPlugin`s). It does not run an LLM or OCR engine; run OCR first and pass the extracted text to `redact`.
- `redact-core` operates on UTF-8 text and JSON strings, not binary Office or PDF files directly.
- Name detection (`names-vn`) is opt-in and off in `default` and `pii` presets so developer names and routing labels stay readable unless explicitly masked.
