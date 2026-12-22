---
name: warp-cli
description: "Operate the `warp` CLI to call warp API through the `benefits:health-plans`, `benefits:retirement-plans`, `benefits:deductions`, `company`, `custom-fields`, `departments` and 12 more command groups. Use when a task involves warp API or the `warp` command."
---

# warp CLI

`warp` is the command-line interface to warp API. Run its commands instead of hand-writing HTTP requests to the API.

## Install

```sh
# Homebrew — standalone binary, no Node.js required
brew install TeamWarp/tap/warp
```

## Authentication

Set a credential in the environment; every command that calls the API reads it from there, so it never has to appear on the command line. The flag beside each variable overrides it for a single command:

- `WARP_API_KEY` (flag: `--api-key`) — Credential for the apiKey scheme.

Prefer the variable to the flag: a value passed on the command line is visible in the process list while the command runs and stays in shell history and transcripts afterwards.

A person at a terminal can run `warp login` once instead, which signs in and saves the credential for later commands. It goes into your operating system's credential store — the Keychain on macOS, the system keyring on Linux, Credential Manager on Windows — and falls back to a file in your state directory, readable only by you, when no such store is available. Either way it is filed under the base URL it was captured for, so a credential saved for one host is never sent to another. `warp logout` forgets it, and `warp status` shows whether one is saved. A credential passed with a flag, or set in the environment, still takes precedence over a saved one.

Do not run `warp login` from a script or an agent: a flow that reads a credential refuses a non-terminal stdin outright, and a browser or device flow waits for a person to finish signing in elsewhere before it gives up. Set the environment variable instead. `warp status --format json` reports whether a credential is already saved (its signedIn field) without prompting, refreshing or sending a request.

## Running commands

```sh
warp [resource] [command] [flags]

warp benefits:health-plans list
```

Command and flag names are generated from the API description — do not guess them. Run `warp <resource> --help`, or look the command up in [api.md](../../../api.md), before running one.

- On the commands generated from the API, a flag or credential whose value begins with `@` is read from a file (`--FLAG @./body.json`), and a JSON object of inputs can be piped on stdin instead of passed as flags. A piped key that no flag declares is sent in the request body; a command that sends no body leaves it out. The global options (`--base-url`, `--format` and the rest) are read exactly as written.
- A string in piped input that begins with `@` is read from a local file too. When you pipe content you did not write yourself (a fetched page, an API response, a file from elsewhere), pass `--no-stdin-files` so every piped value is sent as text.

## Scripting and agents

- Pass `--format toon` for token-efficient structured output: a uniform list collapses into one header plus a row per item, with a definitive `[N]` count. Use `--format json` when the output is fed to a JSON parser.
- Use `--max-items <count>` to bound paginated, streaming, and WebSocket commands before they fill the context, and `--transform <path>` (GJSON syntax, such as `data.#.id`) to keep only the fields you need.
- Endpoint commands never prompt, so they are safe to run non-interactively.
- Branch on the exit status rather than on stderr text: `0` success, `1` `error`, `2` `usage`, `10` `auth-failed`, `11` `not-found`, `12` `rate-limited`, `13` `client-error`, `14` `server-error`, `15` `connection-error`. A failed request repeats its class on stderr as a stable `code`, with a `hint` when there is a concrete next step; exit `2` is a plain message with no structured body, because the command never ran.
- A failed request prints a structured error to standard error — the API's `message`, a stable `code`, the HTTP `status`, the `requestId`, a `hint` where one applies, and the API's parsed JSON error under `body` — so pass `--format-error json` and read the fields rather than the text.
- Run `warp --help` or `warp <resource> --help` to discover commands and flags, and `man warp` for the full reference.

## Requirements

- None — the standalone binaries bundle their own runtime.

## Reference files

- [README.md](../../../README.md) — installation, every global flag, file arguments, and the rest of the CLI's documentation.
- [api.md](../../../api.md) — every API command with its flags and an example invocation.
- `man warp` — the installed manual, with a page per command.
