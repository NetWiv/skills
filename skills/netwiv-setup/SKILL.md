---
name: netwiv-setup
description: Install NetWiv, create a NetWiv project, or connect a coding agent to a project's netwiv MCP server. Use when the netwiv CLI is missing, a new NetWiv app is wanted, or the netwiv_* MCP tools are not available.
---

# NetWiv setup

Gets the user from nothing, or from an existing folder, to a NetWiv project with
its MCP server connected to this agent.

## Done when

`netwiv_project_info` answers from the project, and the user knows the CLI
version and the project's NetWiv version. **Blocked** means one named next
action for the user, such as installing a prerequisite or restarting the agent.

## 1. Read the current instructions

Fetch <https://netwiv.github.io/agents/setup.md> and follow it. It names the
newest release, its download and checksum files, and the registration for each
agent, so it stays current between releases of this skill.

If it cannot be fetched, use the steps below and say the release details come
from <https://github.com/kim0522ms/NetWiv/releases> instead.

## 2. Fallback steps

1. **Prerequisites**: .NET SDK 8 or later (`dotnet --version`); Node.js ^20.19
   or 22.12+ for the TypeScript starters; the OS WebView (WebView2 on Windows,
   GTK3 and WebKitGTK 4.1 on Linux, WKWebView on macOS 12+ with Apple Silicon).
   If something is missing, list the exact install commands for the user's OS
   and package manager (winget, Homebrew, apt or dnf) and ask once. Install
   only what the user approves; hand over commands that need `sudo` or an
   administrator prompt. If they decline, give the official link and stop.
2. **Where the user is**: a NetWiv project has `.config/dotnet-tools.json`
   listing `netwiv.cli`; go to step 5. If `netwiv --version` works, go to step 4.
3. **Install the CLI**: download the newest release's
   `NetWiv-<version>-packages.zip` and `SHA256SUMS`, verify the checksum, extract
   it to a lasting folder such as `~/.netwiv/feeds/<version>` (not a temporary
   or Downloads folder; projects record its absolute path in `NuGet.Config`)
   and run
   `dotnet tool install --global NetWiv.Cli --version <version> --add-source <extracted>/packages`.
   The packages are not on NuGet.org. Tell the user where the feed is.
4. **Create a project**: ask for a name and a starter (`netwiv new --list`),
   then `netwiv new <Name> --template <starter> --source <extracted>/packages`.
5. **Connect**: in the project, `dotnet tool restore`. New projects include
   `.mcp.json`. Otherwise register a stdio server named `netwiv` with command
   `dotnet` and arguments `tool run netwiv -- mcp`, started from the project
   folder, in this agent's MCP configuration.
6. **Verify**: if this agent loads MCP servers only at startup, ask the user to
   restart it in the project folder and approve `netwiv`. Then call
   `netwiv_project_info` and report the versions.

## Guardrails

- Ask before downloading, installing a tool, an SDK or a system package, or
  creating a project. Say what you will run and why.
- Use package managers the user already has. Installing a package manager or a
  Node version manager is a separate question.
- Offer NativeAOT prerequisites (C++ build tools, Xcode Command Line Tools,
  clang and zlib) only when the user wants NativeAOT.
- Never skip the checksum. Stop if it does not match.
- Do not change system settings, PATH files or global configuration without
  asking. Edit only the agent registration in the project.
- Do not commit on the user's behalf.

When setup is done, continue the user's original request with `netwiv`.
