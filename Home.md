<img src="assets/banner.png" alt="Python Pro" width="100%">

# python-pro

Python Pro fixes Python files locally and reports what is left. The checks and fixes are deterministic and run without a model call. It works as a Claude Code plugin, an MCP server and a command-line tool.

Current release: **0.0.1**.

## Architecture

<img src="assets/architecture.svg" alt="How the CLI, the edit hooks and the MCP server share one pipeline" width="100%">

The CLI, the Claude Code hooks and the MCP server send the same request to one pipeline. It reads the file, runs the linters, applies syntax-safe codemods, re-checks the result and only then writes.

## What is included

- **Linting and fixing** - eight linters and formatters, including Ruff, mypy, Pyright and Black, behind one pipeline shared by the CLI, the MCP server and the edit hooks.
- **Codemods** - deterministic AST edits such as unused imports, import order, bare `except`, `try/except/pass`, mutable defaults and type annotations. See [Codemods](https://github.com/venvk/python-pro/wiki/Codemods).
- **Edit hooks** - the plugin checks and fixes Python files around `Write` and `Edit`, and can run a pre-commit wrapper.
- **Skill** - `python-pro` carries the coding standard and is selected for Python work.
- **MCP server** - 50 tools for lint, validation, refactoring, dependency graphs and runtime probing. See [MCP tools](https://github.com/venvk/python-pro/wiki/MCP-tools).
- **Language server** - diagnostics for editors that speak LSP.
- **Python Pro Review** - a separate read-only plugin with the `/review` command and six agents for correctness, typing, async code, API contracts, refactoring and tests.

## Documentation

- [Installation](https://github.com/venvk/python-pro/wiki/Installation) covers the plugin, the MCP server, settings and the Git hook.
- [Codemods](https://github.com/venvk/python-pro/wiki/Codemods) shows how automatic fixes change Python code.
- [MCP tools](https://github.com/venvk/python-pro/wiki/MCP-tools) lists every tool the server exposes.
- [Python rules](https://github.com/venvk/python-pro/blob/main/skills/python-pro/SKILL.md) describes the coding standard.
- [README](https://github.com/venvk/python-pro#readme) has the per-client install commands.

## MCP server

Desktop clients that install MCPB files can use `python-pro.mcpb` from the [latest release](https://github.com/venvk/python-pro/releases/latest). Other clients start the server over stdio with `uvx --from git+https://github.com/venvk/python-pro@v0.0.1 python-pro`, or with `scripts/run-mcp.sh` from a checkout. The server needs Python 3.11 or newer.
