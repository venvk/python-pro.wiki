[Home](Home) / Installation · [Rules](Rules) · [Codemods](Codemods) · [Troubleshooting](Troubleshooting)

# Installation

```mermaid
flowchart TD
    A{What do you use?} -->|Claude Code| B[Install the plugin]
    A -->|Cursor, Codex, VS Code or another agent| C[Connect the MCP server]
    A -->|Only reviews| D[Add Python Pro Review]
    A -->|A terminal or CI| E[Use the command line]
```

## Claude Code plugin

You need macOS, Linux or WSL, and either [uv](https://docs.astral.sh/uv/getting-started/installation/) or Python 3.11+.

```sh
claude plugin install python-pro --marketplace venvk/python-pro
```

Restart Claude Code. The first start says that the tools are being installed in the background. They go into the
plugin's data folder, which survives updates. Later versions reinstall them only when their list changes.

```mermaid
sequenceDiagram
    participant You
    participant CC as Claude Code
    participant PP as Python Pro
    You->>CC: Start for the first time
    CC->>PP: Session start
    PP-->>CC: Installing tools in the background
    Note over PP: Hooks stay silent
    PP->>PP: Tools are ready
    You->>CC: Change a Python file
    CC->>PP: Check the edit
    PP-->>CC: Short report, or nothing if the file is clean
```

Check the result:

1. `/mcp` lists `python-pro` as connected. If it timed out during the first install, reconnect it there.
2. Ask Claude to "validate this file with python-pro" on any Python file.

To run a local checkout, start Claude Code in your project with `claude --plugin-dir /absolute/path/to/python-pro`.

## Python Pro Review

Open [Python Pro Review](https://claude.ai/customize/plugins/id/ed2e35c4-3ec6-44b4-ade2-8c13a9a7959f%40anthropic-plugin-directory?via=directory) and select **Add**. It contains only instructions: no hooks, tools or servers. Then run
`/python-pro-review:review` on your current changes.

## Other MCP clients

Pick your client in the [README](https://github.com/venvk/python-pro#any-mcp-client), run the command and restart the client. Then check
that `python-pro` appears in its tool list. Ask for `lint_file` on an existing file for a read-only test.

| Client | Note |
| --- | --- |
| Claude Desktop | Open the [desktop extension](https://github.com/venvk/python-pro/releases/latest/download/python-pro.mcpb). |
| Zed | Run the command in the project root. It writes `.zed/settings.json`. |
| VS Code and Cline | They keep separate settings. Choose the one where you use the agent. |
| Junie | Shares `~/.junie/mcp/mcp.json` between JetBrains IDEs and the CLI. |

## Command line

```sh
git clone https://github.com/venvk/python-pro.git
cd python-pro
scripts/run-cli.sh cli check cli/models.py
```

Expect `cli/models.py: syntax OK`. The first run installs the tools.

| Command | Effect |
| --- | --- |
| `scripts/run-cli.sh cli lint app.py --linters ruff,mypy` | Run chosen linters. Add `--json` for machines. |
| `scripts/run-cli.sh cli fix app.py` | Fix the file in place, then report what is left. |
| `scripts/run-cli.sh cli.validator src` | Check only the Python Pro rules, for a file or directory. |

Exit status 1 means that issues remain.

## Settings

Set these before you start the editor or agent. All are off by default.

| Variable | Effect |
| --- | --- |
| `PYTHON_PRO_ADD_SLOTS=1` | Insert `__slots__` instead of reporting that it is missing. |
| `PYTHON_PRO_UNSAFE_FIXES=1` | Allow Ruff fixes that may change behavior. |
| `PYTHON_PRO_RUN_ON_EDIT=1` | Run the edited script after each edit, including top-level code. |
| `PYTHON_PRO_NO_CACHE=1` | Check unchanged clean files again, for example after changing linter settings. |

Your own Ruff settings apply if the project has `ruff.toml` or a `[tool.ruff]` section. Otherwise the plugin's
[defaults](https://github.com/venvk/python-pro/blob/main/cli/ruff_defaults.toml) do.

## Optional Git pre-commit hook

In the target repository, call the original script from your executable Git
pre-commit hook. Replace the example path with the absolute plugin checkout path.
Keep any existing hook steps and propagate failures.

```sh
#!/bin/sh
plugin_root="/absolute/path/to/python-pro"
"$plugin_root/scripts/run-cli.sh" hooks.pre_commit || exit 1
```

The script selects staged Python paths and reads the working files. If a file is
partially staged, the checks also see its unstaged edits. To disable this integration,
remove the wrapper invocation from the Git hook.
