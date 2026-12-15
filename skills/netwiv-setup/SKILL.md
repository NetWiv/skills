---
name: netwiv-setup
description: Set up NetWiv Desktop 0.4.3, restore the project CLI, create an app, integrate a web frontend or connect and verify a project's read-only NetWiv MCP server.
---

# Set up NetWiv Desktop

## Pick the entry point

Inspect the target folder first. Use an existing app's root `netwiv.conf.json`,
project references and local tool manifest. Restore an existing app instead of
running `init` again. For an MCP-only request, skip creation and installation
when the matching CLI is available.

Desktop uses `NetWiv.Toolchain`. Classic uses `NetWiv.Cli`. Both provide
`netwiv`. Keep their feeds, bootstrap directories and manifests separate.
Preserve Classic projects unless the user requests migration. If the target
or project type is unclear, resolve it before writing files.

Use existing authorization for the requested steps. Explain and obtain approval
for downloads, installations, project creation or agent configuration changes
outside that scope. Preserve unrelated settings and avoid global CLI changes.

## Check prerequisites

Recommend the current .NET 10 LTS SDK for new apps. Check the target in existing projects.
Check WebView2 on Windows x64, GTK3 and WebKitGTK 4.1 in a Linux x64 desktop
session, or WKWebView on macOS 12+ arm64. The default starter needs neither
Node.js nor Cargo. Check frontend tooling for an existing web build and native
compiler prerequisites for NativeAOT only when relevant.

## Package apps

Prefer a verified local feed containing the matching CLI, Desktop packages and
target backend. For a [release bundle](https://github.com/kim0522ms/NetWiv/releases),
check the package IDs and version, verify the archive against its published
SHA-256 checksum before extraction and stop on a mismatch. Keep the feed in a
stable directory for later restores. Do not assume the newest release is
Desktop or that a preview is available on NuGet.org.

For a new app, run these PowerShell commands beside the extracted `packages`
directory. Substitute the verified version and intended app directory. Use
a dedicated bootstrap tool directory.

```powershell
$feed = (Resolve-Path './packages').Path
$version = '0.4.3'
dotnet tool install NetWiv.Toolchain --tool-path ./tools --version $version --add-source $feed
./tools/netwiv init MyApp --framework net10.0 --version $version --source $feed --yes
Set-Location MyApp
```

The install command's `--add-source` applies to that installation. The separate
`init --source` writes app-scoped `NuGet.Config`. The generated root
`dotnet-tools.json` pins the CLI. For an existing package app use its own
manifest and feed. From the app root:

```sh
dotnet tool restore
dotnet tool run netwiv -- --version
```

Compare the reported version with package references. Investigate mismatches
before changing dependencies. Build the configured project to generate the
contract when needed. Run `dotnet tool run netwiv -- dev` to launch the app.

## Upgrade an existing Desktop app when requested

- For 0.4.3, align the local tool manifest, NetWiv package versions and
  `@netwiv/desktop` dependency or bundled browser modules. Keep existing pins
  during a restore. Preserve the application's own release version.
- For source references, verify the referenced checkout and its CLI. Rebuild
  the configured host, regenerate TypeScript and schema files, then run the
  frontend build. Check for stale bundled modules before debugging a missing
  `uploadBinary` or `uploadStream` method.
- With central package management, `plugin install` uses an existing central
  version when you omit `--version`. A conflicting explicit version fails.
  For a new package, specify the version so the CLI writes a project-local
  `PackageVersion`. Leave shared `Directory.Packages.props` intact.

## Check 0.4.3 release settings

- Keep the default named IPC and ordinary assets unless the project opts in.
  Read `deployment.ipc.identifierMode`, `deployment.protectAssets` and
  `deployment.whiteLabel` independently. Debug behavior cannot verify Release.
- For opaque IPC, check for the matching `@netwiv/desktop/vite` entry, Vite,
  TypeScript and a generated `ipc.contract.json` before the frontend build.
  Confirm `NETWIV_IPC_SEED_FILE` points outside the project. Never print the
  seed or replace it during restore. A new seed changes the wire contract.
- For existing protected apps, check `AssetBundle.FromApplication` and remove
  duplicate asset packaging only as part of an authorized migration. Follow
  https://netwiv.github.io/guides/application-protection/ for Release checks.

## Source apps and starter choices

From the matching framework checkout, a new source-reference app uses:

```sh
dotnet run --project src/NetWiv.Toolchain -- init MyApp --framework net10.0 --framework-source . --yes
dotnet run --project src/NetWiv.Toolchain -- dev --directory MyApp
```

This mode skips the local tool manifest. Use the checkout's CLI for subsequent
commands. In 0.4.3, Enter, `--yes` and noninteractive creation default to
`net10.0`. Pass the target explicitly when working across CLI versions. Use net8.0 and net9.0 only for compatibility
with existing projects. Both have reached Microsoft end of support. Check
`global.json` and the installed SDK separately from the project target.

- Add `--blazor` for a managed Razor starter. Keep trimming and NativeAOT off.
- To integrate an existing frontend, replace `MyApp` with its directory and
  add `--integrate --assets dist` using its actual output directory. Keep the
  frontend root as the app root. Inspect reserved paths and existing NuGet
  configuration first. Package integration stops if a tool manifest exists
  at the root or in `.config`. The host goes in `src-netwiv/`. Wire up the frontend
  build or loopback dev server explicitly. Integration excludes `--blazor`.

## Verify the development loop

For current 0.4.3 managed Debug apps, plain `dev` starts Hot Reload for web
and Blazor Hybrid projects. Look for `[dev] Managed Hot Reload enabled.`.
Use `--no-hot-reload` to watch with full restarts or `--no-watch` for one
run. Stop the session with Ctrl+C before publishing.

When integrating a web dev server, match `devServer.command` and `readyUrl`
to the actual loopback host and port. Grant only the required endpoints on
that exact Debug origin. The frontend server handles HMR. Without a server,
`beforeBuild` reruns on frontend changes. Check generated contracts before
the web build when `frontendContractDirectory` is set.

## Connect MCP when requested

Merge a stdio server named `netwiv` into the agent's existing configuration.
Use the app root as the working directory. Check for existing entries before
adding one. Package apps use this command and argument array:

```json
{
  "mcpServers": {
    "netwiv": {
      "command": "dotnet",
      "args": ["tool", "run", "netwiv", "--", "mcp"]
    }
  }
}
```

For Claude Code use the project's `.mcp.json`, for Cursor use
`.cursor/mcp.json`. For Codex use the equivalent TOML registration:

```toml
[mcp_servers.netwiv]
command = "dotnet"
args = ["tool", "run", "netwiv", "--", "mcp"]
```

For a source app use the matching built CLI instead. For example, from the
framework root after building the tool in Debug:

```sh
dotnet run --no-build --project src/NetWiv.Toolchain -- mcp --directory MyApp
```

Use absolute project and app paths when the working directory differs.
Keep stdout for stdio protocol messages. Reload the agent if its settings
require it. Verify `netwiv_project_info` selects the intended project and
`netwiv_docs_read` lists the embedded guides. Check `netwiv_commands` after
a build. A successful CLI invocation alone cannot confirm agent registration.
Report what was verified and continue the original task.
