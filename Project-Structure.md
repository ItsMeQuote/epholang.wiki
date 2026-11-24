# Project structure

The [Epholang repository](https://github.com/ItsMeQuote/epholang) contains the language implementation, editor extension, documentation, examples, bilingual site and release automation.

| Path | Responsibility |
| --- | --- |
| src/main.rs | Source spans and diagnostics, lexer, parser, AST, static checks, interpreter, built-ins, modules and CLI |
| src/formatter.rs | EphoFMT rendering using the shared lexer and parser |
| tests/cli.rs | End-to-end CLI behavior |
| examples/ | Runnable teaching programs also shown on the website |
| editors/vscode/ | Themeable grammar, snippets and EphoFMT provider |
| website/ | English and Russian Astro site, asset snapshot, and Playwright tests |
| .github/workflows/ | CI, Pages, and release candidate packaging |

Language documentation lives in this [Wiki handbook](Handbook). The [Russian guide](Guide.ru) covers installation, core syntax and the CLI.

The CLI passes source through lexical analysis and parsing first. The checker uses the AST to enforce declarations, types, return paths and result use. After successful checking, the interpreter executes statements and evaluates expressions. EphoFMT uses the same token and parser rules to validate syntax before rendering.

To work on the code, install Rust 1.85 or later. Run cargo test --locked --all-targets and consult the [contribution guide](https://github.com/ItsMeQuote/epholang/blob/main/CONTRIBUTING.md) for project conventions.
