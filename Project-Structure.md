This page describes the organization of the Epholang repository and explains the purpose of its main directories and files.

## Repository Overview

The repository is organized into several directories, each serving a specific purpose:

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
│       ├── syntaxes/
│       │   └── epholang.tmLanguage.json
│       ├── .vscodeignore
│       ├── LICENSE
│       ├── icon.png
│       ├── language-configuration.json
│       ├── package-lock.json
│       └── package.json
├── examples/
│   ├── functions.epho
│   ├── hello_world.epho
│   ├── lists.epho
│   └── loops.epho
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

Contains GitHub-specific configuration files

#### [`.github/ISSUE_TEMPLATE/`](https://github.com/ItsMeQuote/epholang/tree/main/.github/ISSUE_TEMPLATE)

Contains templates used when creating GitHub Issues:

| File | Purpose |
| :---: | :---: |
| [`01_bug_report.yml`](https://github.com/ItsMeQuote/epholang/tree/main/.github/ISSUE_TEMPLATE/01_bug_report.yml) | Reporting bugs |
| [`02_feature_request.yml`](https://github.com/ItsMeQuote/epholang/tree/main/.github/ISSUE_TEMPLATE/02_feature_request.yml) | Suggesting new features |
| [`03_documentation.yml`](https://github.com/ItsMeQuote/epholang/tree/main/.github/ISSUE_TEMPLATE/03_documentation.yml) | Reporting documentation problems |
| [`04_question.yml`](https://github.com/ItsMeQuote/epholang/tree/main/.github/ISSUE_TEMPLATE/04_question.yml) | Asking questions |
| [`config.yml`](https://github.com/ItsMeQuote/epholang/tree/main/.github/ISSUE_TEMPLATE/config.yml) | Configuring the issue template chooser |

#### [`.github/workflows`](https://github.com/ItsMeQuote/epholang/tree/main/.github/workflows)

| File | Purpose |
| :---: | :---: |
| [`ci.yml`](https://github.com/ItsMeQuote/epholang/tree/main/.github/workflows/ci.yml) | Builds, checks, and tests Epholang across multiple operating systems |
| [`release.yml`](https://github.com/ItsMeQuote/epholang/tree/main/.github/workflows/release.yml) | Automates release builds and GitHub Release publication |

### [`editors/`](https://github.com/ItsMeQuote/epholang/tree/main/editors)

Contains integrations for code editors.

#### [`editors/vscode/`](https://github.com/ItsMeQuote/epholang/tree/main/editors/vscode)

| File or directory | Purpose |
| :---: | :---: |
| [`syntaxes/`](https://github.com/ItsMeQuote/epholang/tree/main/editors/vscode/syntaxes) | Syntax highlighting definitions |
| [`syntaxes/epholang.tmLanguage.json`](https://github.com/ItsMeQuote/epholang/tree/main/editors/vscode/syntaxes/epholang.tmLanguage.json) | TextMate grammar for Epholang |
| [`.vscodeignore`](https://github.com/ItsMeQuote/epholang/tree/main/editors/vscode/.vscodeignore) | Controls which files are excluded from the packaged extension |
| [`LICENSE`](https://github.com/ItsMeQuote/epholang/tree/main/editors/vscode/LICENSE) | License file distributed with the extension |
| [`icon.png`](https://github.com/ItsMeQuote/epholang/tree/main/editors/vscode/icon.png) | Extension icon |
| [`language-configuration.json`](https://github.com/ItsMeQuote/epholang/tree/main/editors/vscode/) | Language-specific editor behavior |
| [`package.json`](https://github.com/ItsMeQuote/epholang/tree/main/editors/vscode/package.json) | Extension metadata and VS Code contributions |
| [`package-lock.json`](https://github.com/ItsMeQuote/epholang/tree/main/editors/vscode/package-lock.json) | Locks npm dependency metadata |

The extension currently provides syntax highlighting and basic editing support.

### [`examples/`](https://github.com/ItsMeQuote/epholang/tree/main/examples)

Contains example Epholang programs.

| File | Subject |
| :---: | :---: |
| [`hello_world.epho`](https://github.com/ItsMeQuote/epholang/tree/main/examples/hello_world.epho) | Basic output |
| [`functions.epho`](https://github.com/ItsMeQuote/epholang/tree/main/examples/functions.epho) | Functions |
| [`lists.epho`](https://github.com/ItsMeQuote/epholang/tree/main/examples/lists.epho) | Lists |
| [`loops.epho`](https://github.com/ItsMeQuote/epholang/tree/main/examples/loops.epho) | Loops |

These examples can be used to explore the language and test its features.

### [`images/`](https://github.com/ItsMeQuote/epholang/tree/main/images)

Contains images used by the project.

Currently, this directory contains the Epholang logo:

- [`epholang_logo.png`](https://github.com/ItsMeQuote/epholang/tree/main/images/epholang_logo.png)

### [`src/`](https://github.com/ItsMeQuote/epholang/tree/main/src)

Contains the Rust source code of the Epholang implementation.

The current implementation is contained in:

- [`main.rs`](https://github.com/ItsMeQuote/epholang/tree/main/src/main.rs] — the interpreter and its associated implementation.

The project currently uses a single Rust source file rather than a multi-file module structure.

### [Root](https://github.com/ItsMeQuote/epholang/tree/main) files

#### [`Cargo.toml`](https://github.com/ItsMeQuote/epholang/tree/main/Cargo.toml)

The Cargo manifest.

It defines package metadata and build-related information, including:

- Package name and version.
- Rust edition.
- Minimum supported Rust version.
- Project description.
- License.
- Repository URL.

#### [`Cargo.lock`](https://github.com/ItsMeQuote/epholang/tree/main/Cargo.lock)

Records the resolved versions of Rust dependencies.

It helps ensure that builds use the same dependency versions.

#### [`LICENSE`](https://github.com/ItsMeQuote/epholang/tree/main/LICENSE)

Contains the project's MIT License.

#### [`CHANGELOG.md`](https://github.com/ItsMeQuote/epholang/tree/main/CHANGELOG.md) and [`CHANGELOG.ru.md`](https://github.com/ItsMeQuote/epholang/tree/main/CHANGELOG.ru.md)

Contain the project's change history in English and Russian, respectively.

#### [`README.md`](https://github.com/ItsMeQuote/epholang/tree/main/README.md) and [`README.ru.md`](https://github.com/ItsMeQuote/epholang/tree/main/README.ru.md)

Provide the main project overview and introductory information in English and Russian.

#### [`ROADMAP.md`](https://github.com/ItsMeQuote/epholang/tree/main/ROADMAP.md) and [`ROADMAP.ru.md`](https://github.com/ItsMeQuote/epholang/tree/main/ROADMAP.ru.md)

Provide the main project overview and introductory information in English and Russian.

#### [`.gitignore`](https://github.com/ItsMeQuote/epholang/tree/main/.gitignore)

Specifies files and directories that Git should ignore.

## Build Output

When Epholang is built using Cargo, generated files are placed in the target/ directory.

For example:

```text
target/
├── debug/
└── release/
```

- `debug/` contains development builds.
- `release/` contains optimized release builds.

This directory is generated during compilation and is not part of the committed source structure, as it is ignored by Git.

## Documentation

The project is transitioning to GitHub Wiki for its detailed documentation.

The repository README files remain the main entry points for visitors, while the Wiki provides more extensive explanations of the language, its implementation, and development process.

## Notes

The repository structure may change as Epholang develops.

The structure documented on this page describes the project at the time of writing.