**0.3 Beta:** [Migration](Migration-to-0.3) · [Syntax](Syntax-Overview) · [Installation](Installation) · [CLI](CLI-Reference). The material below describes 0.2.

Welcome to the official documentation of **Epholang** — an experimental programming language built around **explicitness, readability, and strict static checking**.

Epholang takes a different approach to several familiar programming language conventions. It favors clear rules, explicit types, and predictable behavior over unnecessary complexity.

This Wiki is the central place to learn Epholang, explore its features, understand its implementation, and follow its development.

**Current release:** [Epholang 0.2.0 (Alpha)](https://github.com/ItsMeQuote/epholang/releases/tag/0.2.0)

---

## What is Epholang?

Epholang is a statically checked, interpreted programming language with several distinctive features:

- **Strict static checking** — catches type mismatches, unused variables, missing returns, and other errors before execution.
- **Explicit types** — including `int`, `flt`, `str`, `bool`, and typed lists.
- **Typed functions** — explicit parameter types, return types, and return statements.
- **Control flow** — conditional statements and two forms of `loop`.
- **1-based indexing** — list elements are indexed starting from 1.
- **String interpolation** — embed expressions using `#{...}`.
- **Standard modules** — built-in `strings`, `math`, and `types` modules.
- **Explicit conversions** — type conversions are performed deliberately rather than implicitly.
- **Command-line tools** — run programs, perform static checks, and inspect tokens or syntax trees.

Epholang currently uses a **tree-walking interpreter** with static analysis before execution.

A native compiler is among the project's possible future directions.

## Your First Epholang Program

Here is a small example demonstrating functions, lists, loops, and a standard module:

```epholang
import "math" as math

function Square(value int) int {
    return int value * value
}

numbers ls<int> := list<int>{1, 2, 3}

loop number in numbers {
    Output("#{number} squared = #{Square(number)}\n")
}

Output("Sum = #{math:Sum(numbers)}\n")
```

Output:

```text
1 squared = 1
2 squared = 4
3 squared = 9
Sum = 6
```

Epholang requires explicit types and follows several distinctive rules. For example, lists use 1-based indexing, and `Output()` does not automatically insert a newline.

Function names use **PascalCase by convention**, while variables typically use **camelCase**. These naming conventions are not enforced by the interpreter.

## Getting Started

You can download the latest available release or build Epholang from source.

### Download

Visit [GitHub Releases](https://github.com/ItsMeQuote/epholang/releases) to download the interpreter and Visual Studio Code extension.

### Build from Source

Install the [Rust toolchain](https://www.rust-lang.org/tools/install), then run:

```sh
git clone https://github.com/ItsMeQuote/epholang.git
cd epholang
cargo build --release
```

On Windows, the executable will be located at:

```text
target\release\epholang.exe
```

### Run a Program

```sh
epholang run program.epho
```

Or run an included example using Cargo:

```sh
cargo run -- run examples/03_loops.epho
```

The repository contains seven example programs demonstrating different language features.

See the [examples directory](https://github.com/ItsMeQuote/epholang/tree/main/examples).

---

## Documentation

The Wiki is organized into the following sections.

Some reference pages may not be available yet as the documentation is being expanded.

### Getting Started

Learn how to install Epholang, set up your development environment, and write your first programs.

Topics include:

- Installation and building from source
- Running `.epho` files
- Writing your first program
- Working with the command-line interface
- Setting up Visual Studio Code

### Language Reference

A detailed reference for Epholang's syntax and semantics.

Topics include:

- Variables and types
- Operators and expressions
- Functions and return values
- Conditions and loops
- Lists and indexing
- Strings and interpolation
- Comments
- Static checking and error handling

### Standard Library

Explore the built-in functions and modules.

| Module | Description |
| --- | --- |
| `strings` | String manipulation and text operations |
| `math` | Mathematical operations, aggregation, and random integers |
| `types` | Explicit type conversions and convertibility checks |

The standard library also includes functions such as `Output()`, `Input()`, `Length()`, `Includes()`, `Insert()`, `Remove()`, and `TypeOf()`.

### Tools and Editor Support

Learn how to work with Epholang using its command-line tools and editor integration.

Available CLI commands:

| Command | Description |
| --- | --- |
| `run` | Statically check and execute a program |
| `check` | Check a program without executing it |
| `tokens` | Display lexer tokens |
| `parse` | Display the syntax tree |

The VS Code extension provides syntax highlighting and snippets for Epholang.

### Language Internals

Explore how Epholang works internally.

Planned topics include:

- Lexical analysis
- Parsing and abstract syntax trees
- Static type checking
- Interpreter architecture
- Runtime value representation
- Error diagnostics

### Development and Contributing

Learn how to build, test, and contribute to the project.

Planned topics include:

- Building with Cargo
- Running automated tests
- Project structure
- GitHub Actions
- Reporting bugs and proposing improvements

---

## Design Philosophy

Epholang follows several guiding principles:

1. **One way to do a thing.** Avoid unnecessary overlap between language features.
2. **Explicit over short.** Prefer visible behavior over hidden conversions or assumptions.
3. **Strict, not forgiving.** Detect invalid programs as early as possible.
4. **Tradition is not an argument.** Familiar conventions are not automatically the best conventions.
5. **No classical OOP.** Epholang does not use classes, inheritance, or methods.

These principles influence the language's syntax, type system, standard library, and future development.

## Project Status

Epholang **0.2.0 Alpha** has been released.

This version introduces significant changes compared with 0.1.0, including:

- The separation of `num` into `int` and `flt`.
- A redesigned function declaration syntax.
- The `loop` keyword replacing `cycle`.
- New standard modules.
- PascalCase built-in function names.
- Expanded testing and improved tooling.

Epholang remains experimental. Future versions may introduce incompatible changes.

For the complete release history, see the [CHANGELOG](https://github.com/ItsMeQuote/epholang/blob/main/CHANGELOG.md).

For planned features and development priorities, see the [ROADMAP](https://github.com/ItsMeQuote/epholang/blob/main/ROADMAP.md).

## Project Links

- [GitHub Repository](https://github.com/ItsMeQuote/epholang)
- [Latest Releases](https://github.com/ItsMeQuote/epholang/releases)
- [Issue Tracker](https://github.com/ItsMeQuote/epholang/issues)
- [Example Programs](https://github.com/ItsMeQuote/epholang/tree/main/examples)
- [README](https://github.com/ItsMeQuote/epholang/blob/main/README.md)
- [Changelog](https://github.com/ItsMeQuote/epholang/blob/main/CHANGELOG.md)
- [Roadmap](https://github.com/ItsMeQuote/epholang/blob/main/ROADMAP.md)
- [Telegram Community (Russian)](https://t.me/epholang)

---

## About the Project

Epholang was designed by [ItsMeQuote](https://github.com/ItsMeQuote).

The language's syntax, semantics, rules, and design decisions originate from its creator, while the implementation was developed with AI assistance.

Epholang is distributed under the [MIT License](https://github.com/ItsMeQuote/epholang/blob/main/LICENSE).

**Welcome to Epholang — where explicitness matters.**
