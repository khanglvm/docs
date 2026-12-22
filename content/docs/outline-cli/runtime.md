---
title: "Runtime service and event workflows"
description: "outline-cli includes a background Rust daemon (outline-cli daemon) that keeps warm HTTP/TLS connections to Outline, maintains a local SQLite WAL mirror with FTS5 full-text search, detects document revisions and comment changes, accepts native Outline webhooks, and dispatches debounced push hooks. Consumers and coding agents can build reactive workflows on top of the daemon without modifying outline-cli."
---

## Start the daemon

Start the daemon in the background (or pass `--foreground` for `launchd` or `systemd`):

```sh
outline-cli daemon start
outline-cli daemon ping
outline-cli daemon status
```

By default, the daemon listens on a `0600` Unix domain socket at `~/.cache/outline-cli/daemon.sock` (override with `OUTLINE_CLI_DAEMON_SOCKET`). Pass `--http 127.0.0.1:8788` to also enable a loopback HTTP/SSE API guarded by a bearer token saved to `~/.cache/outline-cli/daemon.token`.

When the daemon is running, normal CLI calls (`outline-cli invoke ...`, `outline-cli read ...`, `outline-cli batch ...`) route through the Unix socket automatically for pooled connections and 1.5-second single-flight read coalescing. Pass `--direct` (or set `OUTLINE_CLI_DIRECT=1`) to bypass the daemon.

## Subscriptions and dynamic document watching

Register a polling subscription to watch recent workspace changes, specific collections, or explicit document IDs:

```sh
outline-cli events subscribe \
  --id workspace-sync \
  --watch-recent \
  --interval-ms 45000 \
  --comment-sweep-ms 90000
```

External tools can also enroll individual documents dynamically without editing a subscription:

```sh
outline-cli events watch <doc-id-or-url> --source my-consumer
outline-cli events watched
outline-cli events unwatch <doc-id-or-url>
```

Because Outline comments do not always bump `document.updatedAt`, the daemon sweeps comments on watched documents on `commentSweepMs` intervals in addition to tracking document revisions. Immutable revision snapshots are cached in SQLite (`revisions_cache`) so section diffs do not re-fetch historical revisions.

## Local FTS5 search and reverse ticket lookup

Every document hydrated by the daemon is indexed into a local SQLite FTS5 mirror (`doc_fts`) together with extracted issue/ticket keys (such as `PROJ-123`):

```sh
outline-cli events search "checkout latency"
outline-cli search "checkout latency" --local
outline-cli events by-ref PROJ-123
outline-cli events snapshots --ids <doc-id-or-url>
```

## Consume events (pull, stream, or push hooks)

Poll durable events with a named consumer cursor:

```sh
outline-cli events poll --consumer my-bot --ack
outline-cli events changed --consumer my-bot
```

Stream live NDJSON events to stdout (or SSE over `--http`):

```sh
outline-cli events stream --since 0 --event-type document.updated,comment.added
```

Register debounced push hooks (`exec`, `http` with optional `X-Outline-Cli-Signature` HMAC-SHA256, or `jsonl`):

```sh
outline-cli hooks add \
  --id notify-sync \
  --kind exec \
  --debounce-ms 2000 \
  --event-types document.updated,comment.added \
  -- /path/to/handler --flag
outline-cli hooks test notify-sync
```

## Declarative workflow files

Keep subscriptions and hooks version-controlled in one JSON manifest and apply them idempotently:

```sh
outline-cli workflow apply --file ./outline-daemon-workflow.json
outline-cli workflow export
```

## Native Outline webhooks

When `--http` is enabled, the daemon exposes `POST /v1/webhooks/outline`. Set `OUTLINE_CLI_WEBHOOK_SECRET` to verify Outline's `Outline-Signature: t=<ts>,s=<hex>` header via HMAC-SHA256. Verified webhooks write directly to the event log and queue an immediate snapshot refresh for the affected document.

## Profile preflight gates (VPN and network checks)

Attach a neutral preflight command to a profile so background sweeps pause cleanly when a corporate VPN or private network is unavailable:

```sh
outline-cli profile preflight work \
  --cmd /path/to/vpn-check status \
  --expect-exit 0 \
  --needs-user-exit 21 \
  --cooldown-ms 30000
```

When the command exits with `--needs-user-exit`, the daemon marks the profile `needs_user_action`, skips API calls during the cooldown window, and emits `daemon.health_changed` (filtered out of normal hooks unless explicitly requested in `eventTypes`).
