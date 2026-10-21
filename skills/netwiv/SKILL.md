---
name: netwiv
description: Help with NetWiv, the .NET desktop framework on the OS WebView - questions, and building or changing a NetWiv app (C# commands, generated frontend bindings, @netwiv/api, permissions and capabilities, plugins, running, building and publishing). Use netwiv-setup instead when NetWiv is not installed or its MCP server is not connected.
---

# NetWiv

Entry skill for NetWiv work. NetWiv apps have a C# backend and a web frontend
(React, Vue, Svelte, Angular with TypeScript, or Blazor) shown in the OS WebView.

## Done when

The request is answered or the change builds and does what was asked. **Blocked**
means one named next action for the user.

## 1. Can we work?

NetWiv facts come from the project's read-only MCP server, `netwiv`, which the
project's own CLI runs (`dotnet tool run netwiv -- mcp`). Its tools are
`netwiv_docs_search`, `netwiv_docs_read`, `netwiv_project_info`,
`netwiv_capabilities` and `netwiv_commands`; the host may show them under a
prefix.

1. If the tools are available, use them. Do not announce a health check.
2. If they are missing, follow `netwiv-setup`, then continue here. Do not copy
   its procedure.
3. If this host cannot use MCP, say so and use the guides at
   <https://netwiv.github.io/guides/>, naming facts that come from the website
   rather than the project's version.

## 2. Know the version

Call `netwiv_project_info` once per session before relying on version-specific
facts. It reports the CLI version serving the guides and the project's NetWiv
package versions.

- If they differ, say so. The guides describe the CLI's version; look up how
  to align the local CLI in `.config/dotnet-tools.json` and the package
  references in the guides, and ask before changing either, rather than
  mixing the two.
- If a tool this skill names is missing, the CLI is older or newer than this
  skill expects. Use the tools the server lists and the guides it serves; do
  not guess the missing behavior.

## 3. Sources, best first

1. The `netwiv` MCP tools: guides for this version and this project's facts.
2. The project's own files and the `netwiv` CLI's `--help` output.
3. Observed build and run behavior. If it contradicts a guide, trust the
   observation and point out the conflict.

Never answer NetWiv API, CLI or configuration questions from memory. Search the
guides (`netwiv_docs_search`), then read the matching guide or section
(`netwiv_docs_read`); with no `name`, it lists the guides of this version.
Name the guide you used.

NetWiv reproduces much of the TAURI frontend API but is not TAURI. Apps import
`@netwiv/api` and `@netwiv/api/plugins/*`, never `@tauri-apps/*` directly, and
Rust/`src-tauri` advice does not apply. Read the frontend SDK guide before
writing frontend calls.

## 4. Common jobs

Check each step against the guides of this version; the shapes below are
orientation, not the contract.

- **Add or change a C# command**: write a `[Command]` method in the backend
  project (`src-netwiv/` in the starters), build, then call `netwiv_commands`
  to see the generated TypeScript (or the typed C# client for Blazor) and call
  that from the frontend. Never hand-edit generated files.
- **Permissions**: commands and plugins need capabilities. Read them with
  `netwiv_capabilities`; it shows configured files as written, not the
  effective result. Change them with the CLI's `permission` and `capability`
  commands as the plugin configuration guide describes.
- **Plugins**: each needs its .NET plugin package, the frontend module under
  `@netwiv/api/plugins/*` and a permission.
- **Run**: in a starter, `npm run desktop:dev`; otherwise
  `dotnet tool run netwiv -- dev`.
- **Build and publish**: `dotnet tool run netwiv -- build`; add `--aot` for
  NativeAOT. NativeAOT needs every dependency to be trim- and AOT-safe.
- **Project configuration and identifiers**: read `netwiv_project_info` before
  editing configuration files.

After changing commands, build before trusting `netwiv_commands`: it reads the
newest built application assembly.

## 5. Questions and advice

Answer from the guides, including their stated limits. NetWiv is in early
development: when a guide marks a feature as partial, experimental or
unverified on a platform, say so instead of promising it works.

## Guardrails

- Ask before installing system packages, global tools or SDKs (list the exact
  commands), and before publishing, signing or creating installers.
- Do not use `window.__TAURI_INTERNALS__` or other private internals.
- Bugs in NetWiv itself go to <https://github.com/kim0522ms/NetWiv/issues> with a
  minimal reproduction, not to the TAURI project. NetWiv accepts bug reports
  only; do not open pull requests against the framework.
