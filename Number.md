# Number
Numbers are an [[evaluated type|Type-evaluation]] in FAI which stores a [complex number](https://en.wikipedia.org/wiki/Complex_number). Numbers use [double precision](https://en.wikipedia.org/wiki/Double-precision_floating-point_format) floating-point values for both the real and imaginary parts.

## Display
### Literal
The number literal allows for the following types of constructs:

`10`  
`1.1`  
`.5`  
`13.2i`  
`i`  
`1.2e6`  
`7.8E-5i`

For a more specific explanation, any decimal number or integer may be used, and `i` may be appended to it if it is an imaginary number, or `i` on its own may be used to represent `1i`. For scientific notation, an `e` or `E` character followed by an integer n before the optional `i` character will multiply the value by 10<sup>n</sup>.

You may notice that there is no support for the `a+bi` format in number literals. Due to [[order of operations|Order-operations]] in FAI, an `a+bi` literal is not necessary for that form to parse correctly.

### String form
Numbers are rendered in the `a+bi` format with a `0` before the decimal point if applicable. If there is no imaginary or real part, the Number will display as `a` or `bi` respectively. If the imaginary part is `1` or `-1`, `bi` will be rendered as `i` or `-i` respectively.

## Operators
Numbers support all [[arithmetic operators|Binary-operators]] as well as the `-` [[prefix|Prefix-operators]]. Numbers are also the only type to support [[relational operators|Binary-operators]]. Like all types, numbers support the equality and inequality operators.

## Built-ins
The [[Number built-in package|Number-builtins]] contain a large number of built-ins for numbers.