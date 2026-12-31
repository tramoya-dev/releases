# Tramoya

[Español](README.md) · **English**

Tramoya is a local web interface for working with several Claude Code sessions at once: tabs and panes, several
accounts, worktrees, change review and an event log. It runs on your computer on Windows, macOS and Linux (macOS is checked in CI, not yet on a real Mac). By default it only listens on
`127.0.0.1`; access from other devices is optional, with accesses you can revoke.

Your accounts, kept apart: personal, work, client. Each session uses the one you choose; Tramoya does not switch accounts unless you decide to.

![Four Claude Code sessions in a Tramoya grid](img/tramoya.en.png)

Documentation, release notes and videos of how it is used: **[tramoya.dev](https://tramoya.dev/en/)**.

Independent project, not affiliated with Anthropic. Claude and Claude Code are trademarks of Anthropic.

The only official sources of Tramoya are tramoya.dev and the GitHub repositories tramoya-dev/releases,
tramoya-dev/scoop-bucket and tramoya-dev/homebrew-tap. Tramoya has no other websites.

## Install

You need [Claude Code](https://docs.claude.com/claude-code) installed and signed in.

**Windows** (PowerShell, no administrator rights):

```powershell
irm https://github.com/tramoya-dev/releases/releases/latest/download/Instalar-Tramoya.ps1 -OutFile $env:TEMP\Instalar-Tramoya.ps1
powershell -NoProfile -ExecutionPolicy Bypass -File $env:TEMP\Instalar-Tramoya.ps1
```

**macOS and Linux**:

```bash
curl -fsSL https://github.com/tramoya-dev/releases/releases/latest/download/install.sh | bash
```

**Scoop** (Windows):

```powershell
scoop bucket add tramoya https://github.com/tramoya-dev/scoop-bucket
scoop install tramoya
```

**Homebrew** (macOS and Linux):

```bash
brew install tramoya-dev/tap/tramoya
```

**By hand**: download the package for your system from [Releases](https://github.com/tramoya-dev/releases/releases),
check it against `SHA256SUMS.txt` and follow the [installation guide](https://tramoya.dev/en/installation/).

## Report a bug or suggest an idea

The easiest way is **Send feedback** in Tramoya (the speech bubble in the status bar, `Ctrl+K` or *About*): it adds
the version and the system, can attach the last lines of the log and shows you **exactly** what will be sent, with
your user folder replaced and no tokens. You can also
[open an issue](https://github.com/tramoya-dev/releases/issues/new/choose) here.

**Do not paste tokens, `.credentials.json`, or private paths or data.** A security issue does not go in an issue:
read [SECURITY.md](SECURITY.md).

## Contact

For anything that should not be public, write to [hola@tramoya.dev](mailto:hola@tramoya.dev). Security issues have
their own channel in [SECURITY.md](SECURITY.md).

## How it works

Every message leaves a checkpoint before the turn, you see the diff before accepting and you can go back whenever you like:

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="img/diagramas/en/ciclo-sesion-oscuro.svg">
  <img src="img/diagramas/en/ciclo-sesion-claro.svg" alt="The cycle of a session: message, checkpoint before the turn, permission with the diff, review with line comments, and commit or pull request. You can always put the files back as they were before any message.">
</picture>

The sessions in a team propose work to each other with relays, but nothing is sent unless you decide so:

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="img/diagramas/en/relevos-oscuro.svg">
  <img src="img/diagramas/en/relevos-claro.svg" alt="A relay between sessions: one session proposes a message for another, it waits as a draft and you decide whether to send, edit or discard it; the answer comes back to you.">
</picture>

Everything runs on your machine, in a single process:

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="img/diagramas/en/arquitectura-oscuro.svg">
  <img src="img/diagramas/en/arquitectura-claro.svg" alt="Tramoya architecture: on your machine, the browser opens Tramoya on 127.0.0.1; Tramoya, a single process with a local key, launches Claude Code, git, gh and the terminals, and keeps its data in your folder. Another device only if you turn it on, with a revocable token.">
</picture>

And this is everything that leaves it:

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="img/diagramas/en/que-sale-oscuro.svg">
  <img src="img/diagramas/en/que-sale-claro.svg" alt="What leaves your machine: automatically, the daily version check to GitHub (can be turned off) and the pull request status with gh; only when you ask, cloning, pushing a branch, creating or merging a PR, sending feedback and updating; Claude Code talks to Anthropic directly. No telemetry.">
</picture>

## How it's built

One native process (.NET with Native AOT) that serves the interface, built with React, to your browser; the data, in
an SQLite database in your user folder. No Electron and no runtime to install. How it talks to Claude Code, security
and what your IT department needs to know are in [How it's built](https://tramoya.dev/en/how-its-built/), and the
detail, in the [architecture](ARCHITECTURE.md).

This repository holds the **downloads** and receives the **feedback**. Tramoya's source code is private, for now.

## Is Tramoya useful to you?

Give it a [star](https://github.com/tramoya-dev/releases) on GitHub or
[tell me how it is going](https://github.com/tramoya-dev/releases/issues/new?template=comentarios.yml) (or with
**Tell me how it’s going** in *About*). I’ll buy my own beer 🍺

## License

Proprietary software, free to use: you can use it freely, but not redistribute it modified or decompile it. The full
text is in the [license](https://tramoya.dev/en/license/) and in `LICENSE.txt` inside every package; the open-source
components it includes and their licenses, in `THIRD-PARTY-NOTICES.txt`, next to it.

© 2026 Hugo Carlos Valer Rojas · [Code of conduct](CODE_OF_CONDUCT.md)

Made by [Hugo Valer](https://github.com/hvaler), El Gato Original. Built with Tramoya since v0.2.0.
