# Tramoya

[Español](README.md) · **English**

Tramoya is a local web interface for working with several Claude Code sessions at once: tabs and panes, several
accounts, worktrees, change review and an event log. It runs on your computer (it only listens on `127.0.0.1`) on
Windows, macOS and Linux.

![Four Claude Code sessions in a Tramoya grid](img/tramoya.en.png)

Documentation, release notes and videos of how it is used: **[tramoya.dev](https://tramoya.dev/en/)**.

Independent project, not affiliated with Anthropic. Claude and Claude Code are trademarks of Anthropic.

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

## The code

This repository holds the **downloads** and receives the **feedback**. Tramoya's source code is private, for now.

## Is Tramoya useful to you?

Give it a [star](https://github.com/tramoya-dev/releases) on GitHub or
[tell me how it is going](https://github.com/tramoya-dev/releases/issues/new?template=comentarios.yml) (or with
**Tell me how it’s going** in *About*). I’ll buy my own beer 🍺

## License

Proprietary software, free to use: you can use it freely, but not redistribute it modified or decompile it. The full
text is in the [license](https://tramoya.dev/en/license/) and in `LICENSE.txt` inside every package; the open-source
components it includes and their licenses, in `THIRD-PARTY-NOTICES.txt`, next to it.

© 2026 Ing. Hugo Valer Rojas · [Code of conduct](CODE_OF_CONDUCT.md)

Made by El Gato Original. Built with Tramoya since v0.2.0.
