[Home](Home) / Rules · [Installation](Installation) · [Codemods](Codemods) · [Troubleshooting](Troubleshooting)

# Rules

The [skill](https://github.com/venvk/python-pro/blob/main/skills/python-pro/SKILL.md) is the source of truth. This page explains the rule names that you see
in reports.

## Checked automatically

### Types

| Rule | Level | Meaning |
| --- | --- | --- |
| `annotation` | error | A parameter, return value, class attribute or empty local value has no type. |
| `banned_type` | error | `Any` or `Optional` is used. Write the real type, or `X \| None`. |
| `bare_generic` | error | `list` instead of `list[str]`. |
| `type_nesting` | error | A type is nested more than 3 levels deep. Name the inner part. |

```python
# Four levels: reported
index: dict[str, list[tuple[int, list[str]]]] = {}


# Named: easier to read and to change
@dataclass(slots=True)
class Page:
    """One indexed page."""

    number: int
    words: list[str]


index: dict[str, list[Page]] = {}
```

### Classes and design

| Rule | Level | Meaning |
| --- | --- | --- |
| `slots` | error | A class has no `__slots__`, or a dataclass lacks `slots=True`. Enums, exceptions, protocols, Pydantic and ORM models are exempt. |
| `classvar` | warning | A class constant is not marked `ClassVar`. |
| `large_class` | warning | More than 20 public methods. |
| `many_parameters` | warning | More than 7 parameters outside a constructor. |
| `function_length` | warning | More than 60 statements. |
| `duplicate_code` | warning | Two functions have the same body. |
| `match_case` | warning | Three or more `if/elif` branches. |

Slots remove the per-object dictionary, so objects get smaller and a mistyped attribute fails at once.

![Memory per object: 104 bytes for a plain dataclass, 64 bytes with slots.](assets/slots.svg)

### Imports and layout

| Rule | Level | Meaning |
| --- | --- | --- |
| `import` | error | `import json` instead of `from json import loads`. An alias such as `import numpy as np` is fine. |
| `wildcard_import`, `inline_import` | warning | `import *`, or an import inside a function. |
| `shebang`, `path_comment` | error, warning | The two header lines are missing. |
| `docstring` | warning | A public class or function has no docstring. |

### Correctness, concurrency and security

| Rule | Meaning |
| --- | --- |
| `blocking_call` | A call such as `time.sleep()` or `requests.get()` blocks the event loop inside `async def`. |
| `mutable_default`, `none_comparison`, `bool_comparison` | Classic sources of wrong behavior. |
| `bare_except`, `broad_except`, `raise_from` | Failures are hidden or lose their cause. |
| `assert`, `print_usage` | Not suitable for production code. |
| `dangerous-eval`, `shell-injection`, `unsafe-pickle`, `unsafe-yaml`, `weak-hash`, `hardcoded-secret` | Security findings. |

## Guided by the skill

No parser can judge these, so the agent applies them while it writes and `python-reviewer` checks them.

### Design

- One responsibility for each class and function.
- Dependencies arrive as small `Protocol` parameters. Business logic does not build its own clients.
- Composition before inheritance. A subclass works wherever its base does.
- DRY for knowledge, KISS and YAGNI for everything else. One implementation with one caller needs no interface.

### Concurrency

```mermaid
flowchart TD
    A{Where does the time go?} -->|Waiting for the network or timers| B{Is there an async library?}
    B -->|Yes| C[asyncio with TaskGroup and a Semaphore]
    B -->|No| D[Threads]
    A -->|Computing in Python| E[Processes]
    A -->|Both| F[asyncio plus a process pool]
    A -->|Not measured yet| G[Sequential code, then measure]
```

![Waiting for 8 tasks: one by one 833 ms, processes 200, threads 107, asyncio 103. Computing 8 tasks: one by one 724 ms, threads 692, processes 239.](assets/concurrency.svg)

Threads barely help with computation because of the interpreter lock. Processes cost more to start, so they lose on waiting.

| The code spends its time | Use |
| --- | --- |
| Waiting for many sockets or timers | `asyncio` with `TaskGroup` and a `Semaphore` |
| Inside a blocking library or file I/O | Threads: `to_thread` or `ThreadPoolExecutor` |
| Computing in Python | Processes: `ProcessPoolExecutor` |
| Doing both | An event loop that sends computation to a process pool |
| On nothing you have measured | Sequential code |

### Libraries

```mermaid
flowchart TD
    A{Did you name a library?} -->|Yes| Z[Use it]
    A -->|No| B{Does the project have one?}
    B -->|Yes| Z
    B -->|No| C{Is the standard library enough?}
    C -->|Yes| D[socket, asyncio streams, sqlite3]
    C -->|No| E{Is a thin package enough?}
    E -->|Yes| F[httpx, asyncpg, msgspec]
    E -->|No| G[Toolkit or framework]
```

The order of choice, in every field:

1. What you asked for.
2. What the project already uses.
3. The standard library: `socket`, `asyncio` streams, `sqlite3`, `tomllib`.
4. A thin, fast package: `httpx`, `asyncpg`, `msgspec`, `selectolax`.
5. A toolkit or framework, when its features are needed.

Suggestions appear as `stdlib-first` and `lower-level`. They are advice. Packages listed in `requirements*.txt` or
`pyproject.toml` are never questioned. Cryptography, TLS, HTTP parsing and SQL escaping are never written by hand.

## Silence a rule

Add `# noqa: CODE` with a reason for a Ruff rule. Python Pro's own rules have no inline switch: tell the agent why
the code should stay as it is, or keep the exception in your project's instructions.
