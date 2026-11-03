This page provides an overview of Epholang 0.1.0 syntax. It introduces the basic language constructs, naming rules, expressions, and formatting conventions.

For detailed explanations of individual features, see the corresponding Language Guide pages.

## General Syntax

Epholang uses braces `{}` to delimit code blocks.

Statements can be separated by either:
- A newline.
- A semicolon (`;`).

Semicolons are optional when statements are already separated by newlines.

Example:

```epholang
output("First\n")
output("Second\n")
```

The same statements can be written on one line:

```epholang
output("First\n"); output("Second\n")
```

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
/* Outer comment.

  /*
  Nested comment.
  */

  Back to the outer comment.
*/
```

Single-line comments are not supported.

An unclosed block comment produces a syntax error.

## Identifiers

Identifiers are used to name variables, functions, and parameters.

An identifier must:
- Start with an ASCII letter (`a-z`, `A-Z`) or an underscore (`_`).
- Contain only ASCII letters, digits (`0-9`), and underscores after the first character.

Valid identifiers:

```epholang
name
myVariable
my_variable
_beautiful0Name
value123
MyFunction
```

Invalid identifiers:

```epholang
123value     /* starts with a number */
my-variable  /* uses a dash */
my variable  /* uses a space */
значение     /* uses non-ASCII characters */
```

Epholang is case-sensitive. For example, `value` and `Value` are different identifiers.

### Reserved Names

Certain names cannot be used for variables, functions, or parameters.

These include built-in functions, type names, and language keywords.

Examples:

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

## Variable Declarations and Assignments

Variables are declared using the `:=` operator.

General syntax:

```text
name type := expression
```

Example:

```epholang
age num := 18
name str := "Alex"
active bool := true
```

The `=` operator is used to assign a new value to an existing variable.

```epholang
age = 19
```

| Operator | Purpose |
| :---: | :---: |
| `:=` | Variable declaration |
| `=` | Assignment |

Variables have explicit types, and their types cannot be changed after declaration.

## Data Types and Literals

Epholang 0.1.0 supports the following types:

| Type | Description | Example |
| :---: | :---: | :---: |
| `num` | Numeric values | `42`, `3.14` |
| `str` | Strings | `"Hello"` |
| `bool` | Boolean values | `true`, `false` |
| `none` | Null value | `null` |
| `type` | Type values | `num`, `str` |
| `ls<T>` | Lists of elements of type `T` | `ls<num>{1, 2, 3}` |

## Operators

### Arithmetic Operators

| Operator | Operation |
| :---: | :---: |
| `+` | Addition |
| `-` | Subtraction |
| `*` | Multiplication |
| `/` | Division |
| `%` | Remainder |
| `^` | Exponentiation |

### Comparison Operators

| Operator | Operation |
| :---: | :---: |
| `==` | Equal |
| `!=` | Not equal |
| `<` | Less than |
| `>` | Greater than |

The operators `<=` and `>=` are not supported.

### Logical Operators

| Operator | Operation |
| :---: | :---: |
| `&&` | Logical AND |
| `||` | Logical OR |
| `!` | Logical NOT |

### Unary Minus

Negative numeric values must use parentheses.

```epholang
negative num := (-10)
```

## Expressions

Expressions produce values and can contain:

- Literals.
- Variables.
- Function calls.
- Arithmetic operations.
- Comparisons.
- Logical operations.
- List indexing.
- String interpolation.

Parentheses can be used to group expressions.

```epholang
result num := (2 + 3) * 4
```

### Operator Precedence

From highest to lowest precedence:

| Precedence | Operators |
| :---: | :---: |
| 6 | `^` |
| 5 | `*`, `/`, `%` |
| 4 | `+`, `-` |
| 3 | `==`, `!=`, `<`, `>` |
| 2 | `&&` |
| 1 | `||` |

Exponentiation is right-associative. Other binary operators at the same precedence level are left-associative.

## Functions

Functions are declared using the `func := function` syntax.

General structure:

```epholang
functionName func := function(parameters) returnType {
    /* Function body */
}
```

Example:

```epholang
greet func := function(name str) none {
    output("Hello, #{name}!\n")
}
```

Functions have explicitly declared parameter and return types.

Parameters can also have default values.

Function calls use parentheses:

```epholang
greet("Alex")
```

## Conditional Statements

Conditional statements use `if` and `otherwise`.

```epholang
if condition {
    /* Executed when the condition is true */
}
otherwise {
    /* Executed otherwise */
}
```

Additional conditions can be introduced using `otherwise if`.

```epholang
if score > 90 {
    output("Excellent\n")
}
otherwise if score > 70 {
    output("Good\n")
}
otherwise {
    output("Keep learning\n")
}
```

## 10. Loops

Epholang uses the `cycle` keyword for loops.

### Conditional Loop

```epholang
i num := 0

cycle i > 10 {
    i = i + 1
    output("#{i}\n")
}
```

The loop continues while its condition evaluates to true.

### List Iteration

```epholang
myList ls<str> := list<str>{"Start", "Hello", "World", "Hexer", "Cycle", "End"}

cycle item in myList {
    output("#{item}\n")
}
```

This form iterates over the elements of a list.

## Lists

Lists are declared using the `ls<T>` type notation.

List literals use the `list<T>{...}` syntax.

Example:

```epholang
numbers ls<num> := list<num>{10, 20, 30}
```

Elements are separated by commas.

Lists use one-based indexing.

```epholang
first num := numbers[1]
```

An element can be assigned a new value using its index:

```epholang
numbers[1] = 100
```

Nested lists are not supported in version 0.1.0.

## String Interpolation

String interpolation allows expressions to be embedded inside strings.

It uses the `#{...}` syntax.

```epholang
name str := "Alex"
output("Hello, #{name}!\n")
```

Expressions can also be embedded:

```epholang
number num := 10
output("Result: #{number * 2}\n")
```

Interpolation expressions must be on a single line.

### Escape Sequences

| Sequence | Meaning |
| :---: | :---: |
| `\n` | Newline |
| `\t` | Tab |
| `\"` | Double quotation mark |
| `\\` | Backslash |
| `\#` | Literal `#` |
| `\}` | Literal `}` |

Other unrecognized escape sequences preserve the backslash.

Strings cannot contain literal newline characters.

## Code Blocks

Code blocks are enclosed in curly braces.

They are used by functions, conditional statements, and loops.

Example:

```epholang
if true {
    value num := 10
    output("#{value}\n")
}
```

Statements inside a block follow the same newline and semicolon separation rules as statements outside blocks.

## Important Limitations

The following syntax restrictions apply to version 0.1.0:

- Single-line comments are not supported.
- `<=` and `>=` are not supported.
- Negative numeric literals require parentheses.
- Identifiers are restricted to ASCII letters, digits, and underscores.
- Strings cannot span multiple lines.
- Interpolation expressions cannot span multiple lines.
- Nested lists are not supported.
- Classical class and inheritance syntax is not available.

These limitations describe the current implementation and may change in future releases.

## Next Steps

For more detailed explanations, see:

- [[Variables and Types]]
- [[Expressions and Operators]]
- [[Functions]]
- [[Control Flow]]
- [[Lists]]
- [[String Interpolation]]