# Using fuzov-explain-lint

This usage guide shows how to run fuzov-explain-lint on SQL statements, from a one-off explain lint check to a step in a CI job.

```sh
python -m fuzov-explain-lint input.sql
```

Or from code:

```python
from main import run

status = run(["--report", "data.sql"])
print(status)
```

Exit status is 0 when every statement passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N statements |
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |
