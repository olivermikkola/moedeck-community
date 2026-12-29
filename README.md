<p align="center">
  <img src="assets/icons/icon-512.png" alt="MoE Deck" width="88">
</p>

<h1 align="center">MoE Deck</h1>

<p align="center">
  <a href="LICENSE.md"><img alt="License: FSL-1.1-ALv2" src="https://img.shields.io/badge/license-FSL--1.1--ALv2-blue"></a>
  <img alt="Rust" src="https://img.shields.io/badge/built%20with-Rust%20stable-DEA584?logo=rust">
  <img alt="Status: alpha" src="https://img.shields.io/badge/status-alpha-orange">
</p>

**Steer your coding agents from your phone, a browser or the terminal.** MoE Deck
is one small Rust program that runs on your own computer and puts Claude Code,
Codex, Antigravity, OpenCode, [Keel Code](https://github.com/olivermikkola/keel-code),
Cursor Agent and Grok Build in one list. It uses the agents you already have
installed. No account and no cloud service.

<p align="center">
  <img src="docs/images/return-overview.png" alt="MoE Deck on a phone, listing the conversations that need attention" width="300">
</p>

## What it does

- **One list of conversations.** It finds sessions you started elsewhere, and shows which ones need you, changed or are still working.
- **Switch agents mid-task.** Hand the context to another agent, or ask one for a second opinion on the diff.
- **Answer approvals from your phone.** This works for Keel and Codex. The other agents follow their own permission settings.
- **Look at the work.** Diffs, pull requests, CI status, images, and a preview of your local dev server.
- **Keep tasks apart.** Give a task its own Git worktree. That separates files and branches; it is not a security sandbox.
- **Plan ahead.** [Schedule recurring work](docs/GOALS_AND_SCHEDULER.md) and [get webhooks](docs/webhooks.md) when something finishes or stalls.

## Before you start

MoE Deck can run commands as you, so treat access to it like access to your
computer. It listens on all network interfaces so your phone can reach it, and
always asks for a passcode. Use a private network such as Tailscale, and never
open its port to the internet. Details: [SECURITY.md](SECURITY.md).

## Download

Linux builds (x86-64, any distribution) are on the
[releases page](https://github.com/olivermikkola/moedeck-community/releases) with
SHA-256 checksums. macOS downloads are paused while the release process is fixed;
on a Mac, build from source.

```bash
tar xzf moedeck-*.tar.gz
cd moedeck-*/
./moedeck install      # runs it in the background, prints a pairing link and passcode
```

## Quickstart (build from source)

You need stable Rust from [rustup](https://rustup.rs), on Linux or macOS.

```bash
git clone https://github.com/olivermikkola/moedeck-community.git
cd moedeck-community
cargo build --release
./target/release/moedeck install
```

Then open `http://<your-computer>:7770` on your phone, or run `moedeck` for the
terminal version. `moedeck pair` shows the pairing link again, and
`moedeck uninstall` removes the service but keeps your chats and settings.

To install it as an iPhone app you need an HTTPS address, for example from
Tailscale Serve: [how to](docs/GUIDE.md#settings-and-iphone-installation).

## More

- [Guide](docs/GUIDE.md): settings, terminal keys, updating, and how each agent behaves
- [Cursor](docs/cursor.md), [Grok](docs/grok.md) and [Claude Remote Control](docs/claude-remote-control.md) setup
- [What has been tested with each agent](docs/harness-verification.md)
- [Vision](VISION.md) and [architecture](ARCHITECTURE.md)

## Development

```bash
cargo test
cargo clippy --all-targets -- -D warnings
cargo fmt --all --check
```

CI is started by hand, so run these before opening a pull request. See
[CONTRIBUTING.md](CONTRIBUTING.md).

## License

[Functional Source License 1.1, Apache 2.0 future license](LICENSE.md)
(FSL-1.1-ALv2). In plain words:

- **Free to use** for yourself or your company, to read, change and share,
  and for non-commercial education and research.
- **Not allowed:** offering MoE Deck, or something substantially similar
  built from it, as a competing commercial product or service.
- **Every release becomes Apache-2.0** (fully open source) two years after it
  is published.

The license text is the authority; this summary is not legal advice.
