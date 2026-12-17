# gekeh examples

Worked examples for gekeh: each one shows a small input with a gamut audit problem and the exact report it produces.

## Example 1

```
$ gekeh sample1.txt
gekeh: color 1: warn (gamut audit)
```

Exit status: 1.

## Example 2

```
$ gekeh sample2.txt
gekeh: color 2: fix (gamut audit)
```

Exit status: 1.

## Example 3

```
$ gekeh sample3.txt
gekeh: color 3: ok (gamut audit)
```

Exit status: 0.

