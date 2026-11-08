This page describes variable declarations, assignments, naming conventions, scopes, and the type system in Epholang 0.2.0.

Epholang uses explicit type annotations and strict type checking. Variables must be declared with a type, and values assigned to them must match that type.

For a general overview of the language syntax, see [[Syntax Overview]].

## Variable Declarations

Variables are declared using the `:=` operator.

The general syntax is:

```text
name type := expression
```

For example:

```epholang
age int := 18
name str := "Alex"
active bool := true
temperature flt := 23.5
```

A declaration consists of three parts:

- An identifier (variable name).
- A type annotation.
- An initial value.

Type annotations are mandatory. Epholang does not infer variable types from their initial values.

The following declaration is invalid:

```epholang
value := 10
```

A type must always be specified explicitly.

### Supported Declaration Types

Variables can be declared using the following types:

- `int`
- `flt`
- `str`
- `bool`
- `none`
- `ls<int>`
- `ls<flt>`
- `ls<str>`
- `ls<bool>`
- `ls<none>`

Variables cannot be declared with the `type` type.

See [Built-in Types](#built-in-types) for more information.

## Variable Assignment

Variables in Epholang are mutable.

The `=` operator assigns a new value to an existing variable.

```epholang
age int := 18

age = 19
age = 20
```

The `:=` and `=` operators have different purposes:

| Operator | Purpose |
| :---: | :--- |
| `:=` | Declares a new variable |
| `=` | Assigns a new value to an existing variable |

An assignment does not change the declared type of a variable.

For example:

```epholang
value int := 10

value = 20
```

This is valid.

However, assigning a value of another type is not allowed:

```epholang
value int := 10

value = "Hello"
```

This produces a static error because `value` is declared as `int`, but the assigned value is `str`.

Epholang does not perform implicit type conversions.

Explicit conversions are available through the built-in `types` module. See [[Type Conversion]] or [[Modules]] for more information.

## Naming Rules

Variable names must follow the identifier rules described in [[Syntax Overview]].

An identifier must:

- Start with an ASCII letter (`a-z`, `A-Z`) or an underscore (`_`).
- Contain only ASCII letters, digits (`0-9`), and underscores.
- Not use a reserved name.

Epholang is case-sensitive.

For example, `value` and `Value` are different identifiers.

### Naming Conventions

Epholang has recommended naming conventions intended to improve code readability and consistency.

These conventions are recommendations, not syntax restrictions. The interpreter does not enforce naming styles.

| Element | Convention | Example |
| :---: | :---: | :--- |
| Variables | camelCase | `userName` |
| Functions | PascalCase | `CalculateSum` |
| Modules | lowercase | `strings` |
| Parameters | camelCase | `firstNumber` |
| Types | lowercase | `int`, `str`, `bool` |
| Constants | No separate convention | — |

Example:

```epholang
function CalculateSum(firstNumber int, secondNumber int) int {
    return int firstNumber + secondNumber
}

userAge int := 18
totalScore int := CalculateSum(userAge, 10)

Output("#{totalScore}\n")
```

The naming conventions do not affect how the interpreter parses or executes a program.

### Constants

Epholang 0.2.0 does not provide a dedicated constant declaration syntax.

Variables are mutable and can be reassigned after declaration, provided that the assigned value has the correct type.

## Reserved Names

Names belonging to built-in types, functions, and language keywords cannot be used for variables.

### Built-in Types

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

Names are checked using their exact capitalization.

For example, `Output` is reserved, but `output` is not.

Note that `func` is reserved even though the current function declaration syntax uses `function`.

## Unused Variables

Epholang requires declared variables to be used.

The static checker reports an error when a variable is declared but never referenced in an expression.

For example:

```epholang
value int := 10
```

This produces an error because `value` is never used.

To avoid this error, reference the variable:

```epholang
value int := 10

Output("#{value}\n")
```

Assignments alone do not count as using a variable. The variable must be referenced in an expression.

The same rule applies to:

- Function parameters.
- Loop variables.
- Module aliases.

Unused functions are also reported as static errors.

Unused declarations are detected during static checking, before program execution.

## Scope and Visibility

Epholang uses lexical scopes.

Variables declared in an outer scope are accessible from nested scopes.

For example:

```epholang
value int := 10

if true {
    Output("#{value}\n")
}
```

The variable `value` is accessible inside the conditional block.

However, variables declared inside a nested block are not accessible outside that block.

For example:

```epholang
if true {
    message str := "Hello"
}

Output("#{message}\n")
```

This produces an undefined variable error during static checking.

### Variable Redeclaration

A variable cannot be declared more than once.

This restriction also applies to nested scopes.

For example:

```epholang
value int := 10

value int := 20
```

This is invalid because `value` has already been declared.

The same restriction applies to nested scopes:

```epholang
value int := 10

if true {
    value int := 20
}
```

This is also invalid.

Epholang does not allow variable shadowing.

A declaration cannot reuse a name already declared in an outer scope.

Variable and function names also share a namespace and cannot be declared with the same name.

### Global Variables Inside Functions

Global variables can be accessed from functions.

For example:

```epholang
message str := "Hello, World!"

function GetMessage() str {
    return str message
}

Output("#{GetMessage()}\n")
```

This is valid.

However, assigning a new value to a global variable from inside a function is prohibited.

For example:

```epholang
value int := 10

function ChangeValue() none {
    value = 20
    return none null
}
```

This produces a static error because functions cannot assign to global variables.

Local variables and parameters can still be reassigned inside functions.

### Function Scope

Functions have their own execution scope.

They can access global variables, but they cannot access local variables belonging to the function that called them.

Functions can only be declared at the top level.

Declaring a function inside another function or a conditional block produces a static error.

## Built-in Types

Epholang 0.2.0 provides the following built-in types:

| Type | Description | Example |
| :---: | :--- | :--- |
| `int` | Signed integer values | `42` |
| `flt` | Floating-point values | `3.14` |
| `str` | Strings | `"Hello"` |
| `bool` | Boolean values | `true`, `false` |
| `none` | Absence of a value | `null` |
| `type` | Type information | `int` |
| `ls<T>` | Lists containing elements of type `T` | `ls<int>` |

### `int`

The `int` type represents signed 64-bit integer values.

The implementation uses Rust's `i64` representation.

```epholang
integer int := 42
negative int := (-10)
```

Integer literals must fit within the supported `i64` range.

Values outside this range produce an error.

### `flt`

The `flt` type represents 64-bit floating-point values.

The implementation uses Rust's `f64` representation.

```epholang
decimal flt := 3.14
negative flt := (-2.5)
```

Floating-point values must be finite.

Values that cannot be represented as finite `f64` numbers produce an error.

### `str`

The `str` type represents strings.

Strings are enclosed in double quotation marks.

```epholang
greeting str := "Hello, World!"
```

Strings support escape sequences and interpolation.

For example:

```epholang
name str := "Alex"

message str := "Hello, #{name}!"
```

Strings cannot contain literal newline characters.

Use `\n` to insert a newline.

See [[String Interpolation]] for more information.

### `bool`

The `bool` type represents Boolean values.

It has two possible values:

- `true`
- `false`

Example:

```epholang
enabled bool := true
disabled bool := false
```

Boolean values are used in conditional statements and logical expressions.

### `none`

The `none` type represents the absence of a value.

Its literal value is `null`.

```epholang
nothing none := null
```

`null` is the ordinary literal value of this type.

The `none` type can also be used as a function return type.

However, `none` cannot be used as a function parameter type.

### `type`

The `type` type represents type information.

Type names can also be used as values.

For example:

```epholang
Output(int)
Output(str)
Output(bool)
```

The built-in `TypeOf()` function returns a value of type `type`.

```epholang
value int := 10

Output("#{TypeOf(value)}\n")
```

Output:

```text
int
```

Variables cannot be declared with the `type` type.

Function parameters cannot use the `type` type either.

Type values can still be used directly in expressions and passed to functions that accept them.

## Lists and Generic Types

Lists use the `ls<T>` notation, where `T` represents the element type.

The supported element types are:

- `int`
- `flt`
- `str`
- `bool`
- `none`

Examples:

```epholang
numbers ls<int> := list<int>{1, 2, 3}

decimals ls<flt> := list<flt>{1.5, 2.5, 3.5}

names ls<str> := list<str>{"Alice", "Bob"}

flags ls<bool> := list<bool>{true, false}

values ls<none> := list<none>{null, null}
```

Every element must have exactly the declared element type.

For example, this list is invalid:

```epholang
numbers ls<int> := list<int>{1, "Hello", 3}
```

The second element has type `str`, while the list requires `int`.

### Empty Lists

Empty lists are supported.

Their element type must still be specified explicitly.

```epholang
numbers ls<int> := list<int>{}
```

### List Type Restrictions

The following restrictions apply:

- Nested lists are not supported.
- The `type` type is not supported as a list element type.
- Every element must match the declared element type.
- Lists cannot contain elements of mixed types.

For example, `ls<ls<int>>` is not a supported type.

### Modifying Lists

List elements can be reassigned:

```epholang
numbers ls<int> := list<int>{10, 20, 30}

numbers[1] = 100

Output("#{numbers[1]}\n")
```

The element type must remain unchanged.

Lists can also be modified using the built-in `Insert()` and `Remove()` functions.

See [[Lists]] for more information.

## Type Compatibility

Epholang uses strict type compatibility.

An expression assigned to a variable must have exactly the same type as the variable's declared type.

For example:

```epholang
number int := 10
text str := "Hello"

number = 20
text = "World"
```

These assignments are valid.

The following assignments are invalid:

```epholang
number int := 10

number = "Hello"
```

The assigned value has the wrong type.

There is no automatic conversion between `int`, `flt`, `str`, `bool`, and other types.

The same compatibility rules apply to:

- Variable initialization.
- Variable assignment.
- Function arguments.
- Function return values.
- List elements.
- List element assignments.

### Numeric Type Compatibility

`int` and `flt` are separate types.

They cannot be mixed in the same arithmetic operation without explicit conversion.

For example:

```epholang
integerValue int := 10
floatValue flt := 2.5
```

The following expression is invalid:

```epholang
result flt := integerValue + floatValue
```

Convert one of the values explicitly before performing the operation.

See [[Operators]] for more information about arithmetic operations.

## Type Conversion

Epholang 0.2.0 provides explicit type conversion through the built-in `types` module.

The module provides two functions:

- `types:Convert()` — converts a value to a specified type.
- `types:IsConvertible()` — checks whether a value can be converted to a specified type.

Both functions require the target type to be a literal type value.

Supported target types are:

- `int`
- `flt`
- `str`
- `bool`

### Convert()

General syntax:

```text
types:Convert(value, targetType)
```

Example:

```epholang
import "types" as types

text str := "42"
number int := types:Convert(text, int)

Output("#{number}\n")
```

The conversion target must be specified directly.

For example:

```epholang
types:Convert("42", int)
```

Using a variable containing a type value as the conversion target is not supported.

### Supported Conversions

The following conversions are supported:

| Source type | Target type | Conditions | Example |
| :---: | :---: | :---: | :---: |
| `int` | `int` | No conversion required | `74` → `74` |
| `int` | `flt` | The integer must be exactly representable as `f64` | `74` → `74.0` |
| `int` | `str` | Converts the integer to text | `74` → `"74"` |
| `flt` | `flt` | No conversion required | `74.0` → `74.0` |
| `flt` | `int` | The value must be a finite whole number within the `i64` range | `74.0` → `74` |
| `flt` | `str` | Converts the floating-point value to text | `74.0` → `"74.0"` |
| `str` | `str` | No conversion required | `"x y z"` → `"x y z"` |
| `str` | `int` | The string must represent a valid `i64` integer | `"74"` → `74` |
| `str` | `flt` | The string must represent a finite `f64` value | `"74.0"` → `74.0` |
| `str` | `bool` | The string must be exactly `true` or `false` | `"true"` → `true` |
| `bool` | `bool` | No conversion required | `true` → `true` |
| `bool` | `str` | Converts the Boolean value to text | `true` → `"true"` |

Conversions involving `none`, `type`, and lists are not supported.

### Conversion Examples

Integer to floating-point:

```epholang
import "types" as types

integerValue int := 42
floatValue flt := types:Convert(integerValue, flt)

Output("#{floatValue}\n")
```

Floating-point to integer:

```epholang
import "types" as types

floatValue flt := 42.0
integerValue int := types:Convert(floatValue, int)

Output("#{integerValue}\n")
```

String to integer:

```epholang
import "types" as types

text str := "123"
number int := types:Convert(text, int)

Output("#{number}\n")
```

String to Boolean:

```epholang
import "types" as types

text str := "true"
enabled bool := types:Convert(text, bool)

Output("#{enabled}\n")
```

A conversion that cannot be performed produces a runtime error.

For example, converting `"Hello"` to `int` is invalid.

### IsConvertible()

`IsConvertible()` checks whether a value can be converted to the requested type.

General syntax:

```text
types:IsConvertible(value, targetType)
```

It returns a `bool`.

Example:

```epholang
import "types" as types

text str := "123"

canConvert bool := types:IsConvertible(text, int)

Output("#{canConvert}\n")
```

Output:

```text
true
```

A failed conversion check returns `false` rather than performing the conversion.

For example:

```epholang
import "types" as types

text str := "Hello"

canConvert bool := types:IsConvertible(text, int)

Output("#{canConvert}\n")
```

Output:

```text
false
```

`IsConvertible()` is useful when a program needs to check a value before attempting a conversion.

For more information, see [[Modules]].

## Function Parameters and Return Types

Function parameters require explicit type annotations.

Function return types are also mandatory.

General syntax:

```text
function FunctionName(parameterName type, ...) returnType {
    statements
}
```

Example:

```epholang
function Add(firstNumber int, secondNumber int) int {
    return int firstNumber + secondNumber
}

result int := Add(10, 20)

Output("#{result}\n")
```

Both parameters have the type `int`, and the function declares `int` as its return type.

### Parameter Restrictions

Function parameters must have explicit types.

The following types cannot be used for parameters:

- `none`
- `type`

Parameters cannot have default values.

For example, the following syntax is invalid:

```epholang
function Greet(name str = "World") str {
    return str "Hello, #{name}!"
}
```

All parameters must be supplied when calling a function.

### Return Values

Return statements require an explicit type.

General syntax:

```text
return type expression
```

Example:

```epholang
function GetAge() int {
    return int 18
}

age int := GetAge()

Output("#{age}\n")
```

The type specified by `return` must match:

- The function's declared return type.
- The actual expression type.

A function must return a value on every possible execution path.

For example:

```epholang
function GetStatus(age int) str {
    if age > 17 {
        return str "Adult"
    } otherwise {
        return str "Minor"
    }
}

status str := GetStatus(18)

Output("#{status}\n")
```

Both branches return a value of type `str`.

A function that does not return a value on every possible execution path produces a static error.

Even functions returning `none` must explicitly return a value of type `none`.

For example:

```epholang
function PrintMessage() none {
    Output("Hello!\n")
    return none null
}

PrintMessage()
```

The `return` statement cannot be used outside a function.

For more information, see [[Functions]].

## Static Type Checking

Epholang performs static checking before program execution.

The checker examines variable declarations, assignments, expressions, function calls, and other language constructs.

Among other things, it detects:

- Assignments with incompatible types.
- Invalid variable declarations.
- Duplicate variable declarations.
- Variable shadowing.
- Undefined variables.
- Invalid function arguments.
- Incompatible function return values.
- Invalid list element types.
- Invalid operations on incompatible types.
- Invalid function declarations.
- Unused variables and parameters.
- Unused functions.
- Unused module aliases.
- Invalid variable scope access.
- Functions that do not return a value on every possible path.

Static checking also tracks variable scopes and verifies that variables are accessible where they are used.

The checker collects detected errors and reports them before execution.

### The `check` Command

The `check` CLI command performs static checking without executing the program.

```shell
epholang check program.epho
```

### The `run` Command

The `run` command performs static checking before execution.

```shell
epholang run program.epho
```

If static errors are detected, the program is not executed.

## Runtime Type Checking

Static checking does not replace runtime checks.

The interpreter also validates types while executing a program.

For example, it checks:

- Variable initialization values.
- Values assigned to existing variables.
- List element assignments.
- Function return values.
- Function arguments.
- List operations.
- Values passed to built-in functions and modules.

Runtime checks provide an additional layer of validation.

Some errors can only be detected at runtime because they depend on actual values rather than their declared types.

Examples include:

- Converting a string that does not represent the requested type.
- Converting a floating-point value outside the supported integer range.
- Performing division by zero.
- Accessing an invalid list index.
- Arithmetic overflow.

This means that a program can pass static checking and still encounter a runtime error.

## Examples

### A Valid Program

```epholang
import "types" as types

name str := "Alex"
age int := 18
active bool := true

age = 19

ageText str := types:Convert(age, str)

if active {
    Output("#{name} is #{ageText} years old.\n")
}
```

### An Invalid Assignment

```epholang
value int := 10

value = "Hello"
```

The assigned value has the wrong type.

### An Invalid Redeclaration

```epholang
value int := 10

value int := 20
```

The variable has already been declared.

### An Invalid Scope Access

```epholang
if true {
    message str := "Hello"

    Output("#{message}\n")
}

Output("#{message}\n")
```

The variable `message` is not accessible outside its declaration scope.

### An Invalid Type Conversion

```epholang
import "types" as types

text str := "Hello"
number int := types:Convert(text, int)

Output("#{number}\n")
```

The string cannot be converted to an integer, so the program encounters a runtime error.

## Notes

- Variable types must always be declared explicitly.
- Variables are mutable.
- Type compatibility is checked statically and at runtime.
- Implicit type conversions are not supported.
- Explicit conversions are available through the `types` module.
- Nested lists are not supported.
- Variables cannot be declared with the `type` type.
- Function parameters cannot use `none` or `type`.
- Default function parameters are not supported.
- Variable shadowing is prohibited.
- Unused declarations produce static errors.
- Naming conventions are recommendations and are not enforced by the interpreter.
- Epholang is experimental, and its syntax and behavior may change in future releases.

For additional implementation details, refer to [`src/main.rs`](https://github.com/ItsMeQuote/epholang/blob/main/src/main.rs).

## Next Steps

For more information about individual language features, see:

- [[Syntax Overview]]
- [[Operators]]
- [[Functions]]
- [[Lists]]
- [[Control Flow]]
- [[String Interpolation]]
- [[Modules]]
- [[Static Checking]]