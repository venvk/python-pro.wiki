[Home](Home) / Troubleshooting · [Installation](Installation) · [Rules](Rules) · [Codemods](Codemods)

# Troubleshooting

## The MCP server does not connect

Open `/mcp` in Claude Code and reconnect `python-pro`. The first start installs the tools, which can outlast the
client's timeout. The installation continues in the background, so a second attempt usually works.

If it still fails, read the log:

```sh
find ~/.claude/plugins/data -path '*python-pro*' -name setup.log -exec tail -20 {} +
```

| Message | Fix |
| --- | --- |
| `Python 3.11+ not found` | Install [uv](https://docs.astral.sh/uv/getting-started/installation/) or Python 3.11+, then restart. |
| `could not install requirements.txt` | Check the network, proxy or package index, then restart. The plugin tries again. |

## Version 0.0.1 never started for me

That release expected a virtual environment that the installer did not create. Version 0.0.5 creates it. Update with
`claude plugin update python-pro@python-pro-dev`.

## Nothing happens after an edit

- A clean file produces no report.
- Files in `.venv`, `node_modules`, `site-packages` and caches are skipped. So are `build`, `dist` and `env` folders
  inside your project.
- Right after installation the hooks stay silent until the tools are ready.

## It checks the wrong thing after I changed settings

Clean files are remembered by content. Start the agent once with `PYTHON_PRO_NO_CACHE=1`.

## An agent or linter reports a missing project package

Type checkers run in the plugin's own environment. Run your project's `mypy` or `pyright` for results that depend on
installed packages. `run_tests` already uses the project's `.venv` or `venv`.

## Start over

Delete `~/.cache/python-pro` to clear saved results. Uninstall and reinstall the plugin to rebuild its tools.

Still stuck? [Open an issue](https://github.com/venvk/python-pro/issues) with the log and the output of `claude --version`.
