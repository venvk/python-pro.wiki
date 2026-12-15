# Codemods

<img src="assets/codemods.svg" alt="Codemods.apply and CodemodEngine.apply_all" width="100%">

Codemods are deterministic AST edits. Each one is applied only when the result still parses, and running it twice changes nothing.

Two entry points apply different sets:

- `python -m cli fix` and the edit hooks call `Codemods.apply`: shebang, path comment, future annotations, `__slots__`, `-> None` on `__init__`, bare `except`, `try/except/pass`, `contextlib.suppress`, type annotations and `if/elif` to `match/case`.
- The MCP `auto_refactor` tool calls `CodemodEngine.apply_all`: unused imports, import order, future annotations, `__slots__`, bare `except`, `isinstance` chains, `try/except/pass`, mutable defaults and pyupgrade.

`__slots__` insertion runs only with `PYTHON_PRO_ADD_SLOTS=1`, and dataclasses, classes with decorators, bases or keywords, and nested classes are skipped.

## Shebang

Adds `#!/usr/bin/env python3` when the file does not start with `#!`.

## Path comment

Adds `# <file name>` after the shebang when the first lines do not already name the file.

```python
#!/usr/bin/env python3
# m.py
```

## Future annotations

Inserts `from __future__ import annotations` after the shebang, encoding line and module docstring when the import is missing.

```python
def greet(name: str | None) -> str:
    return f"Hello, {name}"
```

## Slots

Computes `__slots__` from the attributes a class assigns to `self` and inserts it at the top of the class body.

```python
class User:
    __slots__: tuple[str, ...] = ('name', 'age')

    def __init__(self) -> None:
        self.name = ""
        self.age = 0
```

## Return None

Adds `-> None` to `__init__` methods without a return annotation.

```python
def __init__(self) -> None:
    self.x = 1
```

## Bare except

Replaces `except:` with `except Exception:`.

```python
try:
    risky()
except Exception:
    pass
```

## Try, except and pass

Replaces a handler that only passes with `contextlib.suppress`.

```python
from contextlib import suppress

with suppress(ValueError):
    risky()
```

## Contextlib suppress

Rewrites `import contextlib` plus `contextlib.suppress(...)` to a direct import.

```python
from contextlib import suppress

with suppress(ValueError):
    pass
```

## Type annotations

Replaces legacy `typing` names with built-in equivalents.

| Before | After |
| --- | --- |
| `Optional[X]` | `X \| None` |
| `Union[X, Y]` | `X \| Y` |
| `List[X]` | `list[X]` |
| `Dict[X, Y]` | `dict[X, Y]` |
| `Tuple[X, ...]` | `tuple[X, ...]` |
| `Set[X]` | `set[X]` |
| `FrozenSet[X]` | `frozenset[X]` |
| `Type[X]` | `type[X]` |

## If and elif to match

Converts chains of three or more `if`/`elif` branches that compare one variable into `match`/`case`, with the final `else` as `case _`.

## Isinstance chain

Converts chains of three or more `isinstance` checks on one variable into `match`/`case`.

```python
match value:
    case int:
        print("int")
    case str:
        print("str")
    case _:
        print("other")
```

## Unused imports

Removes unused imports and unused variables with autoflake.

## Import order

Sorts imports with isort using the `black` profile.

## Mutable defaults

Replaces a list, dict or set default with `None` and adds the fallback at the top of the function.

```python
def add(item: str, items: list[str] | None = None) -> list[str]:
    items = items or []
    items.append(item)
    return items
```

## Modernise syntax

Runs pyupgrade for Python 3.11 and newer, for example `super(Class, self)` to `super()` and `%` or `.format()` to f-strings where the change is safe.

## Usage

### CLI

```sh
# Apply the CLI pipeline in place
PYTHONPATH=. python -m cli fix path/to/file.py

# Report only, no write
PYTHONPATH=. python -m cli lint path/to/file.py
```

### MCP

```json
{
  "tool": "auto_refactor",
  "arguments": {
    "file_path": "path/to/file.py",
    "dry_run": true
  }
}
```

### Programmatically

```python
from cli.codemods import CodemodEngine

result = CodemodEngine.apply_all("file.py", dry_run=True)
print(result.diff)
```