[Home](Home) / Installation · [Codemods](Codemods)

# Installation

```mermaid
flowchart TD
    A{What do you need?} -->|Review a diff| B[Add Python Pro Review]
    A -->|Call tools from an editor| C[Connect the MCP server]
    A -->|Run local checks| D[Set up the Python CLI]
    D -->|Fix after edits| E[Load the full Claude Code plugin]
```

## Review in Claude

Open [Python Pro Review](https://claude.ai/customize/plugins/id/38a94e69-bcf4-4985-b465-79e6d8df2146%40anthropic-plugin-directory?via=directory) and select **Add**. Start Claude Code 2.1.273 or later with the same account. Check `claude plugin list` for `python-pro-review@synced`. Try asking Claude to review a diff for a case where a valid `0` gets replaced by a default.

## Connect an MCP client

Pick your client in [Quick start](https://github.com/venvk/python-pro#quick-start). After restarting it, check that `python-pro` appears in the tool list. Ask it to run `lint_file` on an existing Python file for a read-only check.

| Client | Where to connect |
| --- | --- |
| Claude Code, Codex, Gemini CLI and other agents | [Terminal commands](https://github.com/venvk/python-pro#terminal-clients) |
| Cursor, Windsurf, VS Code and Zed | [Editor commands](https://github.com/venvk/python-pro#editors-and-ides) |
| JetBrains with Junie | Expand the Junie section under [Editors and IDEs](https://github.com/venvk/python-pro#editors-and-ides). The default configuration is `~/.junie/mcp/mcp.json`. |
| Claude Desktop with UV extension support | Open the [MCP bundle](https://github.com/venvk/python-pro/releases/latest/download/python-pro.mcpb). |
| Another local stdio client | [Set the command and arguments](https://github.com/venvk/python-pro#other-editors). |

For Zed, run the command from the project root and check the `context_servers` entry in `.zed/settings.json`. VS Code and its Cline extension have separate settings. Choose the one where you use the agent.

## Local checks and automatic fixes

Use Python 3.11 or newer. On macOS or Linux, clone the repository and check a file.

```sh
git clone https://github.com/venvk/python-pro.git
cd python-pro
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
PYTHONPATH=. python -m cli check cli/models.py
```

Expect `cli/models.py: syntax OK`. For a local
Claude Code session, run `claude --plugin-dir "$PWD"` from this directory.
To work in another project, launch Claude there with the absolute path to this
checkout as `--plugin-dir`. The plugin loads its hooks, MCP and LSP configuration.
Copying the skill alone provides writing guidance only.

## Edit hook settings

The post-edit hook applies fixes in place. The default checks use Ruff and the
internal scanners. Run `PYTHONPATH=. python -m cli lint cli/models.py --linters ruff,mypy`
to check a file with both tools.

Set these variables before starting the editor or CLI process that needs them.

| Setting | Effect |
| --- | --- |
| `PYTHON_PRO_NO_CACHE=1` | Recheck clean files after changing tool settings. |
| `PYTHON_PRO_UNSAFE_FIXES=0` | Disable Ruff's unsafe fixes while keeping other edits. |
| `PYTHON_PRO_RUN_ON_EDIT=1` | Execute the edited script, including top-level code. Off by default. |

## Optional Git pre-commit hook

In the target repository, call the original script from your executable Git
pre-commit hook. Replace the example path with the absolute plugin checkout path.
Keep any existing hook steps and propagate failures.

```sh
#!/bin/sh
plugin_root="/absolute/path/to/python-pro"
"$plugin_root/.venv/bin/python" "$plugin_root/hooks/pre_commit.py" || exit 1
```

The script selects staged Python paths and reads the working files. If a file is
partially staged, the checks also see its unstaged edits. To disable this integration,
remove the wrapper invocation from the Git hook.
