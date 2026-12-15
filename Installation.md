# Install and verify python-pro

Use Python 3.11 or newer. The MCP server also needs [uv](https://docs.astral.sh/uv/getting-started/installation/) and Git.

## Claude Code plugin

Add this repository as a marketplace and install the plugin:

```sh
claude plugin marketplace add venvk/python-pro
claude plugin install python-pro@python-pro-dev
```

To work against a local clone instead, start Claude Code in your project with the checkout as the plugin directory:

```sh
claude --plugin-dir /absolute/path/to/python-pro
```

The plugin loads its skill, the `/py-lint` command, the hooks, the MCP server and the language server for that session. Run `claude plugin list` to confirm the install, and restart Claude Code after an update.

## MCP server only

For Claude Code:

```sh
claude mcp add --scope user python-pro -- uvx --from git+https://github.com/venvk/python-pro@v0.0.1 python-pro
```

Other clients use the same stdio command with their own registration syntax. Desktop clients that accept MCPB files can install `python-pro.mcpb` from the [latest release](https://github.com/venvk/python-pro/releases/latest). After setup, restart the client and look for `python-pro` in its tools.

## Local setup and checks

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
PYTHONPATH=. python -m cli check cli/models.py
```

Run the tests with `python -m pytest`. Call it through the interpreter: a bare `.venv/bin/pytest` cannot import the `cli` package.

## Settings

Set these before starting the editor or CLI process that needs them.

| Setting | Default | Effect |
| --- | --- | --- |
| `PYTHON_PRO_NO_CACHE=1` | off | Recheck files that are already clean after changing tool settings. |
| `PYTHON_PRO_UNSAFE_FIXES=1` | off | Allow Ruff's unsafe fixes. |
| `PYTHON_PRO_ADD_SLOTS=1` | off | Insert `__slots__` into plainly defined classes. |
| `PYTHON_PRO_RUN_ON_EDIT=1` | off | Execute the edited script, including top-level code. |

## Optional Git pre-commit hook

Call the original script from an executable Git pre-commit hook in the target repository. Replace the example path with the absolute plugin checkout path, keep any existing steps and propagate failures.

```sh
#!/bin/sh
plugin_root="/absolute/path/to/python-pro"
"$plugin_root/.venv/bin/python" "$plugin_root/hooks/pre_commit.py" || exit 1
```

The script selects staged Python paths and reads the working files. If a file is partially staged, the checks also see its unstaged edits. To disable the integration, remove the wrapper invocation from the Git hook.
