# Define specification
The function define specification is detailed in the [[definitions page|Definitions]].

# Call specification
All functions are called with the syntax `<function>(a, b, c, ..., z)` where `<function>` represents any function object and `a, b, c, ..., z` represents an argument list. Each argument is placed into its respective parameter slot in the function. Then the expression within the function is evaluated, or the external implementation is called, and in both cases the result is returned. If too many or not enough arguments are provided, an error is thrown.

## Tuple Unpacking
Any tuple argument may be followed with ellipses (`...` or `..`) to unpack its values into arguments. For example:
```
addfour(a, b, c, d) = a + b + c + d
addfour(1, (2, 3)..., 4)
> 10
```
As many tuples may by unpacked as desired, and they may be unpacked into any argument slots desired. This feature is often used in conjunction with variable argument functions.

# Type specification
While functions themselves are an [[evaluated type|Type-evaluation]], they store an unevaluated expression, which is evaluated each time the function is called (unless the function is memoized).

## Display
### Literal
The function literal is also known as the [lambda expression](https://en.wikipedia.org/wiki/Anonymous_function). The function literal is `(a, b, c, ..., y[, z...]) -> <expression>`, where `a, b, c, ..., y[, z...]` represents a parameter list of any length, and `<expression>` represents any FAI expression. If exactly one argument is used, the parentheses surrounding the parameters may be ommitted. For example, `x -> x+1` is legal code. For no arguments, an empty set of parentheses are used for the parameter list.  The `memo` keyword may also be placed directly before the parametes but still within the parentheses to enable the memoize flag on the function. For example, `(memo x, y) -> x + y`. Parentheses must be used when `memo` is used, even if there is only one or zero parameters.

### String form
The string form of functions is `(a, b, c, ..., z) -> <expression>`, like the literal, except `<expression>` is as written, and not replaced with the actual function expression. If a function only takes a single parameter, the parentheses are dropped, like in the literal. The `memo` keyword will also be placed in the string form if the function is memoized. [[Externally-defined functions|Extensibility-control]] use `<external>` instead of `<expression>`.

## Operators
Functions only support the equality and inequality operators, though at some point they may support [pipelining](https://github.com/TheUnlocked/FAI-Language/issues/11) and/or composition.

# Other details
## Memoized flag
Each function object contains a memoized flag. Each time the function returns a value, if the memoized flag is on, the function will cache the memoized value. These memoized values may then be cleared with the [[update memo|Definitions#update-memo]] command.

## `self`
`self` is a [[reserved name|Reserved-names]] defined to be the function currently being called. It may be used in any function expression as a way to pass the current function as an argument or to call the current function recursively. This mainly helps alleviate the need for helper functions in FAI.

## Variable arguments
The last parameter in a parameter list may be followed with ellipses (`...` or `..`) to allow any number of arguments after all required arguments, which are packed into a tuple as the last parameter. For example:
```
sum(a, b...) = { a                       if length(b) = 0;
                 sum(a + b[0], b[1..]..) otherwise;
sum(5, 12, 16, -6, 2)
> 29    // 5 + 12 + 16 - 6 + 2
```
This feature is often used in conjunction with tuple unpacking, as seen in the example above.