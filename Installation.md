This page describes how to install Epholang 0.1.0, either by downloading a prebuilt executable or building it from source.

Epholang is experimental. Some installation methods and platforms have not yet been verified.

## Requirements

### Running a prebuilt executable

No Rust installation is required to run the prebuilt Windows executable.

### Building from source

To build Epholang from source, you need:

- Git
- Rust 1.85.0 or newer
- Cargo

Epholang uses the Rust 2024 edition and specifies Rust 1.85 as its minimum supported Rust version (rust-version = "1.85").

Install Rust using the official [Rust installation guide](https://www.rust-lang.org/tools/install).

Verify your installation:

```shell
rustc --version
cargo --version
```

## Downloading a Release

The easiest way to get Epholang is to download a prebuilt executable from GitHub Releases.

1. Open the [Epholang Releases](https://github.com/ItsMeQuote/epholang/releases) page.
2. Select the release you want.
3. Download the appropriate asset.
4. Extract the executable if it is distributed in an archive.
5. Open a terminal in the directory containing the executable.

For version 0.1.0, the available executable is:

- `epholang.exe` — Windows executable.

## Installing on Windows

### Using the prebuilt executable

1. Download `epholang.exe` from the [0.1.0 release](https://github.com/ItsMeQuote/epholang/releases/tag/0.1.0).
2. Create a directory for Epholang, for example `C:\Users\<User>\Epholang`
3. Move `epholang.exe` into that directory.
4. Open Command Prompt or PowerShell in the directory.

You can run Epholang using:

```powershell
.\epholang.exe --help
```

If the executable is not added to your system PATH, you must specify its location when running it from another directory.

### Adding Epholang to PATH

To run Epholang from any directory, add the directory containing `epholang.exe` to your Windows PATH environment variable.

After updating PATH, open a new terminal.

You should then be able to execute:

```powershell
epholang --help
```

## Installing on Linux

> **Platform status: Not officially verified in version 0.1.0.**

The project has not established a supported prebuilt Linux distribution for this release.

You can try building Epholang from source using the instructions in the Building from Source section.

Successful compilation on one Linux distribution does not automatically guarantee compatibility with every distribution.

## Installing on macOS

**Platform status: Not officially verified in version 0.1.0.**

A prebuilt macOS executable is not included in the 0.1.0 release.

Building from source may be possible with a compatible Rust toolchain, but macOS support has not been officially verified for this release.

## Building from Source

Building from source allows you to use the current repository version instead of a prebuilt release.

### 1. Install Rust

Install Rust using the official instructions: [https://www.rust-lang.org/tools/install](https://www.rust-lang.org/tools/install)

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

### 4. Build Epholang

Run:

```shell
cargo build --release
```

Cargo will compile the project in release mode.

### 5. Locate the executable

After a successful build, the executable will be located in:

- Windows: `target\release\epholang.exe`
- Linux and macOS: `target/release/epholang`

The availability of these platform-specific builds depends on the host environment and successful compilation.

## Installing the VS Code Extension

Epholang provides a VS Code extension for syntax highlighting and basic editing support.

The extension is distributed as a `.vsix` package.

### Installing from a VSIX file

1. Download `epholang-language-0.1.0.vsix` from the [0.1.0 release](https://github.com/ItsMeQuote/epholang/releases/tag/0.1.0).
2. Open Visual Studio Code.
3. Open the Extensions view.
4. Select the menu in the Extensions view.
5. Choose **Install from VSIX...**.
6. Select the downloaded file.

Alternatively, use the command line:

```shell
code --install-extension epholang-language-0.1.0.vsix
```

The extension currently provides syntax highlighting and basic editing support, including automatic closing of brackets and quotation marks.

It does not provide a complete language server or advanced IDE functionality.

## Verifying the Installation

After installation, verify that Epholang can be executed.

For example:

```shell
epholang --help
```

You can also try running one of the example programs included in the repository:

```shell
epholang run examples/hello_world.epho
```

If the command executes successfully, the installation is working.

## Troubleshooting

### Command not found

Make sure the directory containing the Epholang executable is included in your PATH, or run the executable using its full path.

### Rust or Cargo not found

Make sure Rust is installed and that its installation directory is available in your PATH.

Restart your terminal after installing Rust if necessary.

### Build errors

Make sure you are using a stable Rust toolchain.

You can update it using:

```shell
rustup update stable
```

If the problem persists, check the repository's [Issues](https://github.com/ItsMeQuote/epholang/issues) page.

## Additional Resources

- [GitHub Repository](https://github.com/ItsMeQuote/epholang)
- [Releases](https://github.com/ItsMeQuote/epholang/releases)
- [README](https://github.com/ItsMeQuote/epholang/blob/main/README.md)
- [Examples](https://github.com/ItsMeQuote/epholang/tree/main/examples)
- [VS Code Extension](https://github.com/ItsMeQuote/epholang/tree/main/editors/vscode)