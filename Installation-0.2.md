This page describes how to install Epholang 0.2.0 (Alpha), either by downloading a prebuilt executable or building it from source.

Epholang is experimental. Although the project is tested on Windows, Linux, and macOS through GitHub Actions, prebuilt interpreter binaries are currently provided only for Windows.

## Requirements

### Running a prebuilt executable

No Rust installation is required to run the prebuilt Windows executable.

### Building from source

To build Epholang from source, you need:

- Git
- Rust 1.85.0 or newer
- Cargo

Epholang uses the Rust 2024 edition and specifies Rust 1.85 as its minimum supported Rust version (`rust-version = "1.85"`).

Install Rust using the official [Rust installation guide](https://www.rust-lang.org/tools/install).

Verify your installation:

```shell
rustc --version
cargo --version
```

## Downloading a Release

The easiest way to get Epholang is to download a prebuilt executable or the VS Code extension from GitHub Releases.

1. Open the [Epholang Releases](https://github.com/ItsMeQuote/epholang/releases) page.
2. Select the desired release.
3. Download the appropriate asset.
4. Follow the installation instructions below.

The 0.2.0 release includes:

- `epholang.exe` — Windows executable.
- `epholang-language-0.2.0.vsix` — Visual Studio Code extension.

Linux and macOS users can build the interpreter from source.

## Installing on Windows

### Using the prebuilt executable

1. Download `epholang.exe` from the [0.2.0 release](https://github.com/ItsMeQuote/epholang/releases/tag/0.2.0).
2. Create a directory for Epholang, for example:

   `C:\Users\<User>\Epholang`

3. Move `epholang.exe` into that directory.
4. Open Command Prompt or PowerShell in the directory.

You can verify the executable using:

```powershell
.\epholang.exe --help
```

### Adding Epholang to PATH

To run Epholang from any directory, add the directory containing `epholang.exe` to your Windows PATH environment variable.

After updating PATH, open a new terminal.

You should then be able to execute:

```powershell
epholang --help
```

## Installing on Linux

**Platform status: CI-tested.**

Epholang does not currently provide a prebuilt Linux executable in the 0.2.0 release.

Linux builds are tested through GitHub Actions on:

- Linux x64
- Linux ARM64

You can build Epholang from source.

### Building from source

Install Git and Rust, then follow the instructions in the [Building from Source](#building-from-source) section.

After a successful build, the executable will be located at:

```text
target/release/epholang
```

You can run it directly:

```shell
./target/release/epholang --help
```

## Installing on macOS

**Platform status: CI-tested.**

Epholang does not currently provide a prebuilt macOS executable in the 0.2.0 release.

macOS builds are tested through GitHub Actions on:

- macOS Intel
- macOS Apple Silicon

You can build Epholang from source using a compatible Rust toolchain.

Follow the instructions in the [Building from Source](#building-from-source) section.

After a successful build, the executable will be located at:

```text
target/release/epholang
```

Run it using:

```shell
./target/release/epholang --help
```

## Building from Source

Building from source allows you to use the repository's source code instead of a prebuilt executable.

### 1. Install Rust

Install Rust using the official instructions:

[https://www.rust-lang.org/tools/install](https://www.rust-lang.org/tools/install)

Make sure that the stable toolchain and Cargo are available.

Verify the installation:

```shell
rustc --version
cargo --version
```

### 2. Clone the repository

```shell
git clone https://github.com/ItsMeQuote/epholang.git
```

### 3. Enter the project directory

```shell
cd epholang
```

### 4. Select the desired version

To build version 0.2.0, check out its release tag:

```shell
git checkout 0.2.0
```

### 5. Build Epholang

Run:

```shell
cargo build --release
```

Cargo will compile the project in release mode.

### 6. Locate the executable

After a successful build, the executable will be located in:

- Windows: `target\release\epholang.exe`
- Linux & macOS: `target/release/epholang`

The executable is built for the host platform and architecture.

## Installing the VS Code Extension

Epholang provides a Visual Studio Code extension for syntax highlighting, snippets, and basic editing support.

The extension is distributed as a `.vsix` package.

### Installing from a VSIX file

1. Download `epholang-language-0.2.0.vsix` from the [0.2.0 release](https://github.com/ItsMeQuote/epholang/releases/tag/0.2.0).
2. Open Visual Studio Code.
3. Open the Extensions view.
4. Select the **Views and More Actions** menu.
5. Choose **Install from VSIX...**.
6. Select the downloaded file.

Alternatively, use the command line:

```shell
code --install-extension epholang-language-0.2.0.vsix
```

The extension provides:

- Syntax highlighting for `.epho` files.
- Code snippets.
- Basic editing support.
- Automatic closing of brackets and quotation marks.

The extension does not provide a complete language server, compiler integration, or advanced IDE functionality.

The extension requires Visual Studio Code 1.90.0 or newer.

## Verifying the Installation

After installation, verify that Epholang can be executed.

Display the command-line help:

```shell
epholang --help
```

You can also run one of the example programs included in the repository:

```shell
epholang run examples/01_hello.epho
```

To check a program without executing it:

```shell
epholang check examples/01_hello.epho
```

If the commands execute successfully, the interpreter is working.

## Platform Testing

Epholang 0.2.0 is tested through GitHub Actions.

The CI workflow checks the following configurations:

| Operating system | Architecture |
|---|---|
| Linux | x64 |
| Linux | ARM64 |
| Windows | x64 |
| Windows | ARM64 |
| macOS | Intel |
| macOS | Apple Silicon |

The workflow performs:

- Rust formatting checks.
- Clippy checks.
- Compilation checks.
- Automated unit tests.
- Debug builds.
- Example program smoke tests.

These checks help verify that the project builds and behaves correctly across the tested environments.

CI testing does not mean that prebuilt executables are available for every platform.

## Troubleshooting

### Command not found

Make sure the directory containing the Epholang executable is included in your PATH, or run the executable using its full path.

### Rust or Cargo not found

Make sure Rust is installed and that its installation directory is available in your PATH.

Restart your terminal after installing Rust if necessary.

### Build errors

Make sure you are using a stable Rust toolchain that meets the minimum requirement of Rust 1.85.0.

You can update it using:

```shell
rustup update stable
```

If the problem persists, check the repository's [Issues](https://github.com/ItsMeQuote/epholang/issues) page.

### VS Code extension installation problems

Make sure you downloaded the correct `.vsix` file from the 0.2.0 release.

Check that your Visual Studio Code version meets the minimum requirement of 1.90.0.

## Additional Resources

- [GitHub Repository](https://github.com/ItsMeQuote/epholang)
- [Releases](https://github.com/ItsMeQuote/epholang/releases)
- [Changelog](https://github.com/ItsMeQuote/epholang/blob/main/CHANGELOG.md)
- [README](https://github.com/ItsMeQuote/epholang/blob/main/README.md)
- [Examples](https://github.com/ItsMeQuote/epholang/tree/main/examples)
- [VS Code Extension](https://github.com/ItsMeQuote/epholang/tree/main/editors/vscode)