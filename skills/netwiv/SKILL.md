---
name: netwiv
description: Answer questions about NetWiv Desktop 0.4.3 and build, debug or change .NET WebView apps using C# endpoints, @netwiv/desktop, Blazor, permissions and the NetWiv.Toolchain CLI. Use netwiv-setup for installation, project creation and MCP registration.
---

# NetWiv Desktop

## Identify the app

Start at the app root containing `netwiv.conf.json`. Check the tool manifest,
project references and frontend imports before applying Desktop 0.4.3 guidance.

- Desktop uses `NetWiv.Toolchain`, `NetWiv.Desktop` and `@netwiv/desktop`.
  A source-based app can have project references with no tool manifest.
- Classic uses `NetWiv.Cli`, `NetWiv.Core` or `@netwiv/api`. Both CLIs expose
  `netwiv`. Keep Classic on its existing tool and matching guides unless the
  user requests a port. Mixed references need investigation. Never silently
  convert configuration, profiles or Stronghold snapshots.

For a package app use `dotnet tool run netwiv -- --version` from its root.
Compare the CLI version with the project's package references, including any
central package versions. For a source app use the referenced checkout's CLI
and guides. Check the frontend package or bundled modules too. For earlier releases,
select that documentation version and verify API availability against the
project before using newer features. Keep the app's own version separate.

## Inspect before editing

Use the project's read-only MCP server when connected. Hosts may prefix tool names.

- `netwiv_project_info` returns the CLI version, application ID and version,
  project and assets paths. Read dependency versions separately.
- `netwiv_docs_read` with no arguments lists the embedded guides. Use `name`
  to read `toolchain`, `endpoints` or `bindings`. Search with
  `netwiv_docs_search` and a `query`. Cite the relevant guide and limits.
- `netwiv_commands` reads the generated endpoint and event schema. Rebuild
  after changes. Check the configured output or the relevant project's
  `obj/**/netwiv-frontend/endpoints.schema.json` for stale contracts.
- `netwiv_capabilities` reads authoring rules in `permissions.json`. Inspect
  host registrations and runtime grants even if that file is absent.

Without MCP, inspect the app, matching CLI help, generated contracts and
framework docs. Use the [Desktop guides](https://netwiv.github.io/guides/)
only where they match the project. Use `netwiv-setup` if setup is requested
or required. Missing MCP alone need not block local work.

## Change an endpoint

1. Mark an accessible method with `[DesktopEndpoint("greet")]`. With no
   JSON arguments send `{}`. Send a single argument directly unless
   `NamedArguments = true`. Multiple arguments require an object with exact
   C# parameter names, including nullable keys. Injected `EndpointContext`,
   `CancellationToken` and `[FromServices]` parameters stay off the wire.
   For instance methods or injected services, register dependencies and pass
   `IServiceScopeFactory` as the second argument to generated registration.
   Import referenced modules explicitly with `[assembly: ImportDesktopEndpoints(typeof(Marker))]`.
2. Register generated endpoints once before building the host. Grant only
   the intended callers access. For a trusted local greeting example:

   ```csharp
   NetWiv.Desktop.Generated.DesktopEndpoints.Register(builder.Endpoints);
   builder.Permissions.AllowLocal(NetWiv.Desktop.Generated.DesktopEndpoints.Commands.greet);
   ```

   Denial wins. Keep backend grants distinct from document grants. Check the
   exact development origin and retain document and WebView identity checks.
   Same-origin app scripts are trusted. Validate sensitive inputs in C#.
3. Build the configured project. Read the generated schema and `endpoints.ts`
   instead of editing generated files. With the generated module beside the
   caller and a string-to-string greeting, the TypeScript call is:

   ```ts
   import { connectDesktopClient } from '@netwiv/desktop';
   import { createCommands } from './endpoints.js';

   const client = await connectDesktopClient();
   const commands = createCommands(client);
   const message = await commands.greet('World');
   ```

   Reuse the app's client and dispose it when its owner shuts down. The plain
   JavaScript starter imports its bundled `./netwiv-desktop.js`. For built-in
   desktop services check the bindings guide for host registration and
   individual permissions before using `createDesktopApi(client)`.

## Choose the transport

- For one result use `invoke`. For JSON items use `stream`, for bytes use
  `binary`. Set per-command JSON limits with `SetJsonLimits` after registration
  and before building. On `message_too_large`, check UTF-8 envelope and
  response sizes. Buffered `[Body] ReadOnlyMemory<byte>` still caps at 1 MiB.
- For uploads, accept a borrowed `Stream` alongside JSON arguments. Read it
  asynchronously with the cancellation token. Do not retain or dispose it.
  Use `upload` for a JSON result. Since 0.4.1 use `uploadStream` for concurrent
  JSON items or `uploadBinary` for response bytes. Await each write. Aborting
  or exiting the iterator cancels both directions. The DI scope lasts until
  response completion or disposal.
- For headless callers, configure `AllowBackend` before constructing an
  `EndpointDispatcher`. Issue grants from authenticated host state. Never
  accept a capability name from a client. Use `InvokeUploadItemsAsync` or
  `InvokeUploadBinaryAsync` for duplex transfers. The caller owns the input
  and destination. Pass the disconnect token and enforce transfer quotas.
- For a granted file served to a WebView, use `HandleStreamAsync` with a
  whole-file limit. The runtime closes a `ResourceResponse.FromStream` body.

## Check native behavior

- With `desktop.dialog.file`, call `api.dialog.selectFiles({ kind: 'OpenFiles' })`.
  Cancellation returns an empty array. Pass the original selection to
  `api.getFilePath` on the same client. File reads and writes need separate
  grants. Open With dialogs on Windows and GTK are host-only.
- Query live window capabilities and menu `SupportedActions`. On Windows,
  overlay title bars need app-drawn controls. WebView2 extension installation
  is host-only. A DevTools open request leaves `DevToolsOpen` unknown.
- Distinguish X11 from native Wayland. For Wayland confinement check backend
  support, opt in with `EnableCursorConfinement`, check the window capability
  and grant `desktop.window.cursorConfinement` for web requests. Provide
  cancellation while pending. Workspace moves are host-only on Sway.
- On macOS Dock progress applies to the app. For inspection on macOS 13.3+
  enable DevTools and use Safari's Develop menu.

## Release contracts and assets (0.4.3)

Default IPC is `named`. Keep permissions explicit in both modes. For `opaque`:

- Use generated `DesktopEndpoints.Commands` and `DesktopEndpoints.Events` for
  grants, registration and policies. Supply `--contract` to `permissions compile`.
  Generate the Release contract before Vite. Use static imports and calls with
  `createCommands`. Configure `sharedClient` in `@netwiv/desktop/vite` for a
  shared client module. Dynamic command lookup is unsupported.
- Mark only selected DTO fields with `[IpcField]`. Keep persistence and public
  JSON contracts separate. Check generated `fieldIds`. For independent clients
  and servers compare contract fingerprints before dispatch, including rollback.
- Use NativeAOT or trimmed self-contained managed publishing. Keep Blazor
  Hybrid on named IPC with untrimmed managed publishing.
- `protectAssets` is independent. Use `AssetBundle.FromApplication`, keep
  secrets out of web assets and omit duplicate loose copies. The app contains
  the decryption key. This does not prevent runtime inspection.
- Use a fresh output directory. Run `netwiv audit --published <folder> --contract
  <internal-contract> --strict` on published and extracted payloads. Keep the
  seed, contract, development schema, source maps and detailed findings private.
  See https://netwiv.github.io/guides/application-protection/ for setup.

## Publish and update

White-label changes switch WebView origins. Plan LocalStorage and IndexedDB
migration explicitly. SQLite migration history in the same database is
reconciled across modes. Investigate history conflicts before retrying.

For signed updates use `DesktopUpdater` in the host. Keep the private feed
key out of the app. `QuitAndInstall(session)` requests relaunch, while ordinary
exit with `AutoInstallOnQuit` leaves the app closed. On the next launch inspect
`LastInstallation`. Distinguish installer success (`Installed`) from target
startup (`Started`), recovery, manual installation and restart requirements.
Verify recovery with the actual target package format. Consult the matching
checkout's `docs/desktop-update-lifecycle.md` for platform conditions.

## Develop with Hot Reload

Run `dotnet tool run netwiv -- dev` from a package app root. For source apps
use the matching checkout's CLI with `--directory`. Current 0.4.3 managed
Debug builds enable Hot Reload by default. Check the CLI help and startup
log on older builds. Stop dev with Ctrl+C before publishing.

- After a supported C# body edit, invoke the handler again. The HTML starter
  calls greet only on load. Supported Razor edits rerender current components.
  Fix compilation errors and save again before restarting.
- Local CSS and existing `.razor.css` edits refresh styles in place. Adding
  or removing isolated stylesheets restarts the host. Keep the generated
  `<AssemblyName>.styles.css` linked and reserve its name in source assets.
- With the starter's `AssetBundle.FromDirectory`, local HTML and JS edits
  reload the document and reset document state. `FromFiles` stays fixed.
  For dev server HMR inspect the server's logs and matching Debug origin.
- Check `[dev]` for restart reasons. IPC ID or serialization changes restart
  the host and refresh endpoint contracts. Project and config changes can
  also reset state. Use `--no-hot-reload` to watch with full restarts or
  `--no-watch` to run once. Explicit `--hot-reload` conflicts with both
  switches and `--aot`. NativeAOT republishes and restarts.

## Run and verify

From the package app root run `dotnet tool run netwiv -- build`.
The default build publishes a managed self-contained app.
Choose at most one of `--framework-dependent` and `--aot`. Blazor requires
untrimmed managed publishing. Test NativeAOT on the target OS.

Check the affected call and denied access where relevant. Distinguish build,
mock and native execution results. Report unverified platform behavior.
Keep signing, distribution and machine-wide changes within user authorization.
Report framework bugs at <https://github.com/kim0522ms/NetWiv/issues> with
a minimal, privacy-reviewed reproduction if the user requests submission.
