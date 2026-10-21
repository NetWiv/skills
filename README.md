# NetWiv skills

Skills that help coding agents set up [NetWiv](https://netwiv.github.io) and
build NetWiv desktop apps.

| Skill | Use it to |
| --- | --- |
| `netwiv` | Answer NetWiv questions and build or change an app: C# commands, generated frontend bindings, permissions, plugins, running and publishing |
| `netwiv-setup` | Install the CLI from a release bundle, create a project and connect the project's MCP server |

## How this fits with `netwiv mcp`

The NetWiv CLI runs a read-only MCP server, `netwiv mcp`, from each project's own
local CLI. It serves the guides for that project's NetWiv version and the
project's configuration, capabilities and commands. Projects created with
`netwiv new` register it in `.mcp.json`.

These skills hold only the workflow that does not change between NetWiv
releases. They check the project's version through the server and read
version-specific details from it, so one install works with every NetWiv
version. The plugin does not start an MCP server of its own.

## Install

### Claude Code

```text
/plugin marketplace add NetWiv/skills
/plugin install netwiv@netwiv
/reload-plugins
```

In a NetWiv project, run `dotnet tool restore` once and approve the `netwiv`
server when Claude Code first loads it.

### Codex

```sh
codex plugin marketplace add NetWiv/skills
codex plugin add netwiv@netwiv
```

Codex installs plugins for all of your projects. Register the project's server
as described in the [coding agents guide](https://netwiv.github.io/guides/coding-agents/)
and start Codex from the project folder.

### Other agents

Register the project's server as described in the coding agents guide, or paste
this prompt into the agent:

```text
Set up NetWiv for this folder by following https://netwiv.github.io/agents/setup.md.
```

## Versioning

The plugin version follows [semantic versioning](https://semver.org) for the
skills themselves, not for NetWiv. Version-specific behavior belongs in the
NetWiv CLI and its guides; when a NetWiv release needs different agent
behavior, the skills branch on the version that `netwiv_project_info` reports.

## Bug reports

Report problems with these skills in this repository's issues, with the agent,
the prompt and what happened. Report NetWiv framework bugs to
[kim0522ms/NetWiv](https://github.com/kim0522ms/NetWiv/issues). As with the
framework, external pull requests are not accepted.

## License

[Apache-2.0](LICENSE). Provided as is, without support commitments.
