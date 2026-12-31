# Tramoya's architecture

[Español](ARQUITECTURA.md) · **English**

How Tramoya is built inside, for anyone who cannot see the code: the what and the why, without class names or code
paths, which change with every version. The short version, with what your IT department needs to know, is on the
website: [How it's built](https://tramoya.dev/en/how-its-built/).

## 1. Overview

Tramoya is a **local, single-person** application: a server that runs on the same computer as your projects and
serves the interface to your browser. It does not implement any AI model: it **launches Claude Code** (`claude`), one
per session, and adds tabs, panes, terminals, git, worktrees and a file explorer on top.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="img/diagramas/en/arquitectura-oscuro.svg">
  <img src="img/diagramas/en/arquitectura-claro.svg" alt="Tramoya's architecture: on your computer, the browser opens Tramoya on 127.0.0.1; Tramoya, a single process with a local key, launches Claude Code, git, gh and the terminals, and keeps its data in your folder. Another device, only if you turn it on, with a revocable token.">
</picture>

| Layer | Technology | Why |
|---|---|---|
| Server | .NET with Native AOT, ASP.NET Core Minimal API | One native binary, fast start, no runtime to install |
| Real time | Its own WebSocket | No dependencies; numbered events to reconnect |
| Data | SQLite | No external services: one file per user |
| Terminal | A real pseudoterminal (ConPTY on Windows) | nvim, colours and the Claude Code interface as they are |
| Interface | React, Vite, Tailwind CSS, zustand, xterm.js and Monaco | Light and fully bundled: nothing loads from a CDN |

It is not Electron or Tauri: they were ruled out to keep a single small process and use the browser you already have.

## 2. Claude Code sessions

Each session is a Claude Code process tied to a folder. It shows as a **chat**, as the **Claude Code view** or both,
and it stays alive even if you close its pane.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="img/diagramas/en/claude-code-oscuro.svg">
  <img src="img/diagramas/en/claude-code-claro.svg" alt="How Tramoya talks to Claude Code: the chat goes over stream-json with one claude -p process per session; the Claude Code view, over a real terminal and its hooks; relays, over the tramoya MCP, with two tools that only propose; once sent, the relay reaches the target session as one more message.">
</picture>

- **The chat** talks to `claude -p` over Claude Code's JSON protocol (`stream-json`), one line at a time, never by
  reading text with regular expressions. Permissions arrive as protocol messages and are answered from the
  interface. If the process dies, it is picked up again with `--resume`.
- **The Claude Code view** is the interactive program in a pseudoterminal. Its state (thinking, waiting for
  permission, done) arrives through Claude Code's HTTP **hooks**, only on the computer itself and without deciding
  anything for you.
- **Your extensions** (hooks, skills, plugins and MCP servers) work just as they do outside Tramoya: they are added to
  Tramoya's, not replaced.
- **The Claude Code version.** Each Tramoya version declares a minimum and a tested one. It never blocks: a newer one
  works and the *Health* panel says so. Every week, CI checks that the latest Claude Code accepts every option Tramoya
  uses.
- **When Tramoya restarts**, tabs come back, and the ones that were halfway through are marked as interrupted so you
  decide whether to resume them.

## 3. Accounts and shared history

An account is a Claude Code configuration folder with its own sign-in. Each session starts Claude Code with its
account's folder, and you switch it whenever you want; **Tramoya never switches accounts on its own** or reads tokens
or credentials. Conversations are shared between accounts through folder links, so a session can carry on in another
account without losing its history. Usage warnings are per account.

## 4. Teams and relays between sessions

Several sessions can form a **team** with roles (for example, one analyses and another builds). A session proposes a
message for another through a small MCP server of Tramoya's own: it only listens on the computer itself, asks for a
different key for each session and has two tools, `equipo` and `proponer_relevo`. A proposal is only a draft:
**nothing is sent until you click**. Once sent, the relay reaches the target session as one more message, through
the chat or pasted into the Claude Code view: the MCP only carries the proposal.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="img/diagramas/en/relevos-oscuro.svg">
  <img src="img/diagramas/en/relevos-claro.svg" alt="A relay between sessions: one session proposes a message for another, it waits as a draft and you decide whether to send, edit or discard it; the reply comes back through you too.">
</picture>

## 5. Real time

The interface receives events from sessions, git and terminals over its own WebSocket. Each event carries a sequence
number: if the connection drops, the interface reconnects and asks for what it missed, without reloading.

## 6. Git, worktrees and checkpoints

- **Checkpoints.** Before each chat turn, Tramoya saves a snapshot of your files with git, in refs of its own that do
  not touch your branches or your history. You can put the files back as they were before any message.
- **Worktrees.** A session can work in a git worktree, a copy of the repository with its own branch, next to yours.
  Your copy is left alone, and the pull request is opened from Tramoya with `gh`.
- **Diffs and review.** Changes are shown per file and per turn, with line comments.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="img/diagramas/en/ciclo-sesion-oscuro.svg">
  <img src="img/diagramas/en/ciclo-sesion-claro.svg" alt="The session cycle: message, checkpoint before the turn, permission with the diff, review with line comments, and commit or pull request. The files can always go back to before any message.">
</picture>

## 7. Security

- **Where it listens.** By default, only on `127.0.0.1`.
- **Four barriers** on every request: the connection and the host name have to be local (against *DNS rebinding*),
  the origin is checked (against CSRF and WebSocket hijacking), it needs the **local key** (a cookie you only get
  through a one-time link from the shortcut or the tray) and, without it, the request is refused.
- **Access from another device**, optional: one access per device, with a name, an expiry date and revocation, which
  can only be created on the computer itself, and optional HTTPS (your own certificate, Tailscale's or a self-signed
  one).
- **No telemetry.** The only thing Tramoya sends on its own is the daily version check with GitHub, which can be
  turned off. The full list is in the [privacy page](https://tramoya.dev/en/privacy/), and how to report an issue, in
  [SECURITY.md](SECURITY.md).

## 8. Processes and platforms

- **Child processes.** Claude Code, git and the terminals are child processes of Tramoya. On Windows they run in a
  group that closes with Tramoya; on macOS and Linux, Tramoya keeps track of its children and, after a crash, the next
  start closes any that are left.
- **Windows, macOS and Linux**, on x64 and ARM64, with the same native binary for each. A platform layer handles what
  changes between systems: paths, shells, the recycle bin, the folder picker and opening in the file manager.
- **The tray icon** is Windows only. On all three systems, Tramoya can start at sign-in, without being a system
  service.

## 9. Data

- All state is in an **SQLite** database in your data folder: tabs, workspaces, settings, accounts, usage and the
  event log.
- **Migrations at start-up**, which only add: a new version never deletes anything.
- **Backups:** a daily one, another before each update and the ones you make by hand; they are checked when made and
  restored from the interface.
- **The log** records what happened (sessions, permissions, accounts, accesses), never the content of the messages,
  and is purged after 90 days.

## 10. Deployment

Each version is published in this repository with packages for each system and architecture, compiled with Native
AOT and tested in CI, plus `SHA256SUMS.txt`. It installs with one command, with Scoop or Homebrew, or by unpacking the
package, without administrator rights. The packages **are not signed yet** (that takes a paid certificate): check the
SHA-256 checksum.

## 11. Quality

- Tests for the server, the interface and end to end in a real browser, on Windows, Ubuntu and macOS.
- AA contrast in the themes, and the interface and documentation in Spanish and English.
- Tramoya is built with Tramoya: each new version is written from Tramoya, with several sessions passing work to
  each other through relays.

The architecture decisions, one per line, and what Tramoya does not do yet are in
[How it's built](https://tramoya.dev/en/how-its-built/#7-the-decisions).
