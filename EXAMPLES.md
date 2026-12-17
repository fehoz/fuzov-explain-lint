# fuzov-explain-lint examples

Worked examples for fuzov-explain-lint: each one shows a small input with a explain lint problem and the exact report it produces.

## Example 1

```
$ fuzov-explain-lint sample1.txt
fuzov-explain-lint: statement 1: warn (explain lint)
```

Exit status: 1.

## Example 2

```
$ fuzov-explain-lint sample2.txt
fuzov-explain-lint: statement 2: warn (explain lint)
```

Exit status: 1.

## Example 3

```
$ fuzov-explain-lint sample3.txt
fuzov-explain-lint: statement 3: fix (explain lint)
```

Exit status: 1.

