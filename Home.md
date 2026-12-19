![Python Pro](assets/banner.png)

**Senior-level Python from your coding agent, checked on every edit.** Python Pro gives the agent one strict
standard, fixes what a machine can fix, and reports the rest with line numbers. Everything runs locally.

[Installation](Installation) · [Rules](Rules) · [Codemods](Codemods) · [Troubleshooting](Troubleshooting) · [Repository](https://github.com/venvk/python-pro)

## Choose a workflow

| I want to | Start here | What happens to my files |
| --- | --- | --- |
| Have every edit checked in Claude Code | [Install the plugin](Installation#claude-code-plugin) | The edit hook fixes the edited file in place. |
| Use the tools from another agent or editor | [Connect the MCP server](Installation#other-mcp-clients) | `lint_file` only reports. `fix_file` writes. |
| Review a change before merging | [Python Pro Review](https://claude.ai/customize/plugins/id/ed2e35c4-3ec6-44b4-ade2-8c13a9a7959f%40anthropic-plugin-directory?via=directory) | Nothing changes. |
| Run checks in a terminal | [Command line](Installation#command-line) | `lint` only reports. `fix` writes. |

## What happens after an edit

```mermaid
flowchart TD
    A[Python file edited] --> B{Known clean version?}
    B -->|Yes| C[No output]
    B -->|No| D{Valid syntax?}
    D -->|No| E[Report the syntax error]
    D -->|Yes| F[Codemods] --> G[Ruff fix] --> H[Black] --> I[Codemods again]
    I --> J[Ruff, rules, security, complexity, dependencies]
    J --> K{Issues left?}
    K -->|No| L[Remember the clean version]
    K -->|Yes| M[Short report with line numbers]
```

The hook reports an unused import but does not delete it: agents often add an import one edit before they use it.
The `fix` command and the `fix_file` tool do remove it.

## What it costs

A check takes a fraction of a second on most files, and almost nothing on a clean file that has not changed.

![Time of the edit hook: 61 ms for an unchanged clean file, 186 ms for 167 lines, 316 ms for 454, 679 ms for 1,392 and 1,130 ms for 2,640.](assets/hook-time.svg)

The report stays short even when the file is long: findings are grouped by rule, and long lists are cut.

![Characters in a file and in its report: csv 16,776 and 1,062, configparser 56,202 and 1,275, argparse 100,283 and 1,589.](assets/report-size.svg)

## How the parts connect

```mermaid
flowchart LR
    subgraph Clients
        CC[Claude Code]
        ED[Your editor]
        MC[Other MCP clients]
        SH[Terminal and CI]
    end
    CC -->|every edit| HK[Hooks]
    CC --> AG[Six subagents] --> MCP
    CC --> MCP[MCP server, 50 tools]
    MC --> MCP
    CC --> LSP[Language server]
    ED --> LSP
    SH --> CLI[Command line]
    HK --> CORE
    MCP --> CORE
    LSP --> CORE
    CLI --> CORE
    CORE[One shared core] --> FX[Codemods and formatters]
    CORE --> LN[Eight linters]
    CORE --> RL[Python Pro rules]
    CORE --> GR[Dependency graph]
```

## The ideas behind the rules

1. **Measure what a parser can measure.** Types, slots, imports, nesting and blocked event loops are
   [checked automatically](Rules#checked-automatically).
2. **Guide what needs judgement.** SOLID, simplicity and the concurrency model are
   [rules for the agent](Rules#guided-by-the-skill).
3. **Your choice wins.** The plugin may suggest a lower-level library. It never insists, and it stays quiet about
   packages your project already declares.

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

With `PYTHON_PRO_ADD_SLOTS=1`, one pass of the codemods resolved four of six findings on
[a small Python class](Codemods#worked-example). The validator still flagged two missing docstrings. A second pass
made no changes.

![Six validator findings before codemods and two after. The two remaining warnings concern docstrings.](assets/local-fixes.svg)
