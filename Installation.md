# Install Epholang

Choose a published version from [GitHub Releases](https://github.com/ItsMeQuote/epholang/releases). Download the interpreter for your operating system and architecture and the matching VSIX. For beta candidates, see the [release workflow](https://github.com/ItsMeQuote/epholang/actions/workflows/release.yml).

The 0.3 packaging targets Windows and macOS on x86-64 and ARM64. Linux builds use glibc or static musl. Choose glibc for Debian/Ubuntu/Fedora or musl for Alpine. Verify downloads against the accompanying SHA256SUMS, extract the archive, and add its directory to PATH.

To build the first beta candidate from source:

```sh
git clone https://github.com/ItsMeQuote/epholang.git
cd epholang
git checkout 0.3.0-rc.1
cargo build --release --locked
```

Run `target/release/epholang run examples/02_functions.epho` (use `epholang.exe` on Windows). Install the extension with `code --install-extension epholang-language-0.3.0.vsix`. Set `epholang.executablePath` if the CLI is outside PATH.

[Installation for 0.2](Installation-0.2)
