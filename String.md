Strings are an [[evaluated type|Type-evaluation]] in FAI which stores any unicode text string.

## Display
### Literal
The string literal is simply a unicode string surrounded with `"` characters. It supports a number of `\` escape characters:

`\\` - Backslash  
`\"` - Double quote  
`\b` - Backspace  
`\f` - Form feed  
`\n` - New line  
`\r` - Carriage return  
`\t` - Horizontal tab  
`\v` - Vertical quote

### String form
The string form of strings is the complete unicode value of that string.

## Operators
String support the `+` [[concatonation operator|Binary-operators]], as well as the [[index operator|Index-operator]]. Like all types, strings also support the equality and inequality operators.

## Built-ins
While strings do not currently have any built-ins, they will in the future.