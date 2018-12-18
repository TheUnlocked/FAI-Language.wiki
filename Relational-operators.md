The relational operators are `=`, `~=`, `>`, `<`, `>=`, and `<=`. Unlike binary operators, a single expression can contain multiple relational operators. For example, the code `1 + 2 + 3 + 4` is broken down into the expression tree:

```
   +
 /   \
1     +
    /   \
   2     +
       /   \
      3     4
```
Whereas the code `1 < 2 < 3 < 4` is broken down into the expression tree:
```
  <, <, <
 /  |  |  \
1   2  3   4
```

Within one expression, if the left-hand expression and the right-hand expression for all relational operators in the expression comply with the rule of the given relational operator, `true` is returned, otherwise `false`. In other words, relational operator expressions act in the same way that the expression would in algebra. Constructs such as `1 <= x < 3` will compare `1` to `x` and `x` to `3`, not `1` to `x` and `1 <= x` to `3`.