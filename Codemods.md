[Home](Home) / Codemods · [Installation](Installation) · [Rules](Rules) · [Troubleshooting](Troubleshooting)

# Codemods

`fix` edits the file in place. The examples below isolate each transformation so you can see which lines it changes. Ruff and Black can make further edits.

```mermaid
flowchart LR
    A[Headers] --> B[Classes] --> C[Exceptions] --> D[Types and dispatch]
```

## File headers

The first three steps add a Python interpreter line, the file name and postponed annotations. Here is the combined change for `demo.py`.

```diff
+#!/usr/bin/env python3
+# demo.py
+from __future__ import annotations
+
 limit: int = 3
```

## Classes

### Declare instance attributes

This step is off by default. Set `PYTHON_PRO_ADD_SLOTS=1` to enable it. For a class with at least two methods, the pass collects assignments to `self` in `__init__`. It skips dataclasses and classes that already define `__slots__`. Check for attributes assigned outside the constructor before accepting this change.

```diff
 class Point:
+    __slots__: tuple[str, ...] = ('x',)
     def __init__(self, x: int) -> None:
         self.x = x

     def read(self) -> int:
         return self.x
```

### Annotate the constructor

The return annotation makes the constructor contract explicit.

```diff
-def __init__(self, x: int):
+def __init__(self, x: int) -> None:
     self.x = x
```

## Exceptions

### Narrow a bare handler

`KeyboardInterrupt` and `SystemExit` now propagate. Check whether the original handler performed cleanup that needs to run on every exit.

```diff
 try:
     read()
-except:
+except Exception:
     log_failure()
     raise
```

### Suppress a bare exception in isolation

This helper only matches a bare `except:` with a single `pass`. In the normal `fix` sequence, the preceding step has already narrowed that handler. An explicit `except FileNotFoundError:` also stays unchanged.

```diff
-try:
+from contextlib import suppress
+with suppress(Exception):
     path.unlink()
-except:
-    pass
+
```

### Import `suppress` directly

The import and the call change together.

```diff
-import contextlib
+from contextlib import suppress

-with contextlib.suppress(OSError):
+with suppress(OSError):
     close()
```

## Types and dispatch

### Modernize type annotations

Use built-in containers and union syntax. Ruff can remove unused `typing` imports in the next pass.

```diff
-items: List[str] = []
-limit: Optional[int] = None
+items: list[str] = []
+limit: int | None = None
```

### Match a single value

A chain of at least three equality checks on the same name can become a `match` statement.

```diff
-if mode == "read":
-    read()
-elif mode == "write":
-    write()
-elif mode == "close":
-    close()
+match mode:
+    case 'read':
+        read()
+
+    case 'write':
+        write()
+
+    case 'close':
+        close()
+
```

## Worked example

Run this from the repository root with a `.venv` that contains `requirements.txt`. It creates a temporary `counter.py`, applies only the built-in codemods and reports the findings after each pass. The temporary directory is removed when the script finishes.

```sh
PYTHON_PRO_ADD_SLOTS=1 PYTHONPATH=. .venv/bin/python - <<'PY'
from pathlib import Path
from tempfile import TemporaryDirectory
from textwrap import dedent

from cli.codemods import Codemods
from cli.validator import PythonProValidator

source = dedent("""\
    class Counter:
        def __init__(self, value: int):
            self.value = value

        def read(self) -> int:
            return self.value
""")
with TemporaryDirectory() as folder:
    sample = Path(folder) / "counter.py"
    sample.write_text(source, encoding="utf-8")
    for stage in ("Original", "First pass", "Second pass"):
        if stage != "Original":
            print(Codemods.apply(sample))
        issues = PythonProValidator.validate(sample).issues
        print(stage, len(issues), [issue.rule for issue in issues])
PY
```

The [measured result](Home#measured-fixes-on-a-sample-file) counts three errors and three warnings initially. The first pass makes five edits. Four resolve findings. The fifth adds a future import that the validator didn’t require. The two remaining warnings ask for docstrings on `Counter` and `read`.

## Try it on a copy

From a [checkout](Installation#command-line), use a temporary copy to inspect the full pipeline. Set `source_file` to your file first.

```sh
source_file=cli/models.py
workdir=$(mktemp -d) && cp "$source_file" "$workdir/" && (
  target="$workdir/$(basename "$source_file")"
  scripts/run-cli.sh cli fix "$target"
  diff -u "$source_file" "$target"
)
```

`diff` exits with status 1 when it finds changes. The CLI can also return 1 if issues remain after the fixes.

For MCP, `fix_file` applies the fix pipeline. `auto_refactor` uses a [separate set of transforms](https://github.com/venvk/python-pro/blob/main/cli/codemods.py). Request a preview with these arguments.

```json
{"file_path": "path/to/file.py", "dry_run": true}
```
