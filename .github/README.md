# Zed Claude Code Plus

[![Latest release](https://img.shields.io/github/v/release/Shawdown/zed-claude-code-plus?label=release)](https://github.com/Shawdown/zed-claude-code-plus/releases/latest)
[![Upstream sync](https://github.com/Shawdown/zed-claude-code-plus/actions/workflows/claude_plus_upstream_sync.yml/badge.svg)](https://github.com/Shawdown/zed-claude-code-plus/actions/workflows/claude_plus_upstream_sync.yml)
[![Release](https://github.com/Shawdown/zed-claude-code-plus/actions/workflows/claude_plus_release.yml/badge.svg)](https://github.com/Shawdown/zed-claude-code-plus/actions/workflows/claude_plus_release.yml)

A fork of the [Zed](https://github.com/zed-industries/zed) editor (Rust) that makes Claude Code a first-class agent in Zed's Agent Panel. It shows what the terminal app and the VS Code extension show but stock Zed does not: plan usage limits, prompt cache state, background tasks, message editing and more.

<p>
  <img src="claude-plus/screenshots/plan-usage-and-background-tasks.png" alt="Agent Panel composer with the usage tooltip open: context window, cost, session and weekly plan limits with reset times; a background task and a running command with a Run in background link" width="560">
  <br>
  <img src="claude-plus/screenshots/prompt-cache.png" alt="Composer prompt cache indicator with the tooltip: prompt cache warm, about 60 min left" width="560">
</p>

It is the UI half of a pair. The agent half is [claude-agent-acp-plus](https://github.com/Shawdown/claude-agent-acp-plus), a fork of the [Agent Client Protocol](https://agentclientprotocol.com) adapter that runs Claude Code. The two talk over ACP extensions that each side advertises, so either one still works with the stock version of the other.

```
Zed Claude Code Plus  <── ACP (JSON-RPC over stdio) ──>  claude-agent-acp-plus  ──>  Claude Agent SDK / Claude Code
 (this repo, Rust UI)       + claudeCodePlus extensions     (TypeScript adapter)
```

## Features

**Agent thread**
- Edit an earlier message and continue from there (the adapter rewinds the conversation).
- `/clear`, `/reset` and `/new` open a fresh thread for the same agent and keep the thread title.
- Markers on the thread scrollbar for your prompts and Claude's final answers, with a preview on hover.
- Per-thread toggle to expand thinking blocks.
- Message and reply times on hover; last interaction time in thread history.

**Usage and cost visibility**
- Plan usage limits (session and weekly) in the composer as a usage ring and in the context usage tooltip.
- Prompt cache status indicator, matching the VS Code extension.

**Background work**
- **Run in background** for long Bash, PowerShell and Agent tool calls.
- Background task counter in the composer with a list to inspect, stop and jump to tasks.

**Editor**
- Git merge and cherry-pick UI with conflict counts.
- Toggle wrapping of agent terminal commands; settings to hide message editor controls.
- Open tool call locations that have no text buffer, such as images.
- Dock panel sizes shared across projects; paste project panel entries into other projects.

## Install (Windows)

Download `install-zed-claude-code-plus.cmd` from the [latest release](https://github.com/Shawdown/zed-claude-code-plus/releases/latest) and run it, or run the `.exe` installer from the same page. The app updates itself from this repository's releases.

Then install [claude-agent-acp-plus](https://github.com/Shawdown/claude-agent-acp-plus#install) and pick **Claude Code Plus** in the Agent Panel.

## How the fork is maintained

- **Upstream tracking:** a daily GitHub Actions workflow merges each new upstream Zed release into `claude-plus` through an auto-merged pull request. Conflicts in known fork-owned files resolve to the fork's version; any other conflict is reported with the list of files and the exact commands to merge by hand.
- **Releases:** each merge bumps `.github/claude-plus/VERSION` (`<zed version>-plus.<n>`), which builds and publishes a Windows release with notes from [`RELEASE_NOTES.md`](claude-plus/RELEASE_NOTES.md). A newer build cancels an older one still in progress.
- **Small diff on purpose:** agent features turn on only when the agent advertises them, so stock agents keep working, and changes stay inside Zed's existing UI code to keep upstream merges cheap.

## Building from source

Follow Zed's [build guide for Windows](https://github.com/zed-industries/zed/blob/main/docs/src/development/windows.md) (or [macOS](https://github.com/zed-industries/zed/blob/main/docs/src/development/macos.md), [Linux](https://github.com/zed-industries/zed/blob/main/docs/src/development/linux.md)) on the `claude-plus` branch.

## License

Same as upstream Zed: GPL-3.0-or-later, with Apache-2.0 components where marked. See [LICENSE-GPL](../LICENSE-GPL) and [LICENSE-APACHE](../LICENSE-APACHE). Not affiliated with Zed Industries or Anthropic.
