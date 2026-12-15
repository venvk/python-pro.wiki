![python-pro](assets/banner.png)

[Quick start](https://github.com/venvk/python-pro#quick-start) · [Installation](Installation) · [Savings](#estimated-tokens-per-edit) · [Codemods](Codemods) · [Python rules](https://github.com/venvk/python-pro/blob/main/skills/python-pro/SKILL.md)

## Choose a workflow

| I want to… | Start here | What happens to my files? |
| --- | --- | --- |
| Review a pull request | [Python Pro Review](https://claude.ai/customize/plugins/id/38a94e69-bcf4-4985-b465-79e6d8df2146%40anthropic-plugin-directory?via=directory) | The review command reports findings without editing files. |
| Ask my editor to check Python | [Connect the MCP server](Installation#connect-an-mcp-client) | `lint_file` reports issues. `fix_file` applies changes. |
| Run checks from the terminal | [Install the CLI](Installation#local-checks-and-automatic-fixes) | `check` verifies syntax. `lint` runs linters. `fix` writes to disk. |
| Fix files after Claude Code edits | [Configure the hook](Installation#edit-hook-settings) | The post-edit hook updates the edited Python file in place. |

## Estimated tokens per edit

For a 1,000-line file, the [example in the README](https://github.com/venvk/python-pro#estimated-token-savings) assumes 12,000 tokens for a full read and rewrite. It budgets 4,000 tokens when local tools handle routine edits and the agent reads the remaining findings. That saves an estimated **8,000 tokens per edit**.

![Estimated token use falls from 5,500 to 2,550 for 300 lines, 12,000 to 4,000 for 1,000 lines and 25,000 to 8,000 for 3,000 lines.](assets/token-savings.svg)

These estimates apply to the local fix workflow. We haven’t measured token usage in paired model sessions. An agent that already reads small diffs may save much less.

## Monthly savings

Each line represents a separate workload of 10 edits per workday for 20 days. Pick the file size closest to your usual edit.

![Estimated savings after 200 edits. 590,000 tokens for 300-line files, 1.6 million for 1,000 lines and 3.4 million for 3,000 lines.](assets/monthly-savings.svg)

| File size | Saved per edit | Share saved | Saved in 200 edits |
| ---: | ---: | ---: | ---: |
| 300 lines | 2,950 | 54% | 590,000 |
| 1,000 lines | 8,000 | 67% | 1,600,000 |
| 3,000 lines | 17,000 | 68% | 3,400,000 |

Multiply the per-edit figure by the number of edits that usually require a full rewrite. For example, 50 such edits on 1,000-line files would save about **400,000 tokens**. Billing depends on the model and the mix of input, cached and output tokens.

## Measured fixes on a sample file

One pass of `Codemods.apply` resolved four of six findings on [a small Python class](Codemods#worked-example). The validator still flagged two missing docstrings. A second pass made no changes.

![Six validator findings before codemods and two after. The two remaining warnings concern docstrings.](assets/local-fixes.svg)

## What happens during a fix?

```mermaid
flowchart TD
    A[CLI fix or MCP fix_file] --> B{Unchanged clean file?}
    B -->|Cache hit| C[Return cached clean status]
    B -->|Miss or bypass| D{Valid syntax?}
    D -->|No| E[Report the parse error]
    D -->|Yes| F[Apply codemods]
    F --> G[Ruff fix] --> H[Black] --> I[Second codemod pass]
    I --> J[Run checks] --> K{Issues left?}
    K -->|Yes| L[Report remaining issues]
    K -->|No| M[Cache the clean file when enabled]
```

The [codemod examples](Codemods) show which lines change. After changing your linter configuration, set `PYTHON_PRO_NO_CACHE=1` to force a fresh check.
