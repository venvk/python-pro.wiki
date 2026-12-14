# Install and verify python-pro

Use Python 3.11 or newer. From the plugin checkout on macOS or Linux, run

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
PYTHONPATH=. python -m cli check cli/models.py
```

Choose the [integration for your editor](https://github.com/venvk/python-pro#integrations). For a local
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
