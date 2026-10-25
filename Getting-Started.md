# Getting Started

Let's get a parser running. 🙂

## Install a release

The release installers install for the current user. On Linux or macOS:

```sh
curl -fsSL https://raw.githubusercontent.com/Sinfolke/ispa-parser-generator/main/scripts/install.sh | sh
ispa --help
```

On Windows PowerShell:

```powershell
irm https://raw.githubusercontent.com/Sinfolke/ispa-parser-generator/main/scripts/install.ps1 | iex
ispa --help
```

The published archive must exist for your platform. The installers also provide `ispa-pkg` and `ispadbg`; see [[Package Manager]] and [[Debugging Generated Parsers]]. Generated C++ needs a C++17 compiler.

## Generate from a checkout

```sh
ispa -l cpp -a LL tests/input/parser/basic/json.isc -o build/Parser
clang++ -std=c++17 -I parser/stdlibs -I build \
  parser/stdlibs/src/core.cpp build/Parser.cpp examples/main.cpp -o build/json-example
build/json-example --file sample.json
```

`examples/main.cpp` creates `Parser::Lexer` and `Parser::Parser`, tokenizes input, and calls `parse(lexer)`. Keep the input buffer alive while using nodes that point into it. For an installed package, [[Package Manager]] explains exported target paths.

For Python output:

```sh
ispa -l python -a LL --no-incremental \
  tests/input/parser/basic/json.isc -o build/Parser
PYTHONPATH=build:parser/stdlibs/target python3 -c 'import Parser; print(Parser.Parser().parse("null"))'
```

Set `PYTHONPATH` to the generated module and installed `ispatarget/python` directory when using a package install.

## Build the generator yourself

The generator requires CMake **4.0 or newer**, C++23, and dependencies in `vcpkg.json`. Linux builds use Clang with libc++; Windows builds use MSVC. GCC is not a supported generator toolchain. See [[Contributing and Building]].
