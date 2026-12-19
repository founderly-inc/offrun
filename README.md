<p align="center">
  <a href="https://offrun.dev/?utm_source=github&utm_medium=referral&utm_campaign=repo-2026-12"><img src="assets/offrun.png" alt="Offrun: run and manage AI agents for all your work. Claude Code, Codex, Antigravity (Agy), Grok, Muse Code, Kimi Code, and OpenCode side by side." width="800"></a>
</p>

# Offrun

Run and manage AI agents for all your work. Offrun is a free desktop workspace that runs Claude Code, Codex, Antigravity (`agy`), Grok, Muse Code, Kimi Code and OpenCode side by side on your own subscriptions with zero markup. Use it on any folder of documents, spreadsheets, decks or code, with isolated git worktrees for coding tasks, multi-account limit failover, cross-agent review, 1,400+ connected apps and local schedules.

**[Download Offrun](https://offrun.dev/download/?utm_source=github&utm_medium=referral&utm_campaign=repo-2026-12)** · [Docs](https://offrun.dev/docs/) · [Playbooks](https://offrun.dev/playbooks/) · [Blog](https://offrun.dev/blog/) · [Changelog](CHANGELOG.md) · [Report a bug](https://github.com/founderly-inc/offrun/issues/new/choose)

This repository holds Offrun's release notes, its issue tracker and its discussions. The app's source code is not public.

## Download

| System | Build |
| --- | --- |
| Mac with Apple silicon (M1 or newer), macOS 14 or later | Everything. Notarized by Apple. On-device dictation and meetings need macOS 26. |
| Mac with an Intel processor, macOS 14 or later | Agents, memory and Connectors. No dictation or meetings. |
| Windows 10 or 11, 64-bit (beta) | Setup .exe, signed by Founderly, Inc. Installs without administrator rights. Optional dictation via `agy` (sends voice to Google). No Meetings. |
| Linux, x64 and ARM64 (beta) | .deb for Ubuntu 22.04 or later and Debian 12 or later, or an AppImage. Optional dictation via `agy` (sends voice to Google). No Meetings. |

Every build, its size and its SHA-256 checksum are on the [download page](https://offrun.dev/download/?utm_source=github&utm_medium=referral&utm_campaign=repo-2026-12). The Windows and Linux betas do not update themselves yet; download the new version from the same page.

## What it does

- **Seven agents, one workspace.** Run Claude Code, Codex, Antigravity (`agy`), Grok, Muse Code, Kimi Code and OpenCode side by side on your computer, signed in with the subscriptions or API accounts you already have and zero token markup. [Supported agents](https://offrun.dev/docs/agents/)
- **Built for code and everything else.** Open any folder of docs, spreadsheets, decks, notes or repositories. Coding tasks can each run in their own git worktree and branch so parallel agents never overwrite each other's files. [Projects and worktrees](https://offrun.dev/docs/worktrees/)
- **Usage tracking and automatic limit failover.** Add multiple logins per agent. When one hits its usage limit, the chat switches to the next login or hands the full conversation to another signed-in agent. [Accounts and limits](https://offrun.dev/docs/limits/)
- **A second opinion before you accept.** Pair any agent with a reviewer from another lab, such as Codex auditing Claude Code. The reviewer inspects the diff and reports inline findings; it never edits code, commits or sends on its own. [Peer review](https://offrun.dev/docs/review/)
- **1,400+ connected apps and local schedules.** Connect Gmail, Slack, Stripe, GitHub, Notion, Google Search Console and more with per-action permissions. Run up to 100 local scheduled tasks; agent-drafted schedules stay off until you turn them on.
- **Computer use, built-in browser and shared memory.** Let agents operate desktop apps or the built-in browser while you watch and click Take over anytime. Shared local memory and instruction files (`CLAUDE.md`, `AGENTS.md`, `GEMINI.md`) carry across every agent. On Apple silicon Macs running macOS 26, on-device dictation (verbatim, never composes or rewrites text) and meeting transcription run locally with zero audio uploaded.

## Getting started

1. Install at least one agent CLI, such as Claude Code, Codex or Antigravity (`agy`), and sign in to it with your own account. Offrun does not include them.
2. [Download Offrun](https://offrun.dev/download/?utm_source=github&utm_medium=referral&utm_campaign=repo-2026-12) and open it.
3. Create your free Offrun account (Google, or email and a password).
4. Offrun lists the agents it finds on your computer. Open any project folder and start a chat.

The full walk-through is in [Install](https://offrun.dev/docs/install/), [Connect your agents](https://offrun.dev/docs/connect-agents/) and [Your first chat](https://offrun.dev/docs/first-chat/).

## Questions

**Is Offrun open source?** No. This repository is where releases are announced and where you can report bugs and ask questions. The app itself is closed source.

**What does it cost?** Free on desktop ($0, no card required), including free limited connector credits. Your agents are billed by their own providers on your own plans or API keys, with zero markup. Paid plans for Offrun Cloud and native mobile apps are coming soon.

**Do I need to be a developer?** No. You can run agents on any folder of documents, spreadsheets, decks or notes and connect 1,400+ apps. If you also write code, Offrun adds isolated git worktrees and line-numbered diffs automatically.

**Where does my code and data go?** Code, files, chats and project memory stay local on your computer. Prompts and attached files go from your computer to the provider of the agent you chose, under your own account. Offrun has no server in that path. Details: [Privacy and data](https://offrun.dev/docs/privacy-and-data/) and the [Privacy Policy](https://offrun.dev/privacy/).

**How does it compare with other apps?** See [Offrun vs Conductor](https://offrun.dev/compare/conductor/) and [11 parallel AI coding agent apps compared](https://offrun.dev/compare/).

## Help and feedback

- **A bug:** [open an issue](https://github.com/founderly-inc/offrun/issues/new/choose). Please remove emails, tokens and repository names from anything you paste.
- **A question or an idea:** [start a discussion](https://github.com/founderly-inc/offrun/discussions).
- **A security problem:** see [SECURITY.md](SECURITY.md). Please do not open a public issue.
- **Anything else:** [hello@offrun.dev](mailto:hello@offrun.dev).

## Playbooks and guides

- [Build a SEO/AEO agent with Offrun](https://offrun.dev/playbooks/build-seo-aeo-agent/)
- [Let Offrun fill your job applications](https://offrun.dev/playbooks/apply-for-jobs/)
- [Run parallel AI agents on Windows and Linux](https://offrun.dev/blog/parallel-agents-windows-linux/)
- [Run coding agents in parallel without collisions](https://offrun.dev/parallel-coding-agents/)
- [Run multiple Claude Code accounts on one computer](https://offrun.dev/multiple-claude-code-accounts/)
- [Use Claude Code and Codex together](https://offrun.dev/claude-code-and-codex/)

Use of Offrun is covered by its [Terms of Service](https://offrun.dev/terms/). © 2026 Founderly, Inc.
