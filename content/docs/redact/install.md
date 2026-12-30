---
title: "Install"
description: "Install @khanglvm/redact as a global CLI, a Node.js dependency, or an embedded Rust crate."
---

## CLI and Node.js SDK

```bash
npm install -g @khanglvm/redact
```

Or add it to a Node.js project:

```bash
npm install @khanglvm/redact
```

`npm install` downloads the SHA-256 verified native binary for macOS (`arm64`, `x64`), Linux (`x64`, `arm64`), or Windows (`x64`) from GitHub Releases. If a prebuilt binary is unavailable for your platform and Rust is installed, `postinstall` builds from source with `cargo build --release --locked`.

## Rust crate

Add `redact-core` to `Cargo.toml`. Disabling default features removes `clap` and the SQLite vault dependencies for lightweight in-process embedding:

```toml
redact-core = { git = "https://github.com/khanglvm/redact", tag = "v0.2.0", default-features = false }
```

Enable optional features only when your Rust tool needs them (`vault` for encrypted SQLite tokenization, `files` for DOCX/XLSX/PDF, `ocr` for image OCR):

```toml
redact-core = { git = "https://github.com/khanglvm/redact", tag = "v0.2.0", default-features = false, features = ["vault", "files", "ocr"] }
```

## Agent skill

Install the `redact` skill for Claude Code, Codex, Antigravity, or other `skills`-compatible coding agents:

```bash
npx skills add khanglvm/redact
```
