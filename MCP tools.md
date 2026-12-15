# MCP tools

The server exposes 50 tools over stdio. Every tool works on local files and returns text; fixes are deterministic and no tool calls a model.

## Lint, fix and validate

| Tool | What it does |
| --- | --- |
| `lint_and_fix` | Run the linters and the full fix pipeline in one call. |
| `lint_file` | Run every linter on one Python file. |
| `fix_file` | Apply codemods, Ruff fixes and Black, then return only what still needs judgment. |
| `fix_batch` | Fix many files in parallel and return the per-file residue. |
| `lint_batch` | Lint several files at once. |
| `check_syntax` | Parse a file and report syntax errors. |
| `validate_file` | Check one file against the project rules. |
| `validate_batch` | Check several files against the project rules. |
| `auto_refactor` | Apply the `CodemodEngine` pipeline, with an optional dry run. |
| `pre_commit_fix` | Run every auto-fixer before an edit. |
| `sort_imports` | Sort imports with isort. |
| `format_black` | Format with Black. |
| `check_stdlib` | Flag third-party imports that the standard library or a safer async library replaces. |
| `security_scan_bandit` | Compatibility alias for the built-in AST security check. |

## Analysis

| Tool | What it does |
| --- | --- |
| `analyze_types` | Report the types used in a file. |
| `check_annotations` | List variables without type annotations, without writing. |
| `generate_docstrings` | Produce docstrings with type information. |
| `complexity_report` | Report cyclomatic complexity per function. |
| `security_scan` | Scan the AST for insecure patterns. |
| `dead_code` | Find unused imports, functions, classes and variables with vulture and the AST. |
| `get_patterns` | List the linter error patterns seen most often. |
| `summary` | One-line status for a file. |
| `outline` | Signatures only, for a file or a directory. |
| `get_skills` | Detect the skills that apply to a file and return their rules in one call. |

## Dependency graph

| Tool | What it does |
| --- | --- |
| `deps_of` | Files that a file imports. |
| `dependents_of` | Files that import a file. |
| `graph_of` | Dependency subgraph around a file, with a depth limit. |
| `exports_of` | Public names a file exports. |
| `affected_by` | Files affected transitively when a file changes. |
| `graph_summary` | One-line dependency summary for a file. |
| `rebuild_graph` | Rebuild the dependency graph cache. |

## Runtime

| Tool | What it does |
| --- | --- |
| `run_tests` | Run pytest for a directory or discover tests for a file. |
| `run_and_capture` | Execute a file and report runtime errors with line numbers, values and conditions. |
| `test_function` | Execute one function with arguments and return the result or the full error. |
| `check_types_runtime` | Run a file and report only type-related runtime errors. |
| `profiling_enable` | Start memory profiling with tracemalloc. |
| `profiling_disable` | Stop memory profiling. |
| `profiling_snapshot` | Take a memory snapshot while profiling is enabled. |

## Context and caches

| Tool | What it does |
| --- | --- |
| `smart_context` | Run every check and return compact context. |
| `smart_context_actions` | Run every check and return context plus suggested actions. |
| `optimization_stats` | Report AST cache, MCP cache, metrics and profiling state. |
| `stale_files` | List files that have not been analysed recently. |
| `clear_optimization_caches` | Clear the AST, MCP and metrics caches. |

## Refactor prompts and code generation

| Tool | What it does |
| --- | --- |
| `refactor_suggestions` | Detect `if` to `match`, `isinstance` chains, mutable defaults, `try/except/pass` and string comparisons. |
| `compact_prompt` | Build a compact prompt from analysis results. |
| `refactor_prompt` | Build a compact refactor prompt. |
| `dead_code_prompt` | Build a compact dead-code prompt. |
| `get_instruction` | Return the instruction for a skill category. |
| `generate_code` | Generate a module, dataclass, Pydantic model, service, test, router, SQLAlchemy model or CLI skeleton. |

## Scaffolding

| Tool | What it does |
| --- | --- |
| `scaffold` | Write a conformant skeleton for a module, service, FastAPI router, SQLAlchemy model, Pydantic model or pytest file. |
