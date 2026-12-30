---
title: "Packs and custom rules"
description: "Every built-in pattern set in @khanglvm/redact is registered as a reusable pack plugin using the same TOML/JSON schema available to consumers."
---

## Built-in packs

Run `redact packs` to list all built-in packs and rule counts.

| Pack | Covers |
| :--- | :--- |
| `secrets` | API keys, cloud/git/npm/Stripe/Slack tokens, JWTs, PEM private keys, auth headers, DB URIs, `.env` secrets |
| `credentials` | HTTP cookies, inline password assignments, OTP/TOTP seeds |
| `pii-strict` | Payment cards (Luhn), IBAN (mod-97), labeled passports and bank accounts |
| `pii-contact` | Emails, E.164 international phones, labeled dates of birth and salary |
| `pii-vn` | Vietnamese CCCD (province validated), CMND, mobile numbers, MST tax IDs, addresses |
| `pii-us` | US Social Security Numbers (SSN) |
| `pii-jp` | Japanese My Number (labeled) and postal codes |
| `names-vn` | Vietnamese syllable-validated names and labeled person names (opt-in) |
| `network` | Private RFC1918 IPv4 addresses and local OS user home paths (opt-in) |

## Built-in presets

Run `redact presets` to inspect the active pack composition of each preset.

| Preset | Packs |
| :--- | :--- |
| `default` | `secrets`, `credentials`, `pii-strict` (with UUID allowlist) |
| `secrets` | `secrets`, `credentials` (with UUID allowlist) |
| `pii` | `secrets`, `credentials`, `pii-strict`, `pii-contact`, `pii-vn`, `pii-us`, `pii-jp` |
| `strict` | All built-in packs including `names-vn` and `network` |

## Author a reusable pack plugin

Save a TOML or JSON file following the `PackSpec` schema and pass it via `--pack ./my-pack.toml`, or place it in `~/.config/redact/packs/` so `redact` loads it by ID.

```toml
id = "acme-custom"
description = "Reusable pack extending secrets with custom IDs"
version = "0.1.0"
extends = ["secrets", "credentials"]
allow_patterns = ['\bPROJ-\d+\b']
allow_values = ["support@example.com"]

[[rules]]
id = "employee-id"
category = "EMPLOYEE_ID"
pattern = '\bEMP-\d{6}\b'
priority = 0

[[rules]]
id = "internal-codenames"
category = "PROJECT"
kind = "dictionary"
entries = ["Project Apollo", "Apollo"]
priority = 0
```

## External ML/NER detector plugins (opt-in)

Deterministic rules stay on the hot path with zero extra dependencies. When you need contextual entity detection such as arbitrary person names, organizations, or addresses, attach an opt-in external detector via `--plugin-cmd` or `[[plugins]]` in a config file.

`redact` sends one JSON object on stdin and reads candidate spans from stdout:

```json
// stdin
{"text": "Meet Alice Nguyen in District 1"}

// stdout
{"spans": [{"start": 5, "end": 17, "category": "PERSON", "rule_id": "ner", "offset_unit": "chars"}]}
```

Set `offset_unit` to `"bytes"` (default, UTF-8 byte offsets) or `"chars"` (Unicode scalar offsets for Python/JS NER wrappers). Overlap resolution, allowlists, placeholder templates, and reversible vault tokenization apply uniformly across built-in rules and external plugin spans.

Attach one ad hoc on the CLI:

```bash
cat notes.txt | redact --preset default --plugin-cmd "python3 ner_plugin.py"
```

Or declare it in `redact.toml`:

```toml
preset = "default"

[[plugins]]
id = "local-ner"
command = "python3"
args = ["ner_plugin.py"]
priority = 1
offset_unit = "chars"
```

## Programmatic Rust plugins

Rust consumers can implement `DetectorPlugin` to add detectors that go beyond regex or dictionaries:

```rust
use redact_core::{Candidate, DetectorPlugin, Masker};

struct CustomDetector;

impl DetectorPlugin for CustomDetector {
    fn id(&self) -> &str {
        "custom-detector"
    }

    fn detect(&self, text: &str, out: &mut Vec<Candidate>) {
        if let Some(pos) = text.find("INTERNAL:") {
            out.push(Candidate {
                start: pos + 9,
                end: text.len(),
                category: "INTERNAL".into(),
                rule_id: self.id().into(),
                priority: 0,
            });
        }
    }
}

let masker = Masker::empty_builder().add_plugin(CustomDetector).build()?;
```
