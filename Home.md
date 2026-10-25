# Welcome to ISPA 👋

**ISPA** is a parser and lexer generator written in modern C++. Give it a `.isc` grammar and it generates a typed AST, lexer, and parser for **C++17** or **Python**. The generator itself uses generated parsers to read its grammar, embedded Python subset, and module declarations.

> **About the name:** ISPA stands for *Internally Standalone Parser Generator*. The name stayed even as the project grew. 🙂

## A small taste

```isc
module main -> demo;

NUMBER: @ [0-9]+ {@};
expr: @ NUMBER {@};
```

`@` captures a value; `{@}` makes that captured value the production's result. Start with [[Your First Grammar]] for the longer walkthrough.

## Where things stand

| Area | Status |
|---|---|
| C++17 and Python output | Both implemented; Python generation uses LL |
| LL parser and tagged-DFA lexer | Used by the project's bootstrapped grammars; still under active testing |
| LR and LALR plugins | Experimental recognition and basic AST captures; see [[Algorithms and Limitations]] |
| LR(*) | Advertises a plugin interface but rejects builds as unsupported |
| Recovery | LL supports automatic and grammar-directed recovery, with limits |
| External parsers and modules | Implemented for LL; see [[Modules and External Parsers]] |
| Incremental generation | Supported through `--incremental` and algorithm caches |

## Find your way around

- [[Getting Started]] installs or builds ISPA and runs a grammar.
- [[Your First Grammar]] and [[Grammar Syntax]] teach the language.
- [[Command Line Reference]] lists the CLI options.
- [[Generated Code]] and [[Runtime API]] describe what you call afterward.
- [[Error Recovery]], [[Modules and External Parsers]], and [[Algorithms and Limitations]] cover larger features.
- [[Package Manager]], [[Debugging Generated Parsers]], and [[Contributing and Building]] help with day-to-day use.
- [[Roadmap and Status]] records remaining gaps.

Questions and bug reports are welcome in [Issues](https://github.com/Sinfolke/ispa-parser-generator/issues) and [Discussions](https://github.com/Sinfolke/ispa-parser-generator/discussions).
