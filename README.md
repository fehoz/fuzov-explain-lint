# fuzov-explain-lint

This repository holds fuzov-explain-lint, a dependency-free Python helper that makes explain lint on SQL statements predictable.

fuzov-explain-lint: compact sql utility for explain lint (python)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about explain lint
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/fuzov-explain-lint/releases) and [wiki](https://github.com/fehoz/fuzov-explain-lint/wiki)

## Usage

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

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: a trailing semicolon is optional in some clients and required in others, and keywords are case-insensitive but identifiers may not be.

## Install

```sh
pip install git+https://github.com/fehoz/fuzov-explain-lint
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- String literals may contain semicolons.
- NULL comparisons need IS NULL, not =.
- Comments can hide parts of a statement from naive splitters.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N statements |
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

It does not try to repair every malformed statement; it reports what it cannot handle.

## FAQ

**Does it change my SQL statements?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

A trailing semicolon is optional in some clients and required in others. Keywords are case-insensitive but identifiers may not be. String literals may contain semicolons. NULL comparisons need IS NULL, not =. Comments can hide parts of a statement from naive splitters. Identifier quoting differs between dialects (double quotes, backticks, brackets).

## Example report

```
fuzov-explain-lint: statement 1: fix - a trailing semicolon is optional in some clients and require
fuzov-explain-lint: statement 2: fix - keywords are case-insensitive but identifiers may not be
fuzov-explain-lint: statement 3: ok - string literals may contain semicolons
fuzov-explain-lint: statement 4: warn - NULL comparisons need IS NULL, not =
fuzov-explain-lint: statement 5: fix - comments can hide parts of a statement from naive splitters
fuzov-explain-lint: statement 6: warn - identifier quoting differs between dialects (double quotes, 
fuzov-explain-lint: statement 7: ok - a trailing semicolon is optional in some clients and require
fuzov-explain-lint: statement 8: fix - keywords are case-insensitive but identifiers may not be
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
