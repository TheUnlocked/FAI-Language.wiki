This article assumes you already know how to [[use the fai interpreter|Use-fai]].

If you're already a veteran programmer, here's what you need to know:

* This language is purely functional, and does not support a "do" expression.
* FAI supports the four basic math operators, as well as `^` for exponentiation, `||` for concatenation (this should mostly be saved for strings and tuples and vectors), and `+-` for the "plus-minus" operator (we'll get to that later!). Normal order of operations applies.
* `or`, `and`, and `is` are also binary operators, with `and` and `or` taking precedence over all other binary operators including `is`. `is` checks if two objects are the same, like how `==` works in many languages.
* These are the relational operators, and they work like how relational operators work in math: `=`, `~=`, `<`, `<=`, `>`, `>=`.
* Numbers support scientific notation with "e" (like `4.32e12`), and that can be either upper or lowercase.
* Numbers can be made imaginary by putting an `i` on the end. `i` on its own represents `1i`.
* Vectors and tuples use brackets `<>` and `()` respectively and comma-separated values. Vectors may have no fewer than one element, and a zero-element tuple is `(,)`.
* An absolute value/magnitude operator exists with the form `|x|`.
* Two numbers may be multiplied with the form `2a`, `(2+3)(9-6)`, `a(b)`, or other things like that.
* Functions are defined like `f(x) = x + 1`. Arguments are comma-separated
* No statement terminator is necessary. Statements are greedy however, so if you want to force a line termination, use `.` at the end of the statement.
* if expressions are in the format `{<expr1> if <cond1>; <expr2> if <cond2>; <expr3> if <cond3>; <else-expr> otherwise;`. The final semicolon is optional, though it can help reduce ambiguity and improve clarity.
* The function literal looks like `(a, b) -> a + b` or `x -> x+1` or `() -> 6`.
* Inside of a function, the `self` name is automatically bound to the function it is called within.
* Functions can be memoized automatically by putting the keyword `memo` before their definition. The same can be done for anonymous functions except `memo` is placed as the first thing inside of the parentheses, and no comma follows it. e.g. `(memo x) -> {1 if x < 1; self(x-1)+self(x-2) otherwise;`
* Unions allow you to bind multiple values to a single variable. Each value is interacted with independently. Unions may only hold unique elements, and non-unique elements will be dissolved into just one value. If a union has one or zero values, it is dissolved into a non-union value or `undefined` respectively. The syntax for unions is `(<expr1> | <expr2> | <expr3>)`
* Given unions, `+-` does what it does in math, and can be used as both a prefix and infix operator.
* Other prefix operators are `-` for negation (works on vectors) and `~` for not.
* FAI uses `true` and `false` for the boolean values.
* `undefined` represents a lack of values, somewhat the opposite of a union. When used with any operator, the result will be `undefined`. The one exception is the `is` operator.
* Collection-type objects can be indexed with `[]` brackets, with `..` or `...` for ranges. Ranges do not need to have a start or end value, and if no values can legally be returned, `undefined` is instead.
* Functions may have variable arguments by putting `..` or `...` after the last argument. All extra arguments are packed into a tuple and assigned to that last argument.
* Tuples may be unpacked into arguments by adding `..` or `...` after them in a parameter context.
* Most math functions are built in with their normal CS names.
* `length` is built-in
* A type system skeleton exists, but its details are outside of the scope of this document.

```
this page may not be complete.
```