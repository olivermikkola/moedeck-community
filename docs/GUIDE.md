# MoE Deck guide

Settings, updates and how each agent behaves. To install, see the [README](../README.md).

## Terminal cockpit (`moedeck tui`)

The daemon is the backend; the PWA is the phone/desktop client. The same
daemon also has a terminal cockpit:

```bash
moedeck tui
```

`moedeck tui` attaches to an existing daemon on `MOEDECK_PORT`, or starts one if the
port is not already serving MoE Deck. It authenticates automatically through the
user-only `~/.config/moedeck/tui.token` written by the daemon; if that token is
stale it falls back to `MOEDECK_PASSCODE`, `auth.json`, or an in-TUI passcode
prompt. Set `MOEDECK_TUI_NO_SPAWN=1` to require an already-running daemon.

| Key | Action |
|---|---|
| `j` / `k`, `↑` / `↓` | move between threads |
| `/` | search threads live |
| `f` | cycle harness filter (All / Claude / AGY / Codex / OpenCode / Keel) |
| `Enter` | open thread and focus the composer |
| `i` | focus the composer |
| `n` | new thread with the selected harness/model |
| `h` / `m` | cycle harness / model |
| `M` | harness & model picker (shows provider URLs) |
| `Ctrl-P` or `:` | command palette |
| `a` | approvals (`y` allow once, `!` always, `n` deny) |
| `s` | cycle safety mode (safe / standard / yolo) |
| `x` | stop the current turn |
| `r` | refresh threads and conversation |
| `?` | key help |
| `q` / `Ctrl-C` | quit |

The TUI polls the same HTTP API as the PWA, so threads, approvals, models and
safety modes stay in sync between the terminal and the phone. Quitting the TUI
leaves the daemon (and the PWA) running.

## Configuration

All configuration is environment- or config-file-based; no flags required.

| Knob | Default | What it does |
|---|---|---|
| `MOEDECK_PORT` | `7770` | HTTP port the daemon binds on `0.0.0.0` |
| `MOEDECK_PASSCODE` | unset | Cockpit passcode. Overrides `auth.json`. **Every** non-public request needs a logged-in session cookie — tailnet/loopback peers included |
| `~/.config/moedeck/auth.json` | auto-created | `{ "passcode": … }` — a random passcode is generated on first start. It can be changed (`moedeck passcode <new>`) but not removed |
| `~/.config/moedeck/profiles.json` | auto-created | Extra per-harness account profiles; their isolated homes live in `~/.config/moedeck/profiles/<id>/` |

> **Bind notice:** MoE Deck listens on `0.0.0.0` so your phone can reach it. A passcode is always required, but access to the cockpit can allow commands to run as your user. Restrict network access to trusted devices; use an encrypted connection such as Tailscale rather than exposing the HTTP port to the public internet.

`moedeck --help` lists the options; `moedeck --version` prints the daemon version; `moedeck login <profile-id>` signs an extra account profile in.

## Background service

`moedeck install` writes a user service with *your* paths (no root needed):
`~/.config/systemd/user/moedeck.service` on Linux,
`~/Library/LaunchAgents/moedeck.plist` on macOS. It copies the binary to
`~/.local/bin/moedeck`, keeps your shell's `PATH` so the service finds the same
`claude`/`codex`/`agy` you can run, and carries `MOEDECK_PORT`/`MOEDECK_CONFIG_DIR`
if you set them. The passcode never goes into the service file.
`moedeck install --dry-run` prints the file without touching anything;
`moedeck uninstall` removes the service and keeps your chats and settings.
On Linux, `loginctl enable-linger $USER` keeps MoE Deck running after you log out.

## Claude app fallback

Send `/rc` in MoE Deck's phone composer, or open the harness selector → **Claude app ·
Remote Control**. MoE Deck starts a native Claude Remote Control terminal for the
chosen project and account, shows its connection link and native questions, and
keeps it running when the page closes. Use the Claude app's Code tab to connect.
See [the Remote Control guide](claude-remote-control.md) for permissions,
Stop, and verification limits.

## Updating MoE Deck from the app

A copy installed from a [release download](https://github.com/olivermikkola/moedeck-community/releases) can't update itself yet: **Check for updates** links to the releases page, and you replace the binary by hand (`moedeck install` again from the new download). The steps below apply to a source checkout.

Settings → **This app** shows the commit MoE Deck was built from. **Check for
updates** fetches `origin/main` of the source checkout and lists anything new.
**Update & restart** then:

1. checks out `origin/main` in a private worktree (`~/.config/moedeck/update/src`),
   so the branch you have checked out is never touched;
2. builds it with `nice -n 19` and two jobs (the target dir there is reused, so
   later updates are incremental; it takes a few hundred MB);
3. runs the new binary's `--version` before trusting it;
4. waits for working chats to finish (or **Restart now**);
5. keeps the running binary as `moedeck.prev` next to it, renames the new one into
   place, and re-execs in place with the same arguments and environment.

A failed build shows the compiler's last lines and leaves the running MoE Deck
alone. The source checkout defaults to the one MoE Deck was built from; set
`MOEDECK_SOURCE_DIR` to use another. To roll back by hand:
`mv ~/.local/bin/moedeck.prev ~/.local/bin/moedeck && systemctl --user restart moedeck.service`.

## Codex models and reasoning

The Codex picker reads the primary account's local `models_cache.json` under
`CODEX_HOME` (or `~/.codex`). Codex refreshes this catalog during normal use;
MoE Deck reads it again on bootstrap. Hidden entries are excluded. If the cache is
missing or invalid, only **Codex configured default** is offered. Additional
accounts may have different model access; this picker describes the primary
account's last refresh, not a live availability guarantee.

Model IDs pass through unchanged. Each model advertises its own effort choices;
**default** leaves `model_reasoning_effort` in Codex's configuration in control.
Explicit efforts are passed as the turn's `effort`. Safe mode uses
Codex's read-only sandbox, Standard uses workspace-write, and Yolo explicitly
bypasses approvals and sandboxing. Existing native thread labels read the latest
available `turn_context` from a bounded rollout tail, rather than guessing a model.

## Settings and iPhone installation

Open the conversation drawer → **Settings** to enable supported harnesses, manage
accounts, refresh native model lists, and add custom model IDs. Adding a harness
enables one of the five supported adapters; it does not install software on the
host or add arbitrary command adapters. Account authentication still uses the
harness's own sign-in flow on the computer.

Antigravity and OpenCode catalogs come from their native `models` commands, with
a 20-second timeout per command. The last good catalog is retained on failure;
Settings shows discovery errors and timestamps. Codex uses its primary account's
local cache. Claude uses stable CLI aliases. Model IDs are not rewritten for AGY,
OpenCode, Keel, or Codex. AGY's effort variants are selected by their exact
native IDs.

Keel is provider-configurable. Its picker ships with the local Ternary Bonsai
models (2B/4B/9B/27B on `127.0.0.1:8080`), Qwen 27B, Kat Coder on `:8085`, and
DeepSeek's API. **Bonsai 2 9B** is the default choice, so switching to Keel uses
the local server instead of silently falling back to a paid API. Add a custom
model in **Settings → Keel** to point at any OpenAI-compatible `/v1` endpoint:
set the model ID, display name, optional base URL, and an optional API-key
environment variable. The key itself stays in the MoE Deck daemon's environment;
MoE Deck passes it to Keel at spawn time and never writes it to `settings.json`.

For the installed iPhone app, use **HTTPS**, not an HTTP IP-address shortcut.
If Tailscale Serve is configured for MoE Deck, open its HTTPS `.ts.net` address in
Safari and choose **Share → Add to Home Screen**, with **Open as Web App** enabled
where offered. Re-create any older HTTP shortcut from the HTTPS address. Settings
reports connection, launch mode, service-worker readiness, and offers an update
check. HTTP over the tailnet still lacks the browser's secure-context PWA APIs.

Settings are stored in `~/.config/moedeck/settings.json` with a previous-version
backup on save. `MOEDECK_CONFIG_DIR` can isolate MoE Deck's configuration for testing.
This does not change where the harnesses keep their own credentials or sessions.

## Failed or stopped turns

MoE Deck keeps a harness's partial answer when the process fails and appends a clear
failure reason. Native terminal error events also mark a turn failed even if its
process exits with code zero. Autonomous sprints do not advance after these
failures or an explicit user cancellation. A successful answer merely quoting
“Stopped by user.” is not treated as cancellation.

Harness stderr is continuously drained while retaining only its last 16 KiB, so
large diagnostic output cannot fill the subprocess pipe or grow memory without
bound. Stdout decoding failures stop the run and surface an explicit error.

## Codex session continuity

Each Codex turn runs a private `codex app-server` and talks to it over JSON-RPC
on stdio. Replies stream into the phone as Codex writes them, and commands,
file edits, MCP calls, web searches and reasoning summaries appear in order as
they happen. When the turn completes, MoE Deck closes stdin and the server exits.

MoE Deck adopts the thread id from `thread/start` and uses `thread/resume` on later
turns. Follow-ups retain Codex's full native history instead of
starting a new session with only a short recap. A harness/account/workspace change
clears an adopted binding; a handoff carries the recent conversation context.
A failed native resume stays a visible error rather than silently starting over.

Safe runs Codex read-only and Yolo runs it with full access; neither asks.
Standard uses workspace-write with Codex's `on-request` policy: when Codex wants
to leave the sandbox (network, files outside the project), its request appears
as Allow/Deny in MoE Deck, and Codex waits for the answer. Requests MoE Deck has no UI
for are refused rather than left hanging.

## Claude and Antigravity session continuity

New MoE Deck threads adopt validated native UUIDs from Claude's `system/init` and
Antigravity's `init` event. Later turns use `--resume` or `--conversation`, so
the native harness retains the full conversation. Switching account, harness
or workspace clears that binding. Antigravity 1.5's nested `event` payloads
provide streamed text, tool progress and the final response/status.

## OpenCode permissions and history

Safe mode runs OpenCode with a temporary private server (`--standalone`) and
per-run native policies. Reads, globs and searches remain available; mutation,
shell, subagents and unknown tools are blocked before execution. Existing inline
tool denials remain enforced. This does not change the user's configuration or
the shared OpenCode service. OpenCode's tool events are progress/results and
never open retrospective Allow/Deny cards.

This policy path is verified with OpenCode 2.2.5. It uses OpenCode's
[native permission policies](https://opencode.ai/docs/policies), which run
after agent rules and saved approvals. Standard and Yolo retain the CLI's
configured permissions and auto mode; MoE Deck does not provide a native OpenCode
approval bridge in those modes.

OpenCode 2.x history reads the latest 400 native messages in chronological
order and reports omitted messages in `total_messages`/`truncated`. Gateway
failures, Stop and handoff messages remain visible alongside native history;
only matching copies and superseded streaming snapshots are omitted.

See [the harness verification results](harness-verification.md) for real
model runs, regression coverage and remaining verification limits.

## Keel native approvals

When Keel advertises `stdio-line-v1`, MoE Deck treats tool-call frames as progress
and opens its approval UI only for an explicit native `approval_request`.
Allow and Deny are forwarded to the same subprocess/run that requested them.
Always remembers the exact tool/target in MoE Deck and grants only the current native
call; it never widens that permission to every command of the same tool. Stale
decisions cannot write into a replacement run. Older Keel binaries
retain the legacy behavior until upgraded. MoE Deck Safe mode passes `--read-only`,
Standard passes `--safety-mode standard`, and Yolo passes `--yolo` to Keel.
