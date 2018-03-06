# Define specification
The function define specification is detailed in the [[definitions page|Definitions]].

# Call specification
```
This section is incomplete
```

# Type specification
While functions themselves are an [[evaluated type|Type-evaluation]], they store an unevaluated expression, which is evaluated each time the function is called (unless the function is memoized).
## Memoized flag
Each function object contains a memoized flag. Each time the function returns a value, if the memoized flag is on, the function will cache the memoized value. These memoized values may then be cleared with the [[update memo|update#memo]] command.

## Display
### Literal
The function literal is also known as the [lambda expression](https://en.wikipedia.org/wiki/Anonymous_function). Currently the lambda literal is `lambda(a, b, c, ..., z: <expression>)`, where `a, b, c, ..., z` represents a parameter list of any length, and `<expression>` represents any FAI expression. It should be noted that this literal is in a **volatile** state as the function literal may be changed to [better match lambda calculus](https://github.com/TheUnlocked/FAI-Language/issues/17). The `memo` keyword may also be placed directly before the function literal to enable the memoize flag on the function.

### String form
The string form of functions is `lambda(a, b, c, ..., z: <expression>)`, like the literal, except `<expression>` is as written, and not replaced with the actual function expression. Like the literal, this form is volatile and may be replaced with `(a, b, c, ..., z) -> <expression>`, possibly including the actual expression as well. [[Externally-defined functions|Extensibility-control]] use `<external>` instead of `<expression>`.

## Operators
Functions only support the equality and inequality operators, though at some point they may support [pipelining](https://github.com/TheUnlocked/FAI-Language/issues/11) and/or composition.