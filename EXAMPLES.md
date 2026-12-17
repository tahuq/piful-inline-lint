# piful-inline-lint examples

Worked examples for piful-inline-lint: each one shows a small input with a inline lint problem and the exact report it produces.

## Example 1

```
$ piful-inline-lint sample1.txt
piful-inline-lint: page 1: warn (inline lint)
```

Exit status: 1.

## Example 2

```
$ piful-inline-lint sample2.txt
piful-inline-lint: page 2: fix (inline lint)
```

Exit status: 1.

## Example 3

```
$ piful-inline-lint sample3.txt
piful-inline-lint: page 3: fix (inline lint)
```

Exit status: 1.

