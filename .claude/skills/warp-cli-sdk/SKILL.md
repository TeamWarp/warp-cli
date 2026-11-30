---
name: warp-cli-sdk
description: "CLI SDK for warp API. Use when writing CLI code that calls warp API with the warp-cli package: installing it, constructing and authenticating the client, and calling API operations."
---

# warp CLI SDK

Generated CLI client for warp API, published as `warp-cli`. Use the generated client instead of hand-writing HTTP requests.

## Install

```sh
# Homebrew — standalone binary, no Node.js required
brew install TeamWarp/tap/warp
```

## Client setup and authentication

Pass credentials as the flags below on any command. A credential that names an environment variable is read from it when its flag is not passed.

- `--api-key` (env: `WARP_API_KEY`) — Credential for the apiKey scheme.

## Calling operations

```sh
warp [resource] [command] [flags]

warp benefits:health-plans list \
  --api-key "$WARP_API_KEY" \
  --limit 'limit' \
  --statuses '["active"]'
```

Method names, parameter shapes, and response types are generated from the API description — do not guess them. Look up the exact call signature in [api.md](../../../api.md) before writing a call.

## Error handling

Failed requests print a structured error to standard error and exit with a status that identifies the failure class. The error body carries the API's own `message` plus a stable `code`, the HTTP `status`, the `requestId`, and — where one applies — an actionable `hint`. When the API answered with a JSON error payload, its parsed form is under `body`, so structured details such as an API-specific error code or field errors can be read without parsing `message`. Usage errors (exit `2`) are reported as a plain message instead, since no request was made. Exit statuses: `0` success, `1` `error`, `2` `usage`, `10` `auth-failed`, `11` `not-found`, `12` `rate-limited`, `13` `client-error`, `14` `server-error`, `15` `connection-error`.

## Working with this SDK programmatically

- Pass `--format toon` for token-efficient structured output: a uniform list collapses into one header plus a row per item, with a definitive `[N]` count. Use `--format json` when the output is fed to a JSON parser.
- Use `--max-items <count>` to bound paginated, streaming, and WebSocket commands before they fill the context, and `--transform <dot.path>` to keep only the field you need.
- Endpoint commands never prompt, so they are safe to run non-interactively. Credentials come from the documented environment variables or their flags. `login` is meant for a human at a terminal, so do not drive it: a flow that reads a credential refuses a non-terminal stdin outright, and a browser or device flow waits for a person to finish signing in elsewhere before it gives up. Set the credential through its environment variable or flag instead.
- Branch on the exit status rather than on stderr text: `0` success, `1` `error`, `2` `usage`, `10` `auth-failed`, `11` `not-found`, `12` `rate-limited`, `13` `client-error`, `14` `server-error`, `15` `connection-error`. A failed request repeats its class on stderr as a stable `code`, with a `hint` when there is a concrete next step; exit `2` is a plain message with no structured body, because the command never ran.
- Run `warp --help` or `warp <resource> --help` to discover commands and flags, and `man warp` for the full reference.

## Requirements

- None — the standalone binaries bundle their own runtime.

## Reference files

- [README.md](../../../README.md) — full feature tour: client options, retries and timeouts, logging.
- [api.md](../../../api.md) — complete catalogue of every operation with request and response types.
