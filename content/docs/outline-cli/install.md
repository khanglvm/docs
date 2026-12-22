---
title: "Install and connect"
description: "Build the native Rust binary from source or install via npm, then save a profile pointing at your Outline workspace. You need an Outline API key (or username/password credentials)."
---

```sh
cargo build --release
install -m 0755 target/release/outline-cli ~/.local/bin/outline-cli
ln -sf ~/.local/bin/outline-cli ~/.local/bin/outline-agent
outline-cli --version
```

The `outline-agent` symlink stays supported as a compatibility alias.

## Connect to your workspace

1. In Outline, create an API key under Settings, then API & Apps (`<your-outline-address>/settings/api-and-apps`).
2. Put the key in an environment variable in your shell so it stays out of files and chat messages:

   ```sh
   export OUTLINE_API_KEY=ol_api_...
   ```

3. Save a profile. Replace the URL with the address you use to open Outline, and pick any profile name (`work` here):

   ```sh
   outline-cli profile add work \
     --base-url https://docs.example.com \
     --auth-type apiKey \
     --api-key "$OUTLINE_API_KEY" \
     --set-default
   ```

4. Check that it works:

   ```sh
   outline-cli profile test work
   ```

   A working profile prints `"ok": true` with your `user` and `team`.

The CLI cleans up the base URL for you. It adds `https://` when the scheme is missing and drops a trailing `/api`, a query string and a hash.

## Where credentials are stored

By default the CLI saves the API key (or password) in your operating system's keychain (`com.khanglvm.outline-cli`) and keeps only a reference in `~/.config/outline-cli/config.json`. Set `OUTLINE_CLI_KEYCHAIN_MODE` to change that:

| Value | Behavior |
| --- | --- |
| `required` (default) | Store credentials in the keychain. `profile add` fails if the keychain is unavailable. |
| `optional` | Try the keychain, and fall back to storing credentials in the config file when it fails. |
| `disabled` | Never use the keychain. Credentials stay in the config file. |

Use `optional` or `disabled` on machines without a keychain, such as a bare CI runner. `OUTLINE_CLI_CONFIG` moves the config file. See [Profiles](/outline-cli/profiles) for all profile commands and [Runtime service and event workflows](/outline-cli/runtime) to enable the background daemon.

Next, follow the [quickstart](/outline-cli/quickstart) to run your first search.
