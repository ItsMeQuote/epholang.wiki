# Introduction

## What Is Epholang?

Epholang is an experimental programming language designed around explicit syntax, strict static checking, and predictable behavior.

The project does not pursue a specific industry, programming paradigm, or particular use case. It is an independently developed language whose design reflects the author's personal preferences and ideas about programming languages.

Epholang takes inspiration from several existing languages, including Go, Rust, and Python, while also incorporating its own design decisions.

The name *Epholang* does not have a particular meaning. It was chosen simply as the name of the project.

## Background

Epholang began as an attempt to create a programming language that better matched its author's preferences.

Go was one of the languages considered, but it did not fully meet those preferences. Rather than settling on an existing language, the author decided to develop a language of their own.

Development began around October 15, 2026. A Russian-language Telegram channel was also created around the beginning of the project to share updates and attract interested people.

The original plan was to create a compiler. However, implementing an interpreter was a more accessible starting point, so the compiler was postponed.

The initial interpreter was developed with AI assistance. The language itself and its design decisions are attributed to the project author.

## Design Principles

The current design follows several principles documented in the project README:

- **One way to do a thing.** Avoid unnecessary overlapping features.
- **Explicit over short.** Readability is more important than minimizing code length.
- **Strict, not forgiving.** Certain problems, such as type mismatches and unused variables, are treated as errors.
- **Visible changes.** Changes to variable values should be apparent in the source code.
- **Tradition is not an argument.** Existing conventions are not automatically accepted. For example, lists use one-based indexing.
- **No classical OOP.** The language does not use classes, inheritance, or methods.

These principles describe the current design direction. They do not imply that every part of the language is complete or that its design will never change.

## Current Implementation

As of version 0.1.0, Epholang uses a tree-walking interpreter implemented in Rust.

Program execution involves a static checking pass before interpretation. The checker attempts to detect problems before the program starts, while runtime checks are also retained.

The implementation distinguishes three kinds of errors:

- **Syntax errors:** detected while parsing source code.
- **Static errors:** detected before execution. All detected static errors are reported together.
- **Runtime errors:** detected during program execution.

A native compiler was part of the original plan, but it has not yet been implemented.

## Language Overview

The current implementation includes:

- Explicit variable declarations and assignments.
- Static type checking.
- Functions with typed parameters and return types.
- Conditional statements.
- Loops.
- Lists with one-based indexing.
- String interpolation.
- Built-in functions for output, list operations, length, and type inspection.

The language currently has the following types:

- `num`
- `str`
- `bool`
- `none`
- `type`
- `ls<T>` — lists of supported element types.

For a detailed explanation of syntax and behavior, see the Language Reference.

## Who Might Be Interested?

Epholang may be interesting to:

- Beginners who want to explore a small programming language.
- Developers familiar with Go, Rust, or Python.
- People interested in programming language implementation.
- Developers curious about interpreters and static checking.
- Anyone interested in experimenting with a language that makes different design choices from mainstream languages.

Epholang can be explored by beginners, but it is not currently recommended as someone's only first programming language. Version 0.1.0 lacks some basic capabilities commonly expected from general-purpose languages.

## Current Status

Epholang is an early experimental project under active development.

The current implementation is functional, but it is incomplete. Some features are missing, and syntax or behavior may change between releases, including through breaking changes.

Some currently missing capabilities include:

- User input through `input()`.
- Union types.
- Nested lists.
- Error handling as values.
- Native compilation.

These and other possible improvements are tracked in the project roadmap. Planned features should not be considered implemented until they are actually available in a release.

## Project Resources

- [GitHub Repository](https://github.com/ItsMeQuote/epholang)
- [README](https://github.com/ItsMeQuote/epholang/blob/main/README.md)
- [Examples](https://github.com/ItsMeQuote/epholang/tree/main/examples)
- [Roadmap](https://github.com/ItsMeQuote/epholang/blob/main/ROADMAP.md)
- [Releases](https://github.com/ItsMeQuote/epholang/releases)
- [VS Code Extension](https://github.com/ItsMeQuote/epholang/tree/main/editors/vscode)

## Where to Go Next?

If you are new to Epholang, the recommended reading order is:

1. [[Installation]]
2. [[Quick Start]]
3. [[Language Overview]]
4. [[Language Reference]]

If you are interested in how Epholang works internally, see the Interpreter Architecture page.