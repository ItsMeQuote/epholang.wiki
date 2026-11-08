This page provides a detailed overview of Epholang 0.2.0 syntax. It describes the language's basic constructs, naming conventions, data types, expressions, operators, functions, modules, and formatting rules.

This page serves as a technical reference for the language syntax and its current limitations.

For detailed explanations and additional examples, see the corresponding Language Guide pages.

## General Syntax

Epholang uses curly braces `{}` to delimit code blocks.

Statements can be separated by either:

- A newline.
- A semicolon (`;`).

Semicolons are optional when statements are already separated by newlines.

Example:

```epholang
Output("First\n")
Output("Second\n")
```

The same statements can be written on one line:

```epholang
Output("First\n"); Output("Second\n")
```

Epholang is case-sensitive. Identifiers that differ only in capitalization are treated as different names.

For example, `value`, `Value`, and `VALUE` are three different identifiers.

## Comments

Epholang supports block comments using `/*` and `*/`.

```epholang
/* This is a comment */
```

Comments can span multiple lines:

```epholang
/*
  This is a multi-line comment.
  It can contain multiple lines of text.
*/
```

Block comments can also be nested:

```epholang
/*
  Outer comment.

  /*
    Nested comment.
  */

  Back to the outer comment.
*/
```

Single-line comments are not supported.

An unclosed block comment produces a syntax error.

## Identifiers

Identifiers are used to name variables, functions, parameters, and module aliases.

An identifier must:

- Start with an ASCII letter (`a-z`, `A-Z`) or an underscore (`_`).
- Contain only ASCII letters, digits (`0-9`), and underscores after the first character.

Valid identifiers:

```epholang
name
myVariable
my_variable
_beautiful1Name
value123
MyFunction
```

Invalid identifiers:

```epholang
123value     /* Starts with a number */
my-variable  /* Uses a dash */
my variable  /* Uses a space */
значение     /* Uses non-ASCII characters */
```

Identifiers are case-sensitive.

For example:

```epholang
value int := 10
Value int := 20
```

These are two different identifiers.

## Naming Conventions

Epholang has recommended naming conventions intended to improve code readability and consistency.

These conventions are recommendations, not syntax restrictions. The interpreter does not enforce naming styles.

| Element | Convention | Example |
|---|---|---|
| Variables | camelCase | `userName` |
| Functions | PascalCase | `CalculateSum` |
| Modules and aliases | lowercase | `math`, `strings` |
| Parameters | camelCase | `firstNumber` |
| Types | lowercase | `int`, `str`, `bool` |
| Constants | No separate convention | — |

Examples following the recommended conventions:

```epholang
import "math" as math

function CalculateSum(firstNumber int, secondNumber int) int {
    return int firstNumber + secondNumber
}

userAge int := 18
totalScore int := CalculateSum(userAge, 10)

Output("#{totalScore}\n")
```

Epholang does not provide a dedicated constant declaration syntax.

The naming conventions do not affect how the interpreter parses or executes a program.

## Reserved Names

Certain names are reserved and cannot be used for variables, functions, parameters, or module aliases.

### Type Names

- `int`
- `flt`
- `str`
- `bool`
- `none`
- `type`
- `ls`

### Built-in Functions

- `Length`
- `Output`
- `Input`
- `Includes`
- `Insert`
- `Remove`
- `TypeOf`

### Keywords and Literals

- `true`
- `false`
- `null`
- `loop`
- `if`
- `otherwise`
- `return`
- `func`
- `function`
- `in`
- `import`
- `as`
- `list`

Names are checked with their exact capitalization.

For example, `Output` is reserved, but `output` is not.

Note that `func` is reserved even though the current function declaration syntax uses `function`.

## Variable Declarations and Assignments

Variables are declared using the `:=` operator.

General syntax:

```text
name type := expression
```

Example:

```epholang
age int := 18
name str := "Alex"
active bool := true
```

The `=` operator is used to assign a new value to an existing variable.

```epholang
age = 19
```

| Operator | Purpose |
|---|---|
| `:=` | Variable declaration |
| `=` | Assignment |

Variables have explicitly declared types.

A variable's type cannot be changed after declaration. Assigning a value of a different type produces a static error.

For example:

```epholang
age int := 18
age = 19
```

This is valid.

However:

```epholang
age int := 18
age = "nineteen"
```

This produces a static error because the assigned value is a `str`, while the variable expects an `int`.

Epholang does not perform implicit type conversions.

## Data Types and Literals

Epholang 0.2.0 supports the following types:

| Type | Description | Example |
|---|---|---|
| `int` | Signed integer values (`i64`) | `42` |
| `flt` | Floating-point values (`f64`) | `3.14` |
| `str` | Strings | `"Hello"` |
| `bool` | Boolean values | `true`, `false` |
| `none` | Null value | `null` |
| `type` | Type values | `int`, `str` |
| `ls<T>` | Lists containing elements of type `T` | `ls<int>` |

Integer literals must fit within the supported `i64` range.

Floating-point literals must represent finite `f64` values.

### Boolean Literals

Boolean values are represented by:

```epholang
true
false
```

### Null Literal

The `null` literal represents a value of type `none`.

```epholang
value none := null
```

### Type Values

Type names can also be used as values.

For example:

```epholang
numberType type := int
```

However, variables cannot be declared with the `type` type itself.

Type values are particularly useful with functions from the `types` module:

```epholang
import "types" as types

value str := "42"
number int := types:Convert(value, int)
```

### List Types

Lists use the `ls<T>` notation.

Supported element types are:

- `int`
- `flt`
- `str`
- `bool`
- `none`

Examples:

```epholang
numbers ls<int> := list<int>{1, 2, 3}
names ls<str> := list<str>{"Alex", "Sam"}
flags ls<bool> := list<bool>{true, false}
```

Nested lists and lists containing type values are not supported.

## Operators

Epholang provides arithmetic, comparison, and logical operators.

### Arithmetic Operators

| Operator | Operation |
|---|---|
| `+` | Addition |
| `-` | Subtraction |
| `*` | Multiplication |
| `/` | Division |
| `%` | Remainder |
| `^` | Exponentiation |

Arithmetic operations require operands of compatible types.

`int` and `flt` values cannot be mixed in the same arithmetic operation without explicit conversion.

For example:

```epholang
first int := 10
second int := 5

sum int := first + second
product int := first * second
```

The following is not valid:

```epholang
result flt := 10 + 2.5
```

The operands have different types.

#### Division

Division always produces an `flt` result.

When dividing two integers, the mathematical result must be exactly representable as a binary64 floating-point value.

For example:

```epholang
first flt := 5 / 2
```

This is valid and produces `2.5`.

However, `1 / 3` produces a runtime error because its mathematical result cannot be represented exactly as a binary64 value.

Division by zero also produces a runtime error.

#### Exponentiation

The `^` operator performs exponentiation.

```epholang
result int := 2 ^ 3
```

For integer exponentiation, negative exponents are not supported.

### Comparison Operators

| Operator | Operation |
|---|---|
| `==` | Equal |
| `!=` | Not equal |
| `<` | Less than |
| `>` | Greater than |

The operators `<=` and `>=` are not supported.

Relational comparisons (`<` and `>`) require operands of the same numeric type.

Equality comparisons support compatible values of types `int`, `flt`, `str`, `bool`, and `type`, as well as lists of the same element type.

### Logical Operators

| Operator | Operation |
|---|---|
| `&&` | Logical AND |
| <code>\|\|</code> | Logical OR |
| `!` | Logical NOT |

Logical operators work with boolean values.

Example:

```epholang
first bool := true
second bool := false

result bool := first && second
anotherResult bool := first || second
negated bool := !first
```

The `&&` and `||` operators use short-circuit evaluation.

### Unary Minus

Negative numeric values must use parentheses.

```epholang
negativeNumber int := (-10)
negativeFloat flt := (-3.14)
```

The following syntax is not supported:

```epholang
negativeNumber int := -10
```

Unary minus can also be applied to an existing numeric expression:

```epholang
value int := 10
negativeValue int := (-value)
```

## Operator Precedence and Associativity

Operators are evaluated according to their precedence.

From highest to lowest binary precedence:

| Precedence | Operators |
|---|---|
| 6 | `^` |
| 5 | `*`, `/`, `%` |
| 4 | `+`, `-` |
| 3 | `==`, `!=`, `<`, `>` |
| 2 | `&&` |
| 1 | <code>\|\|</code> |

List indexing and prefix operators bind more tightly than binary operators.

Parentheses can be used to explicitly group expressions.

```epholang
result int := (2 + 3) * 4
```

Exponentiation is right-associative.

Other binary operators at the same precedence level are left-associative.

For example:

```epholang
result int := 2 ^ 3 ^ 2
```

This is interpreted as:

```epholang
result int := 2 ^ (3 ^ 2)
```

## Expressions

Expressions produce values and can contain:

- Literals.
- Variables.
- Function calls.
- Module function calls.
- Arithmetic operations.
- Comparisons.
- Logical operations.
- List indexing.
- String interpolation.

Parentheses can be used to group expressions.

Example:

```epholang
first int := 10
second int := 5

result int := (first + second) * 2
```

Expressions can also be used directly as function arguments:

```epholang
Output("Result: #{(first + second) * 2}\n")
```

## Functions

Functions are declared using the `function` keyword.

General syntax:

```text
function FunctionName(parameterName type, ...) returnType {
    statements
}
```

Example:

```epholang
function Square(value int) int {
    return int value * value
}
```

Functions must be declared at the top level and before they are used.

### Parameters

Function parameters require explicit types.

```epholang
function CalculateArea(radius flt) flt {
    return flt 3.14 * radius * radius
}
```

Multiple parameters are separated by commas.

Default parameter values are not supported.

### Return Values

Functions must declare their return type.

The `return` statement also requires an explicit type.

General syntax:

```text
return type expression
```

Example:

```epholang
function GetAge() int {
    return int 18
}
```

The type specified by `return` must match the function's declared return type and the actual expression type.

Every function must return a value on every possible execution path.

For conditional functions, every branch must guarantee a return, including the final `otherwise` branch.

Example:

```epholang
function GetStatus(age int) str {
    if age > 17 {
        return str "Adult"
    } otherwise {
        return str "Minor"
    }
}
```

### Function Calls

Function calls use the function name followed by parentheses.

```epholang
function Square(value int) int {
    return int value * value
}

result int := Square(5)
```

Functions use PascalCase by convention.

Parameters use camelCase by convention.

Neither convention is enforced by the interpreter.

## Imports and Modules

Epholang supports built-in modules.

Modules are imported using the `import` keyword.

General syntax:

```text
import "moduleName" as alias
```

Example:

```epholang
import "math" as math
import "strings" as strings
import "types" as types
```

The following built-in modules are available:

- `strings`
- `math`
- `types`

Import statements must appear at the beginning of the source file.

Each built-in module can only be imported once.

An alias is required for every import.

### Calling Module Functions

Module functions are called using the following syntax:

```text
moduleAlias:FunctionName(arguments)
```

Example:

```epholang
import "math" as math

numbers ls<int> := list<int>{10, 20, 30}

Output("#{math:Sum(numbers)}\n")
```

There must be no spaces around the colon (`:`).

For example:

```epholang
math:Sum(numbers)
```

The following forms are invalid:

```epholang
math : Sum(numbers)
math: Sum(numbers)
math :Sum(numbers)
```

Module names and aliases use lowercase by convention.

Module functions use PascalCase.

User-defined modules and arbitrary module imports are not supported in version 0.2.0.

For detailed module documentation, see [[Modules]].

## Conditional Statements

Conditional statements use `if` and `otherwise`.

General syntax:

```epholang
if condition {
    statements
} otherwise {
    statements
}
```

Example:

```epholang
age int := 20

if age > 17 {
    Output("Adult\n")
} otherwise {
    Output("Minor\n")
}
```

Conditions must evaluate to `bool`.

### Multiple Conditions

Additional conditions can be introduced using `otherwise if`.

```epholang
score int := 85

if score > 90 {
    Output("Excellent\n")
} otherwise if score > 70 {
    Output("Good\n")
} otherwise {
    Output("Keep learning\n")
}
```

An `otherwise` block is optional.

An `otherwise` statement without a preceding `if` produces a syntax error.

## Loops

Epholang uses the `loop` keyword for iteration.

Two loop forms are supported.

### Conditional Loop

A conditional loop continues while its condition evaluates to `true`.

General syntax:

```text
loop condition {
    statements
}
```

Example:

```epholang
counter int := 1

loop counter < 4 {
    Output("#{counter}\n")
    counter = counter + 1
}
```

The loop condition must have type `bool`.

### List Iteration

A loop can iterate over the elements of a list.

General syntax:

```text
loop item in listExpression {
    statements
}
```

Example:

```epholang
items ls<str> := list<str>{"first", "second", "third"}

loop item in items {
    Output("#{item}\n")
}
```

The iteration variable receives the type of the list elements.

The iteration variable is scoped to the loop body.

## Lists

Lists are declared using the `ls<T>` type notation.

List literals use the `list<T>{...}` syntax.

Example:

```epholang
numbers ls<int> := list<int>{10, 20, 30}
names ls<str> := list<str>{"Alex", "Sam"}
```

Elements are separated by commas.

Empty lists are supported:

```epholang
numbers ls<int> := list<int>{}
```

All elements in a list must have the same declared element type.

### Indexing

Lists use one-based indexing.

The first element has index `1`, not `0`.

```epholang
numbers ls<int> := list<int>{10, 20, 30}

first int := numbers[1]
second int := numbers[2]
```

List indexes must be positive, non-zero integers.

### Assigning List Elements

An existing list element can be assigned a new value using its index.

```epholang
numbers ls<int> := list<int>{10, 20, 30}

numbers[1] = 100
```

The assigned value must match the list's element type.

### List Limitations

The following restrictions apply:

- Nested lists are not supported.
- List element types must be compatible with the declared list type.
- Indexing requires an `int`.
- Indexing starts at `1`.
- Index `0` and negative indexes are invalid.

For more information, see [[Lists]].

## String Interpolation

String interpolation allows expressions to be embedded inside strings.

It uses the `#{...}` syntax.

Example:

```epholang
name str := "Alex"

Output("Hello, #{name}!\n")
```

Expressions can also be embedded:

```epholang
number int := 10

Output("Result: #{number * 2}\n")
```

Function calls and module function calls are also supported inside interpolation.

```epholang
function Square(value int) int {
    return int value * value
}

number int := 5

Output("Square: #{Square(number)}\n")
```

Interpolation expressions must be on a single line.

Empty interpolation expressions are not allowed.

For example, `#{}` produces a syntax error.

## Escape Sequences

Strings support the following escape sequences:

| Sequence | Meaning |
|---|---|
| `\n` | Newline |
| `\t` | Tab |
| `\"` | Double quotation mark |
| `\\` | Backslash |
| `\#` | Literal `#` |
| `\}` | Literal `}` |

Other unrecognized escape sequences preserve the backslash.

For example, an unrecognized escape such as `\q` remains a backslash followed by `q`.

Strings cannot contain literal newline characters.

To include a newline in the resulting string, use `\n`.

When writing a string literal inside an interpolation expression, quotation marks must be escaped as `\"`.

## Code Blocks and Scopes

Code blocks are enclosed in curly braces.

They are used by:

- Functions.
- Conditional statements.
- Loops.

Example:

```epholang
if true {
    value int := 10
    Output("#{value}\n")
}
```

Statements inside a block follow the same newline and semicolon separation rules as statements outside blocks.

### Variable Scope

Variables declared inside a block are local to that block.

They cannot be accessed outside their declaring scope.

Epholang does not allow a variable to shadow an existing variable from an outer scope.

For example, declaring another variable with the same name in a nested block produces a static error.

Functions have their own execution scope.

They cannot access local variables belonging to the function that called them.

Functions can read global variables, but assigning to a global variable from inside a function is not allowed.

Function declarations are only permitted at the top level.

## Static Checking Rules

Epholang performs static checking before executing a program.

The static checker detects several classes of errors.

### Type Checking

- Variable initializers must match their declared types.
- Assignments must preserve the declared variable type.
- Function arguments must match parameter types.
- Return expressions must match the declared return type.
- Conditions must have type `bool`.
- List elements must match the list's element type.
- Mixed numeric operations require explicit conversion.

### Declaration Checking

- Duplicate declarations are rejected.
- Variable shadowing is not allowed.
- Reserved names cannot be declared.
- Functions must be declared at the top level.
- Functions must be declared before use.
- Imports must appear at the beginning of the file.
- A built-in module cannot be imported more than once.

### Function Checking

- Parameters require explicit types.
- Default parameter values are not supported.
- Return statements are only allowed inside functions.
- Every function must return a value on every possible execution path.
- Statements after a guaranteed return are unreachable.
- Unused functions and parameters are errors.

### Unused Declarations

The static checker reports unused:

- Variables.
- Parameters.
- Functions.
- Module aliases.

These are errors rather than warnings.

The `check` CLI command performs static checking without executing the program.

The `run` command performs static checking first and executes the program only if no static errors are detected.

## Important Limitations

The following restrictions apply to Epholang 0.2.0:

- Single-line comments are not supported.
- `<=` and `>=` are not supported.
- Negative numbers require parentheses.
- Identifiers are restricted to ASCII letters, digits, and underscores.
- Strings cannot contain literal newlines.
- String interpolation expressions cannot span multiple lines.
- Nested lists are not supported.
- Default function parameters are not supported.
- Functions cannot be declared inside other functions or blocks.
- User-defined modules are not supported.
- User-defined types are not supported.
- Classes and inheritance are not available.
- There is no dedicated constant declaration syntax.
- Implicit type conversions are not performed.
- Mixed `int` and `flt` arithmetic is not supported without explicit conversion.

These limitations describe the current implementation and may change in future releases.

## Next Steps

For more detailed explanations of individual language features, see:

- [[Variables and Types]]
- [[Operators]]
- [[Functions]]
- [[Control Flow]]
- [[Lists]]
- [[String Interpolation]]
- [[Modules]]
- [[Static Checking]]