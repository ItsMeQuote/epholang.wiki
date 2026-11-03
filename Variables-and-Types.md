This page describes variable declarations, assignments, scopes, and the type system in Epholang 0.1.0.

Epholang uses explicit type annotations and strict type checking. Variables must be declared with a type, and values assigned to them must match that type.

## Variable Declarations

Variables are declared using the `:=` operator.

The general syntax is:

```text
name type := expression
```

For example:

```epholang
age num := 18
name str := "Alex"
active bool := true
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

## Variable Assignment

Variables in Epholang are mutable.

The `=` operator assigns a new value to an existing variable.

```epholang
age num := 18

age = 19
age = 20
```

The `:=` and `=` operators have different purposes:

| Operator | Purpose |
| :---: | :---: |
| `:=` | Declares a new variable |
| `=` | Assigns a new value to an existing variable |

An assignment does not change the declared type of a variable.

For example:

```epholang
value num := 10

value = 20
```

This is valid.

However, assigning a value of another type is not allowed:

```epholang
value num := 10

value = "Hello"
```

This produces a type error because `value` is declared as `num`, but the assigned value is `str`.

## Naming Rules

> Variable names follow the identifier rules described in [[Syntax Overview]].

An identifier must:
- Start with an ASCII letter or an underscore.
- Contain only ASCII letters, digits, and underscores.
- Not use a reserved name.

Epholang is case-sensitive.

For example, `value` and `Value` are different identifiers.

### Reserved Names

Names belonging to built-in functions, types, and language keywords cannot be used for variables.

Examples include:

- `num`.
- `str`.
- `bool`.
- `none`.
- `type`.
- `ls`.
- `list`.
- `length`.
- `output`.
- `insert`.
- `remove`.
- `typeOf`.
- `true`.
- `false`.
- `null`.
- `cycle`.
- `if`.
- `otherwise`.
- `return`.
- `func`.
- `function`.
- `in`.

## Unused Variables

Epholang requires declared variables to be used.

The static checker reports an error when a variable is declared but never referenced in an expression.

For example:

```epholang
value num := 10
```

This produces an error:

```text
Error: Unused variable 'value'
```

To avoid this error, use the variable:

```epholang
value num := 10

output("#{value}\n")
```

Assignments alone do not count as using a variable. The variable must be referenced in an expression.

The same rule applies to function parameters and loop variables.

Unused variables are reported during static checking, before program execution.

## Scope and Visibility

Epholang uses lexical scopes.

Variables declared in an outer scope are accessible from nested scopes.

For example:

```epholang
value num := 10

if true {
    output("#{value}\n")
}
```

The variable `value` is accessible inside the conditional block.

However, variables declared inside a nested block are not accessible outside that block.

For example:

```epholang
if true {
    value num := 10
}

output("#{value}\n")
```

This produces an undefined variable error during static checking.

### Variable Redeclaration

A variable cannot be declared more than once.

This includes attempts to redeclare a variable in an outer scope.

For example:

```epholang
value num := 10

value num := 20
```

This is invalid because `value` has already been declared.

The same restriction applies to nested scopes:

```epholang
value num := 10

if true {
    value num := 20
}
```

This is also invalid.

Epholang does not allow variable shadowing.

### Global Variables Inside Functions

Global variables can be accessed from functions.

However, assigning a new value to a global variable from inside a function is prohibited.

For example:

```epholang
value num := 10

show func := function() none {
    output("#{value}\n")
}

show()
```

This is valid.

But the following is not:

```epholang
value num := 10

change func := function() none {
    value = 20
}
```

The function cannot assign to the global variable `value`.

Local variables and parameters can still be reassigned inside functions.

## Built-in Types

Epholang 0.1.0 provides several built-in types.

| Type | Description |
| :---: | :---: |
| `num` | Numeric values |
| `str` | Strings |
| `bool` | Boolean values |
| `none` | Null value |
| `type` | Type information |

### `num`

The `num` type represents numeric values.

Both integers and decimal numbers use the same type.

```epholang
integer num := 42
decimal num := 3.14
```

The implementation represents numeric values using Rust's `f64` type.

Numeric values must be finite. Values outside the supported numeric range produce an error.

Negative numeric literals use parentheses:

```epholang
negative num := (-10)
```

There is no separate integer type or floating-point type in version 0.1.0.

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

###`none`

The `none` type represents the absence of a value.

Its literal value is `null`.

```epholang
nothing none := null
```

`null` is the only ordinary literal value of this type.

The `none` type can also be used as a function return type.

### `type`

The `type` type represents type information.

It is primarily used by the built-in `typeOf()` function.

For example:

```epholang
value num := 10

output("#{typeOf(value)}\n")
```

Output:

```text
num
```

`typeOf()` returns a value of type `type`, whose displayed value is the name of the inspected value's type.

Variables cannot be declared with the `type` type.

## Lists and Generic Types

Lists have an element type specified using the `ls<T>` notation.

The supported element types are:

- `num`
- `str`
- `bool`
- `none`

Examples:

```epholang
numbers ls<num> := list<num>{1, 2, 3}

names ls<str> := list<str>{"Alice", "Bob"}

flags ls<bool> := list<bool>{true, false}

values ls<none> := list<none>{null, null}
```

Every element must have exactly the declared element type.

For example, this list is invalid:

```epholang
numbers ls<num> := list<num>{1, "Hello", 3}
```

The second element has type `str`, while the list requires `num`.

### List Type Restrictions

Nested lists are not supported.

For example, a type such as `ls<ls<num>>` is invalid.

The `type` type is also not supported as a list element type.

### Modifying Lists

List elements can be reassigned:

```epholang
numbers ls<num> := list<num>{10, 20, 30}

numbers[1] = 100
```

The element type must remain unchanged.

Lists can also be modified using the built-in `insert()` and `remove()` functions.

See [[Lists]] for more information.

## Type Compatibility

Epholang uses strict type compatibility.

An expression assigned to a variable must have exactly the same type as the variable's declared type.

For example:

```epholang
number num := 10
text str := "Hello"

number = 20
text = "World"
```

These assignments are valid.

The following assignments are invalid:

```epholang
number = "Hello"
text = 10
```

There is no automatic conversion between `num`, `str`, `bool`, and other types.

The same compatibility rules apply to:
- Variable initialization.
- Variable assignment.
- Function arguments.
- Function return values.
- List elements.
- List element assignments.

## Type Conversion

Epholang 0.1.0 does not provide general-purpose explicit or implicit type conversion.

For example, assigning a string to a numeric variable is not allowed.

String interpolation can display values of different types as text, but this does not change the original value's type.

The `typeOf()` function provides type information rather than converting values.

## Function Parameters and Return Types

Function parameters require explicit type annotations.

Function return types are also mandatory.

Example:

```epholang
add func := function(a num, b num) num {
    result num := a + b
    return num result
}
```

Both parameters have the type `num`, and the function declares `num` as its return type.

The value returned must match the declared return type.

Parameters can have default values:

```epholang
greet func := function(name str = "World") none {
    output("Hello, #{name}!\n")
}
```

Parameters with default values must appear after all required parameters.

Function parameters cannot use the `none` or `type` types.

For more information, see [[Functions]].

## Static Type Checking

Epholang performs static checking before program execution.

The checker examines variable declarations, assignments, expressions, function calls, and other language constructs.

Among other things, it detects:

- Assignments with incompatible types.
- Invalid variable declarations.
- Duplicate variable declarations.
- Undefined variables.
- Invalid function arguments.
- Incompatible function return values.
- Invalid list element types.
- Invalid operations on incompatible types.

Static checking also tracks variable scopes and verifies that variables are accessible where they are used.

The checker collects detected errors and reports them before execution.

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

Runtime checks provide an additional layer of validation during execution.

This means type compatibility is checked both before execution and when the corresponding operations are performed.

## Examples

### A Valid Program

```epholang
name str := "Alex"
age num := 18
active bool := true

age = 19

if active {
    output("#{name} is #{age} years old.\n")
}
```

### An Invalid Assignment

```epholang
value num := 10

value = "Hello"
```

The assigned value has the wrong type.

### An Invalid Redeclaration

```epholang
value num := 10
value num := 20
```

The variable has already been declared.

### An Invalid Scope Access

```epholang
if true {
    message str := "Hello"
}

output("#{message}\n")
```

The variable `message` is not accessible outside its declaration scope.

## Notes

This page describes the type system and variable behavior implemented in Epholang 0.1.0.

Epholang is experimental and its syntax and behavior may change in future versions.

For additional details, refer to the interpreter implementation in `src/main.rs`.

## Next Steps

- [[Syntax Overview]]
- [[Operators]]
- [[Functions]]
- [[Lists]]
- [[Control Flow]]
- [[Interpolation]]