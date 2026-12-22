---
title: "outline-cli"
description: "outline-cli searches, reads, edits, and watches an Outline knowledge base from the terminal. It compiles to a single native Rust binary and includes an optional background daemon with a local SQLite FTS5 mirror, event streaming, webhooks, and push hooks."
---

Start with a document title or a pasted URL. The CLI resolves it to a page, supports low-token views (`ids`, `summary`, `full`) and heading-level section operations (`documents.outline`, `documents.read_section`, `documents.edit_section`), previews diffs before writes, and guards edits with revision checks.

Results are JSON or NDJSON, and profiles switch between workspaces. This is an independent project, not an official Outline tool.

## Where to go next

- [Install and connect](/outline-cli/install): build or install the CLI and save your first workspace profile.
- [Quickstart](/outline-cli/quickstart): search, read and edit a document in five minutes.
- [Runtime service and event workflows](/outline-cli/runtime): run the daemon, watch documents, query the local FTS5 index, and connect webhooks or push hooks.
- [Profiles](/outline-cli/profiles), [search and read](/outline-cli/search-and-read), [edit](/outline-cli/edit-documents), [delete](/outline-cli/delete-documents), [comments, shares and attachments](/outline-cli/comments-shares-attachments) and [output and batch calls](/outline-cli/output-and-batch) cover each task.
- [Commands](/outline-cli/commands) and [tools](/outline-cli/tools) list every command, flag and tool.
- [Use with coding agents](/outline-cli/agents) is the exact reference for AI assistants.
