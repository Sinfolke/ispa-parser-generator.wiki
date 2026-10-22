# Roadmap and Status

Where ISPA is today, and where we're headed.

## Today

- ✅ Frontend and backend are implemented, and the executable builds on **Windows** and **Linux**
- ✅ Generated output compiles and runs
- ✅ **C++17** is the supported target
- ✅ Lexer works and is under heavy testing
- 🧪 **LL(k) parser** is mostly correct, but needs some changes and more tests
- 🧪 **LR family** (LR(0), LR(1), LALR, LR(\*)) is generated, and conflicts are **disambiguated automatically at runtime**, so you don't write any state disambiguation yourself
- 🧪 **Fail blocks** are limited (see [[Error Recovery]])
- 🚧 `getErrors()` for lexer errors is not implemented yet

## Known gaps

- **LR-family parsers** don't support **Python pseudocode (advanced rules)** yet, and don't have proper failure handling yet
- Rules *inside* tokens aren't supported yet
- GCC can't build ISPA yet, and Clang on Windows is untested
- Some lexer capabilities depend on **Advanced Rules** to pass context-sensitive information onward

## Where we're going

- [ ] **PLL algorithm.** A custom Predictive LL algorithm that resolves left recursion in LL parsers while keeping the structural parity of LR parsers.
- [ ] **More targets.** A **Python** emitter is next.
- [ ] **Full LR stabilization.** Production-ready LR(1), LALR and LR(\*), including Python pseudocode (advanced rules) and proper failure handling.
- [ ] **Grammar standard library.** Ready-made grammars for common formats (JSON, XML, math expressions, C-like statements).
- [ ] Features described in the repository's `concept/` folder.

## Want to help?

Try it, break it, and tell us what happened. Bug reports, questions and ideas are all welcome in [Issues](https://github.com/Sinfolke/ispa-parser-generator/issues) and [Discussions](https://github.com/Sinfolke/ispa-parser-generator/discussions). Thank you for being here. ❤️
