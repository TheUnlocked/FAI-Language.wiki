# FAI Language Wiki
[[Wiki contributing guidelines|Wiki-contributing-guidelines]]

## Get Started
* [[Running .NET FAI|Use-fai]]
* [[Quick start|Quick-start]]

## Draft 1.0 Specification
### Types
* [[Number|Number]]
* [[Function|Function#type-specification]]
* [[Boolean|Boolean]]
* [[String|String]]
* [[Union|Union]]*
    * [[Undefined|Undefined]]**
* [[Vector|Vector]]
* [[Tuple|Tuple]]

\* Ignoring implementation details, a union is not a type per say, but rather multiple values bound into a common name.

\** The precise meaning of `undefined` is still in flux, but the primary idea is that undefined represents a lack of any values so, similar to unions, `undefined` would not exactly be a "type."

### Statements
* [[Import|Import]]
* [[Definition|Definitions]]

### Non-Literal Expressions
* [[Invoke expression|Function#call-specification]]
* [[Relational operators|Relational-operators]]
* [[Binary operators|Binary-operators]]
* [[Prefix operators|Prefix-operators]]
* [[Piecewise expression|Piecewise-expression]]
* [[Index operator|Index-operator]]

### Externally-provided constraints and features
* [[Reserved names|Reserved-names]]
* [[Built-ins (Standard Library)|Builtins]]
    * [[Number built-ins|Number-builtins]]
    * [[Collection built-ins|Collection-builtins]]
    * [[Type built-ins|Type-builtins]]
* [[Importers|Import#importers]]

### Other Details
* [[Order of operations|Order-operations]]
* [[Scope|Scope]]
* [[Errors|Errors]]
* [[Union display notation|Union-notation]]
* [[Type evaluation|Type-evaluation]]
