# Agent Harbor

Agent Harbor is a Windows desktop app for running coding agents side by side.
Claude Code, Codex, Gemini CLI, Qwen Code, GitHub Copilot CLI and OpenCode each
open in their own real terminal window, grouped into workspaces, with saved
accounts, shared MCP servers and skills, and messaging between agents. A board
per workspace shows every task, locks files and has finished work checked, so
agents do not work against each other.

Version 1.0 is a full rewrite in native Rust. The window and the engine run in
one process, and it uses almost no CPU while nothing happens. Themes: Folio,
Sakura and your own.

This repository only hosts the installers. The source code is not public.

## Download

Get the latest `Agent-Harbor-Setup-<version>-x64.exe` from
[Releases](https://github.com/MEzombiOfficial1/agent-harbor/releases/latest).

## Install

Run the installer and pick a folder. The installer is not code-signed yet, so
Windows may say "Windows protected your PC". Click **More info**, then
**Run anyway**.

The app finds agent tools you already have. Missing ones can be downloaded and
updated in the app, under **New session** or **Settings > Agent tools**. Then
sign in on the **Accounts** page or inside the tool's first terminal.

## Updates

The app checks this page for new versions, downloads them in the background
and installs them the next time it restarts. You can turn this off, or check
by hand, in **Settings > Updates**.

Updating never touches your data. Workspaces, accounts, skills and history
are stored in `%APPDATA%\agent-harbor` and stay in place; before a new version
opens older data it saves a copy in `%APPDATA%\agent-harbor\before-update`.
Beta versions update to 1.0 the same way.

To install a newer version by hand, close Agent Harbor and run the new
installer over the old one.

## Requirements

Windows 10 or 11, 64-bit. The built in browser needs the WebView2 runtime,
which is part of Windows 11.

## License

Copyright (c) 2026 MEzombiOfficial1. All rights reserved.

You may install and use the official builds. Copying, modifying,
redistributing or reverse engineering Agent Harbor is not allowed. See
[LICENSE](LICENSE) for the full terms. Open-source components included in the
app keep their own licenses, listed in `THIRD_PARTY_NOTICES.md` inside the
installed program folder.
