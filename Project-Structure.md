**0.3 Beta:** [Migration](Migration-to-0.3) · [Syntax](Syntax-Overview) · [Installation](Installation) · [CLI](CLI-Reference). The material below describes 0.2.

This page describes the organization of the Epholang repository and explains the purpose of its main directories and files.

## Repository Overview

The Epholang repository is organized into several directories, each serving a specific purpose:

```text
epholang/
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   ├── 01_bug_report.yml
│   │   ├── 02_feature_request.yml
│   │   ├── 03_documentation.yml
│   │   ├── 04_question.yml
│   │   └── config.yml
│   └── workflows/
│       ├── ci.yml
│       └── release.yml
├── editors/
│   └── vscode/
│       ├── snippets/
│       │   └── epholang.json
│       ├── syntaxes/
│       │   └── epholang.tmLanguage.json
│       ├── tests/
│       │   └── validate-extension.mjs
│       ├── .vscodeignore
│       ├── LICENSE
│       ├── icon.png
│       ├── language-configuration.json
│       ├── package-lock.json
│       └── package.json
├── examples/
│   ├── 01_hello.epho
│   ├── 02_functions.epho
│   ├── 03_loops.epho
│   ├── 04_lists.epho
│   ├── 05_strings.epho
│   ├── 06_math.epho
│   └── 07_types.epho
├── images/
│   └── epholang_logo.png
├── src/
│   └── main.rs
├── .gitignore
├── CHANGELOG.md
├── CHANGELOG.ru.md
├── Cargo.lock
├── Cargo.toml
├── LICENSE
├── README.md
├── README.ru.md
├── ROADMAP.md
└── ROADMAP.ru.md
```

## Directories

### [`.github/`](https://github.com/ItsMeQuote/epholang/tree/main/.github)

Contains GitHub-specific configuration files used for repository management, issue reporting, and automation.

#### [`.github/ISSUE_TEMPLATE/`](https://github.com/ItsMeQuote/epholang/tree/main/.github/ISSUE_TEMPLATE)

Contains YAML templates used when creating GitHub Issues.

| File | Purpose |
|---|---|
| [`01_bug_report.yml`](https://github.com/ItsMeQuote/epholang/blob/main/.github/ISSUE_TEMPLATE/01_bug_report.yml) | Reporting bugs |
| [`02_feature_request.yml`](https://github.com/ItsMeQuote/epholang/blob/main/.github/ISSUE_TEMPLATE/02_feature_request.yml) | Suggesting new features |
| [`03_documentation.yml`](https://github.com/ItsMeQuote/epholang/blob/main/.github/ISSUE_TEMPLATE/03_documentation.yml) | Reporting documentation problems |
| [`04_question.yml`](https://github.com/ItsMeQuote/epholang/blob/main/.github/ISSUE_TEMPLATE/04_question.yml) | Asking questions |
| [`config.yml`](https://github.com/ItsMeQuote/epholang/blob/main/.github/ISSUE_TEMPLATE/config.yml) | Configuring the issue template chooser |

#### [`.github/workflows/`](https://github.com/ItsMeQuote/epholang/tree/main/.github/workflows)

Contains GitHub Actions workflows that automate testing and release preparation.

| File | Purpose |
|---|---|
| [`ci.yml`](https://github.com/ItsMeQuote/epholang/blob/main/.github/workflows/ci.yml) | Runs formatting checks, Clippy, compilation checks, unit tests, interpreter builds, example smoke tests, and VS Code extension validation |
| [`release.yml`](https://github.com/ItsMeQuote/epholang/blob/main/.github/workflows/release.yml) | Builds release binaries for multiple platforms, packages the VS Code extension, generates SHA-256 checksums, and prepares GitHub Releases |

The CI workflow tests the Rust interpreter on six configurations:

- Linux x64
- Linux ARM64
- Windows x64
- Windows ARM64
- macOS Intel
- macOS Apple Silicon

It also validates the VS Code extension using Node.js.

The release workflow builds interpreter binaries for the same six configurations and packages the VS Code extension as a `.vsix` file.

### [`editors/`](https://github.com/ItsMeQuote/epholang/tree/main/editors)

Contains integrations for code editors.

#### [`editors/vscode/`](https://github.com/ItsMeQuote/epholang/tree/main/editors/vscode)

Contains the Visual Studio Code extension for Epholang.

The extension provides syntax highlighting, code snippets, and basic editing support for `.epho` files.

| File or directory | Purpose |
|---|---|
| [`snippets/`](https://github.com/ItsMeQuote/epholang/tree/main/editors/vscode/snippets) | Code snippets for common Epholang constructs |
| [`snippets/epholang.json`](https://github.com/ItsMeQuote/epholang/blob/main/editors/vscode/snippets/epholang.json) | Defines available code snippets |
| [`syntaxes/`](https://github.com/ItsMeQuote/epholang/tree/main/editors/vscode/syntaxes) | Syntax highlighting definitions |
| [`syntaxes/epholang.tmLanguage.json`](https://github.com/ItsMeQuote/epholang/blob/main/editors/vscode/syntaxes/epholang.tmLanguage.json) | TextMate grammar for Epholang |
| [`tests/`](https://github.com/ItsMeQuote/epholang/tree/main/editors/vscode/tests) | Extension validation tests |
| [`tests/validate-extension.mjs`](https://github.com/ItsMeQuote/epholang/blob/main/editors/vscode/tests/validate-extension.mjs) | Validates extension metadata, grammar patterns, language configuration, and snippets |
| [`.vscodeignore`](https://github.com/ItsMeQuote/epholang/blob/main/editors/vscode/.vscodeignore) | Controls which files are excluded from the packaged extension |
| [`LICENSE`](https://github.com/ItsMeQuote/epholang/blob/main/editors/vscode/LICENSE) | License file distributed with the extension |
| [`icon.png`](https://github.com/ItsMeQuote/epholang/blob/main/editors/vscode/icon.png) | Extension icon |
| [`language-configuration.json`](https://github.com/ItsMeQuote/epholang/blob/main/editors/vscode/language-configuration.json) | Defines language-specific editor behavior |
| [`package.json`](https://github.com/ItsMeQuote/epholang/blob/main/editors/vscode/package.json) | Extension metadata, dependencies, language contributions, grammar registration, snippets, and scripts |
| [`package-lock.json`](https://github.com/ItsMeQuote/epholang/blob/main/editors/vscode/package-lock.json) | Locks npm dependency metadata |

The extension currently includes:

- Syntax highlighting for Epholang source files.
- Code snippets for functions, conditionals, loops, imports, input, and output.
- Automatic closing of brackets and quotation marks.
- Language-specific editor configuration.
- Automated validation of extension metadata and syntax definitions.

The extension does not currently provide a complete language server or advanced IDE functionality.

### [`examples/`](https://github.com/ItsMeQuote/epholang/tree/main/examples)

Contains example Epholang programs demonstrating different language features.

| File | Subject |
|---|---|
| [`01_hello.epho`](https://github.com/ItsMeQuote/epholang/blob/main/examples/01_hello.epho) | Basic output |
| [`02_functions.epho`](https://github.com/ItsMeQuote/epholang/blob/main/examples/02_functions.epho) | Function declarations and calls |
| [`03_loops.epho`](https://github.com/ItsMeQuote/epholang/blob/main/examples/03_loops.epho) | Conditional loops and list iteration |
| [`04_lists.epho`](https://github.com/ItsMeQuote/epholang/blob/main/examples/04_lists.epho) | List creation and operations |
| [`05_strings.epho`](https://github.com/ItsMeQuote/epholang/blob/main/examples/05_strings.epho) | String operations |
| [`06_math.epho`](https://github.com/ItsMeQuote/epholang/blob/main/examples/06_math.epho) | Mathematical operations |
| [`07_types.epho`](https://github.com/ItsMeQuote/epholang/blob/main/examples/07_types.epho) | Type operations and conversions |

These examples can be used to explore the language, understand its syntax, and test its features.

### [`images/`](https://github.com/ItsMeQuote/epholang/tree/main/images)

Contains images used by the project.

Currently, this directory contains:

- [`epholang_logo.png`](https://github.com/ItsMeQuote/epholang/blob/main/images/epholang_logo.png) — the Epholang project logo.

### [`src/`](https://github.com/ItsMeQuote/epholang/tree/main/src)

Contains the Rust source code of the Epholang implementation.

The current implementation is contained in:

- [`main.rs`](https://github.com/ItsMeQuote/epholang/blob/main/src/main.rs) — the interpreter, lexer, parser, static checker, runtime, command-line interface, diagnostics, and associated unit tests.

The project currently uses a single Rust source file rather than a multi-file module structure.

## Root Files

The following files are located in the repository root.

### [`Cargo.toml`](https://github.com/ItsMeQuote/epholang/blob/main/Cargo.toml)

The Cargo manifest.

It defines package metadata and build-related information, including:

- Package name and version.
- Rust edition.
- Minimum supported Rust version.
- Project description.
- License.
- Repository URL.
- Dependencies.

The current project uses Rust 2024 edition and requires Rust 1.85.0 or newer.

### [`Cargo.lock`](https://github.com/ItsMeQuote/epholang/blob/main/Cargo.lock)

Records the resolved versions of Rust dependencies.

It helps ensure that builds use consistent dependency versions.

### [`.gitignore`](https://github.com/ItsMeQuote/epholang/blob/main/.gitignore)

Specifies files and directories that Git should ignore, including generated build artifacts.

### [`LICENSE`](https://github.com/ItsMeQuote/epholang/blob/main/LICENSE)

Contains the project's MIT License.

### Changelog

The project maintains its change history in English and Russian:

- [`CHANGELOG.md`](https://github.com/ItsMeQuote/epholang/blob/main/CHANGELOG.md)
- [`CHANGELOG.ru.md`](https://github.com/ItsMeQuote/epholang/blob/main/CHANGELOG.ru.md)

These files document new features, breaking changes, fixes, and other notable changes between releases.

### README

The repository provides introductory documentation in two languages:

- [`README.md`](https://github.com/ItsMeQuote/epholang/blob/main/README.md) — English.
- [`README.ru.md`](https://github.com/ItsMeQuote/epholang/blob/main/README.ru.md) — Russian.

The README files introduce Epholang, describe its main features, and provide essential project information.

### Roadmap

The project maintains its development roadmap in English and Russian:

- [`ROADMAP.md`](https://github.com/ItsMeQuote/epholang/blob/main/ROADMAP.md)
- [`ROADMAP.ru.md`](https://github.com/ItsMeQuote/epholang/blob/main/ROADMAP.ru.md)

These files describe planned features, development priorities, and the project's future direction.

## Build Output

When Epholang is built using Cargo, generated files are placed in the `target/` directory.

For example:

```text
target/
├── debug/
└── release/
```

- `debug/` contains development builds.
- `release/` contains optimized release builds.

The interpreter executable is generated inside the corresponding directory.

The `target/` directory is generated during compilation and is not part of the committed source structure.

## Continuous Integration and Releases

Epholang uses GitHub Actions to automate development checks and release preparation.

### Continuous Integration

The CI workflow performs:

- Rust formatting checks.
- Clippy checks.
- Compilation checks.
- Automated unit tests.
- Debug interpreter builds.
- Example program smoke tests.
- VS Code extension validation.

The Rust workflow runs across Linux, Windows, and macOS configurations.

### Release Preparation

The release workflow automates:

- Cross-platform release builds.
- Release binary preparation.
- VS Code extension packaging.
- SHA-256 checksum generation.
- GitHub Release preparation.

This helps maintain consistent release artifacts across supported build environments.

## Notes

- The repository structure may change as Epholang develops.
- Generated files and build artifacts are not necessarily part of the committed repository.
- The structure documented on this page describes the project at the time of writing.