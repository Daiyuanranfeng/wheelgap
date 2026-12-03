# AI coding agents

There are three ways to give a coding agent wheelgap: the `check-wheels` skill, a Cursor rule, or the
[MCP server](mcp.md). For an agent or script that runs the command line itself, the
[agent recipe](recipes.md#using-wheelgap-from-an-agent-or-script) covers the exit codes and reading `--json`.

## No shell? Read the data API

Fetch `https://wheelgap.github.io/tracker/data/packages/NAME.json` for a public PyPI package. Lowercase `NAME` and replace each run of `-`, `_` or `.` with a single `-`. For example, open [the NumPy record](https://wheelgap.github.io/tracker/data/packages/numpy.json).

`version` is the release scanned and `generated` is the scan time. `results` maps each Python/platform label to its status, such as `"3.13 linux-aarch64": "wheel"`: `wheel`, `source` (builds from source on install), `missing` (can't install), `unknown` (the lookup failed) or `bundled` (Pyodide only: Pyodide ships its own build; `bundled[label].bundled_version` is its version and `vs_latest` compares it with `version` as `same`, `older` or `different`, all `null` if unknown). `results` covers the package's own files only: `install` (top 500 packages only) covers eight 3.14 and 3.14t labels, giving each one's `status` for the whole dependency tree (or `not_checked`), with the `blockers`, so a `wheel` in `results` can still mean a dependency builds from source. Results assume glibc 2.36, musl 1.2 and macOS 14.0. On another system, older or newer, a result can differ (a `source` on macOS 15 may be a wheel there), so run the CLI with `--glibc`, `--musl` or `--macos`. Read `error` if the lookup failed. `notes` lists workarounds, `changes` lists recent status changes, and `drops` lists releases that lost a wheel.

The tracker refreshes with the nightly scan and covers the latest release of each of the top 5,000 PyPI packages: a 404 means the package isn't among them or the name isn't normalized, and a missing label (Python 3.12, say) means that target isn't scanned. Neither means there's no wheel. Use the CLI or MCP for exact pins, dependency trees (`--deps`) and lockfile checks. See the [tracker Data API](https://wheelgap.github.io/tracker/api/) for the schema.

## The check-wheels skill

wheelgap ships a **`check-wheels` skill** that teaches coding agents to run it, read its JSON and suggest fixes. It
follows the open [Agent Skills](https://agentskills.io/) format.

**Claude Code** (install from the wheelgap repository as a plugin):

```text
/plugin marketplace add wheelgap/wheelgap
/plugin install wheelgap@wheelgap
```

On Claude Code 2.1.275 or later, `/plugin install wheelgap --marketplace wheelgap/wheelgap` does both in one step.

**Codex, Cursor, GitHub Copilot and others:** run `npx skills add wheelgap/wheelgap`, or copy
[`integrations/claude-code/skills/check-wheels/`](https://github.com/wheelgap/wheelgap/tree/main/integrations/claude-code/skills/check-wheels)
into your project's `.agents/skills/` folder.

## A Cursor rule

For a Cursor project rule instead, copy
[`integrations/cursor/wheelgap.mdc`](https://github.com/wheelgap/wheelgap/blob/main/integrations/cursor/wheelgap.mdc)
to `.cursor/rules/`.

## The MCP server

`wheelgap-mcp` lets any agent that speaks the [Model Context Protocol](https://modelcontextprotocol.io/) call
wheelgap as a tool, with no shell access needed:

```bash
claude mcp add wheelgap -- uvx --from wheelgap wheelgap-mcp
```

[MCP server](mcp.md) has its tools and the setup for Claude Code, Cursor, VS Code, Codex and Claude Desktop.

## Contributing with an agent

Contributing to wheelgap with an agent? See
[AGENTS.md](https://github.com/wheelgap/wheelgap/blob/main/AGENTS.md).
