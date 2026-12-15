# NetWiv skills

Skills that help coding agents set up [NetWiv](https://netwiv.github.io) and
build NetWiv desktop apps.

| Skill | Use it to |
| --- | --- |
| `netwiv` | Build or change Desktop apps with C# endpoints, generated contracts, @netwiv/desktop, permissions and Blazor |
| `netwiv-setup` | Restore the CLI, create an app from a verified feed or source checkout, integrate a frontend and connect MCP |

For existing apps, match the installed SDK and generated contracts. The
[0.4.3 guide](https://netwiv.github.io/guides/changes/) covers generated IPC
identifiers, the Vite plugin and release packaging. See the
[distribution guide](https://netwiv.github.io/guides/application-protection/)
for opt-in settings and artifact checks. For older apps, select the matching
documentation version before changing any project references.

## How this fits with `netwiv mcp`

These skills target NetWiv Desktop 0.4.3. Package apps pin `NetWiv.Toolchain`
in the root `dotnet-tools.json`. Run `dotnet tool restore` there and register
`dotnet tool run netwiv -- mcp` as a stdio server with the app root as its
working directory. Source-reference apps use the matching checkout's CLI.
See [setup and agent configuration](skills/netwiv-setup/SKILL.md).

The server exposes embedded guides, static project information, generated
endpoint contracts and file-based permission rules. Check project references
for package versions and host code for runtime grants. The plugin does not
start a server of its own.

## Install

### Claude Code

```text
/plugin marketplace add NetWiv/skills
/plugin install netwiv@netwiv
/reload-plugins
```

Merge the [stdio registration](skills/netwiv-setup/SKILL.md) into the app’s
`.mcp.json` and approve the server when Claude Code first loads it.

### Codex

```sh
codex plugin marketplace add NetWiv/skills
codex plugin add netwiv@netwiv
```

Use the [TOML registration](skills/netwiv-setup/SKILL.md) and start Codex
from the app root.

### Other agents

Configure the same stdio command in your agent. Verify that
`netwiv_project_info` selects the intended app. Use `netwiv_docs_read`
without arguments to list embedded guides.

## Versioning

The plugin follows [semantic versioning](https://semver.org) independently
of the framework. Existing Classic apps keep their own `NetWiv.Cli` manifest
and matching guides. Both toolchains provide a command named `netwiv`.

## Bug reports

Report problems with these skills in this repository's issues, with the agent,
the prompt and what happened. Report NetWiv framework bugs to
[kim0522ms/NetWiv](https://github.com/kim0522ms/NetWiv/issues). As with the
framework, external pull requests are not accepted.

## License

[Apache-2.0](LICENSE). Provided as is, without support commitments.
