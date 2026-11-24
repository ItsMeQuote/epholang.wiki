# Epholang 0.3 Beta

Epholang is an experimental, statically checked language with explicit types, tab-indented blocks and a tree-walking interpreter. This Wiki documents the [0.3.0 Beta release](https://github.com/ItsMeQuote/epholang/releases/tag/0.3.0).

| Start here | What it covers |
| --- | --- |
| [Installation](Installation) | Select an archive, verify SHA-256, install the executable and build the tagged source |
| [Beta guide in Russian](Guide.ru) | Installation, language basics, CLI and a reading guide for Russian speakers |
| [Tutorial](Hello-World) | Write a first program, work with a typed list and validate input |
| [Language reference](Syntax-Overview) | Source structure, types, operators, lists, strings, functions and control flow |
| [Standard library](Standard-Library) | Built-in functions and the strings, math and types modules |
| [CLI and VS Code](CLI-Reference) | Commands, EphoFMT and editor setup |
| [Migration from 0.2](Migration-to-0.3) | Update an older program and validate the result |

The [0.2 reference](Syntax-Overview-0.2) is available for older programs. Read the [changelog](https://github.com/ItsMeQuote/epholang/blob/main/CHANGELOG.md) for release history.

## Work through a specific problem

- To return either a search position or `null`, follow [types and scope](Variables-and-Types) and [functions and results](Functions).
- To stop at the first matching entry or read an empty list safely, see [branches and loops](Control-Flow).
- To change a collection during iteration or preserve empty text fields, see [lists and Unicode text](Collections-and-Text).
- To combine parsing, validation, clamping and averaging, see [library recipes](Library-Recipes).
- If `check` passes and `run` fails, use the [diagnostics guide](Diagnostics) to reproduce the error and test a repair.

Browse the [handbook by task](Handbook) or see what shipped in Beta and what remains open in the [roadmap](Roadmap).
