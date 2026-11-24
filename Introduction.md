**0.3 Beta:** [Migration](Migration-to-0.3) · [Syntax](Syntax-Overview) · [Installation](Installation) · [CLI](CLI-Reference). The material below describes 0.2.

Welcome to **Epholang**, an experimental programming language designed around three core principles: **explicitness, readability, and strict static checking**.

Epholang explores a simple idea: what if a programming language prioritized clear rules, predictable behavior, and explicit decisions over convenience and established conventions?

The language is designed by [ItsMeQuote](https://github.com/ItsMeQuote) and implemented in Rust with AI assistance.

**Current version:** [Epholang Alpha (0.2.0)](https://github.com/ItsMeQuote/epholang/releases/tag/0.2.0)

---

## What Is Epholang?

Epholang is a statically checked, interpreted programming language.

Programs are analyzed before execution to detect problems such as incompatible types, unused variables, and missing return statements.

Unlike languages that allow implicit conversions or silently accept certain mistakes, Epholang deliberately enforces stricter rules.

Its main features include:

- **Explicit variable declarations** with required type annotations.
- **Static type checking** before program execution.
- **Typed functions** with explicit parameters and return values.
- **Conditional statements and loops** for controlling program flow.
- **Typed lists** with 1-based indexing.
- **String interpolation** using `#{...}`.
- **Standard modules** for strings, mathematics, and type conversions.
- **Structured error diagnostics** for syntax, static, and runtime errors.
- **Command-line tools** for running, checking, and inspecting programs.

Epholang currently uses a **tree-walking interpreter**. A native compiler is being considered for future development.

## Design Philosophy

Epholang is built around several deliberate design decisions.

### 1. One Way to Do a Thing

A language does not need multiple overlapping features to accomplish the same task.

Epholang aims to minimize unnecessary alternatives and keep its syntax and behavior consistent.

This does not mean every operation must have only one possible implementation. Rather, the language avoids adding redundant mechanisms without a clear reason.

### 2. Explicit Over Short

Epholang favors making important information visible in the source code.

For example, variable declarations require an explicit type:

```epholang
age int := 20
name str := "Epholang"
enabled bool := true
```

The language also distinguishes integers from floating-point numbers:

```epholang
count int := 10
ratio flt := 2.5
```

Implicit mixing of `int` and `flt` is not allowed.

When conversion is necessary, it must be requested explicitly.

### 3. Strict, Not Forgiving

Epholang treats certain problems as errors rather than warnings.

Examples include:

- Type mismatches.
- Unused variable declarations.
- Missing return statements.
- Invalid operations between incompatible types.

Static checking happens before the interpreter executes the program.

However, not every possible error can be detected statically. Some problems, such as invalid runtime values or arithmetic overflow, are reported during execution.

### 4. Tradition Is Not an Argument

Epholang does not automatically adopt a convention simply because other languages use it.

For example, lists are indexed starting from **1**, rather than 0.

```epholang
numbers ls<int> := list<int>{10, 20, 30}

Output(numbers[1])
```

Output:

```text
10
```

Negative numeric literals also follow a deliberate syntax:

```epholang
temperature int := (-5)
```

These choices are part of Epholang's language design rather than attempts to reproduce another programming language.

### 5. No Classical Object-Oriented Programming

Epholang does not use traditional object-oriented programming constructs such as:

- Classes.
- Inheritance.
- Object methods.

Instead, the language focuses on functions, explicit values, typed data, and straightforward control flow.

This does not rule out other forms of abstraction in future versions.

## A First Look at the Language

Consider the following program:

```epholang
import "math" as math

function Square(value int) int {
    return int value * value
}

numbers ls<int> := list<int>{1, 2, 3, 4}

loop number in numbers {
    Output("#{number} squared = #{Square(number)}\n")
}

Output("Total = #{math:Sum(numbers)}\n")
```

Output:

```text
1 squared = 1
2 squared = 4
3 squared = 9
4 squared = 16
Total = 10
```

This example demonstrates several fundamental Epholang features:

- Importing a built-in module.
- Declaring a typed function.
- Creating a typed list.
- Iterating with `loop`.
- Calling functions.
- Interpolating expressions into strings.

Notice that `Output()` does not automatically append a newline. The program uses `\n` explicitly.

## The Type System

Epholang uses explicit types to describe values and enforce rules.

| Type | Description |
| --- | --- |
| `int` | Signed 64-bit integer (`i64`) |
| `flt` | 64-bit floating-point number (`f64`) |
| `str` | String |
| `bool` | Boolean value |
| `none` | Absence-of-value type |
| `type` | Type values |
| `ls<T>` | Typed list |

For example:

```epholang
age int := 25
height flt := 1.75
name str := "Alice"
active bool := true

numbers ls<int> := list<int>{1, 2, 3}
```

Epholang does not allow implicit mixing of `int` and `flt` in arithmetic operations.

Conversions can be performed using the `types` module.

The language also applies strict precision rules to certain numerical operations.

For instance, integer division produces a floating-point result only when that result can be represented exactly.

```epholang
Output(5 / 2)
```

Output:

```text
2.5
```

An expression such as `1 / 3` results in a runtime error because its exact mathematical quotient cannot be represented in binary64.

See [[Variables and Types]] and [[Type System]] for more information.

## Functions and Naming Conventions

Functions use explicit parameter and return types.

```epholang
function Double(value int) int {
    return int value * 2
}

Output(Double(21))
```

Output:

```text
42
```

Epholang follows these naming conventions:

| Element | Convention | Example |
| --- | --- | --- |
| Functions | PascalCase | `CalculateTotal` |
| Variables | camelCase | `totalAmount` |
| Module aliases | camelCase | `math`, `strings` |
| Keywords | lowercase | `function`, `loop`, `return` |
| Built-in types | lowercase | `int`, `flt`, `str` |

Naming conventions are recommendations, not restrictions enforced by the interpreter.

Default function parameters are not supported.

## Control Flow

Epholang provides conditional statements using `if` and `otherwise`.

It also supports two forms of loops.

A conditional loop:

```epholang
counter int := 1

loop counter < 4 {
    Output("#{counter}\n")
    counter = counter + 1
}
```

A loop over a list:

```epholang
names ls<str> := list<str>{"Alice", "Bob"}

loop name in names {
    Output("Hello, #{name}!\n")
}
```

In version 0.2.0, the previous `cycle` keyword was replaced with `loop`.

See [[Control Flow]] for a detailed explanation.

## Standard Library

Epholang provides built-in functions and three standard modules.

### Built-in Functions

Core functions include:

- `Output()` — console output.
- `Input()` — console input.
- `Length()` — string or list length.
- `Includes()` — substring or list membership checks.
- `Insert()` — insert an element into a list.
- `Remove()` — remove an element from a list.
- `TypeOf()` — inspect the type of a value.

### Standard Modules

| Module | Purpose |
| --- | --- |
| `strings` | String manipulation and text operations |
| `math` | Mathematical operations and random integers |
| `types` | Explicit type conversions and convertibility checks |

Modules are imported explicitly:

```epholang
import "math" as math

Output(math:SquareRoot(81.0))
```

Output:

```text
9
```

Module functions use the syntax `alias:Function(...)`.

See [[Built-in Functions]], [[Strings Module]], [[Math Module]], and [[Types Module]] for the complete references.

## How Epholang Works

Epholang processes programs through several stages.

**1. Lexical analysis**

The lexer reads source code and produces tokens.

**2. Parsing**

The parser transforms tokens into an abstract syntax tree (AST).

**3. Static checking**

The program is analyzed for type errors and violations of language rules.

**4. Interpretation**

If the earlier stages succeed, the interpreter executes the program by evaluating its syntax tree.

Errors are categorized according to the stage at which they occur.

| Category | Description |
| --- | --- |
| Syntax error | Invalid source syntax |
| Static error | A violation detected before execution |
| Runtime error | A problem encountered while executing |

For a deeper explanation, see [[Architecture]] and [[Static Checking]].

## What Epholang Is Not

Epholang is an experimental language, and some capabilities are intentionally absent or not yet implemented.

Currently, it does not support:

- Classical object-oriented programming.
- Union types.
- Nested lists.
- User-defined modules.
- Custom types.
- Error handling as values.
- Native compilation.

Some of these features may be considered in future development.

The language is not intended to reproduce the feature set of Rust, Python, JavaScript, or other established languages.

Its purpose is to explore its own design principles and tradeoffs.

## Getting Started

Ready to try Epholang?

Start with these pages:

1. [[Installation]] — download or build Epholang.
2. [[Hello World]] — write and run your first program.
3. [[Syntax Overview]] — understand the basic syntax.
4. [[Variables and Types]] — learn how data is represented.
5. [[Functions]] — create reusable code.

You can also explore the [example programs](https://github.com/ItsMeQuote/epholang/tree/main/examples).

## Project and Development

Epholang is designed by [ItsMeQuote](https://github.com/ItsMeQuote).

Its implementation was developed with AI assistance. The language's syntax, semantics, and design decisions originate from its creator.

Epholang is open source and distributed under the MIT License.

- [GitHub Repository](https://github.com/ItsMeQuote/epholang)
- [Releases](https://github.com/ItsMeQuote/epholang/releases)
- [Issue Tracker](https://github.com/ItsMeQuote/epholang/issues)
- [Roadmap](https://github.com/ItsMeQuote/epholang/blob/main/ROADMAP.md)
- [Changelog](https://github.com/ItsMeQuote/epholang/blob/main/CHANGELOG.md)
- [Telegram Community](https://t.me/epholang)

---

**Next page: [[Installation]]**