# Secret Handoff

**Secret Handoff lets an AI coding agent run a command that needs an API key, token, or password without the agent ever being given the value.** The agent names the secrets and the program it wants to run. You type the values into a masked local Windows dialog that shows the exact executable, arguments, and working directory, then approve or cancel. Only that newly started process receives the values, as environment variables. Its stdout and stderr return to the agent unchanged.

This avoids the usual workarounds: pasting keys into chat, setting them in the agent's shell, keeping them in `.env` files the agent can read, or storing them in user-wide environment variables. It works with any CLI, SDK-based script, or executable and with any secret provider, and it stores nothing.

![Secret Handoff approval dialog showing the program, working directory, separate arguments, and two masked secret fields](docs/images/approval-dialog.png)

## Why?

Coding agents such as Codex or Claude Code increasingly run CLIs and scripts on your behalf. Many of those commands need credentials. The common options all expose the value to the agent or to more places than necessary:

| Workaround | Problem |
| --- | --- |
| Paste the key into chat | It becomes part of the conversation transcript and model context. |
| `$env:KEY = '...'` / `export KEY=...` in the agent's shell | The agent sees the command, and the value can end up in logs or shell history. |
| `.env` file in the project | The agent can read it, and it can be committed by mistake. |
| Persistent user or system environment variable | Every process you start inherits it. |

With Secret Handoff, the value goes from your keyboard into the one process you approved. Vault CLIs such as `op run`, `doppler run`, or `aws-vault exec` are tied to their provider; Secret Handoff is provider-independent and can also be used to hand such a CLI its own access token.

## Use cases

- Let an agent run a cloud, Git hosting, or package registry CLI that reads a token from an environment variable.
- Start a Python or Node.js script that uses an SDK with an API key.
- Let an agent retrieve a credential it needs for an authorized task through a password manager CLI (a 1Password CLI handoff has been tested).

## Features

- Local approval dialog showing the executable, each argument separately, the working directory, and the requested secret names.
- Masked input; values are preserved exactly and never placed in command arguments, request metadata, or launcher diagnostics.
- Secrets are passed only to the new process's environment, together with a documented allowlist of ordinary runtime variables. The caller's and user/system environments are not modified; nothing is persisted.
- No shell evaluation or PATH lookup: explicit executable path, separate arguments.
- Target stdout and stderr pass through unchanged, with documented launcher exit codes.
- Cancel before approval starts nothing; local Stop ends the direct target. Independent requests can run concurrently.
- Per-user installer or portable ZIP, plus an instruction-only agent skill.

## Install

Download `SecretHandoff-<version>-win-x64-Setup.exe` (per-user installer) or the portable ZIP from the [latest release](https://github.com/JustUndef/secret-handoff/releases/latest) and verify it against `SHA256SUMS.txt`. Packages are unsigned, so Windows may show an unknown publisher or SmartScreen warning. Details are in [RELEASING.md](RELEASING.md). Windows 11 x64 is the supported baseline; release packages include .NET.

## Limits

The receiving program is trusted. It can disclose its input, and its output may contain sensitive data. The launcher is not an isolation boundary against malicious recipients or sufficiently privileged same-user programs. Clipboard history and OS memory copies are outside its control. The entered access secret and the returned result are different things; the launcher itself neither prints nor stores the entered secret.

The direct target is awaited without a fixed runtime limit. The window closes automatically when it finishes. Local Stop or closing the running window stops only that direct target. Descendants manage their own lifetime; stopping the agent or terminating the launcher does not guarantee task cancellation.

## Direct use

Use the installed absolute EXE path or a reviewed portable build. All arguments below are metadata; enter values only in the dialog.

```powershell
& "$env:LOCALAPPDATA\Programs\Secret Handoff\SecretHandoff.exe" --secret API_TOKEN --description 'Access for the approved operation' --working-directory 'D:\Projects\Example' -- 'C:\Tools\Worker.exe' --mode fetch
$LASTEXITCODE
```

For an SDK-based script, use its interpreter's explicit EXE path and script arguments. The launcher does not evaluate shell commands or substitute secrets into arguments. Stdin is NUL; the operation must not require further terminal interaction.

Run standalone `--help` to check the build. The current help contains `Output contract: passthrough`. Older builds discard output and do not implement this workflow. The retired `--watch-caller` and `--watch-parent` options now fail validation rather than silently changing behavior.

Exit codes: 0 completed, 2 locally cancelled, 5 invalid request, 6 start failed, 7 target failed, 8 internal error, 9 direct-target stop unconfirmed. The target's numeric exit code is mapped to 0/7. Target failure output is still returned. No completion banner is added to stdout/stderr.

The target receives ordinary runtime configuration (documented in [ARCHITECTURE.md](ARCHITECTURE.md)) plus the entered values; arbitrary ambient credentials are not copied. Explicit filesystem paths may use ordinary links or mapped drives. Path validation is not proof of trusted code.

## Agent skill

Install the [description-only skill](skills/secret-handoff/SKILL.md) separately following its [setup instructions](skills/secret-handoff/references/setup.md). For Claude Code, copy the `skills/secret-handoff` folder to `~/.claude/skills/secret-handoff`. The EXE contains the application behavior; no runtime module or request file is needed. Skill discovery and application installation are separate.

## Current contract

The owner's clarified scope is in [PRODUCT-CONTRACT.md](PRODUCT-CONTRACT.md). The October 29, 2026 scope reset replaces mandatory supervision and discarded output. Earlier architecture and test records are retained under [docs/history](docs/history), not as current instructions.

## Build and test

The core workflow passed human-assisted synthetic handoff and preapproval cancellation checks on October 30, 2026. Masking and recipient visibility were confirmed locally. The revised automated suite, packaged integration tests, and silent installer/update checks also passed; see [TESTING.md](TESTING.md) for evidence and limits. Older installations must be updated or replaced by a reviewed portable build before using output passthrough.

Windows 11 x64 and the .NET SDK selected by global.json are the supported development baseline. Portable ZIP and per-user installer instructions are in [RELEASING.md](RELEASING.md).

```powershell
.\scripts\Build-Prototype.ps1
.\scripts\Test-Skill.ps1
```

The custom suite uses local synthetic programs and fixed pass/fail reports. `dotnet test` does not run it. Current evidence and outstanding checks are in [TESTING.md](TESTING.md); no real services or accounts are used in development tests.

For a human synthetic test, invoke the built EXE directly with `--secret EXAMPLE_API_TOKEN --secret SECOND_SECRET -- <absolute SyntheticProbe.exe> exchange`. Enter `synthetic-demo-one` and `synthetic-demo-two` in the respective local fields. Expected stdout is `synthetic-result-credential`, stderr is `synthetic-diagnostic`, and launcher exit code is 0. These public fixtures do not represent real secrets.

Optional metadata-only JSON remains supported through `--request ABSOLUTE_PATH`; no arguments opens a file picker. The compatibility script `scripts/Invoke-Handoff.ps1` simply invokes this mode. It is not needed by agents.

See [CONTRIBUTING.md](CONTRIBUTING.md) and [SECURITY.md](SECURITY.md). Source is MIT licensed.
