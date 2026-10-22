# Command Line Reference

Everything the ISPA executable understands. Only `-l` is required.

```
ispa [options]
```

## The essentials

| Option | What it does |
|---|---|
| `-l`, `--lang <lang>` | **Required.** The language to generate. C++17 is the only target for now. Pass cpp into|
| `-a`, `--algorithm <alg>` | Parsing algorithm: `LL` (generates an LL(k) parser), `LR(0)`, `LR(1)`, `LALR`, or `LR(*)`. LR-family parsers disambiguate automatically at runtime. |
| `-d`, `--dir <dir...>` | Recursively scan a module source directory. Accepts one or more. |
| `-o <dir>` | Directory where generated files are written. |
| `-v`, `--version` | Print the version. |

## Output layout

| Option | What it does |
|---|---|
| `--incremental` / `--no-incremental` | Output a **file per production** instead of one big file. |

## External parsers

ISPA can hand part of the input to another ISPA-generated parser.

| Option | What it does |
|---|---|
| `--dep NAME OUTPUT_PREFIX` | Use an external parser. Takes two values: its name and its output prefix. |
| `--no-dep` | Generate external dependencies as **separate parsers** in the output directory. |

## LR conflict handling

| Option | What it does |
|---|---|
| `--auto-conflicts` / `--no-auto-conflicts` | Resolve LR conflicts with extra lookahead and deferred runtime branching. |
| `--lr-conflict-lookahead <n>` | Max automatic compile-time LR lookahead before falling back to runtime (`1`..`8`). |

> The LR family has no Python pseudocode (advanced rules) support and no proper failure handling yet. See [[Roadmap and Status]].

## Debugging and dumping

Mostly useful when you're working on ISPA itself, or chasing a stubborn bug.

| Option | What it does |
|---|---|
| `--debug <...>` | Output debug logs into a `Logs` directory. |
| `--nfa-debug` / `--no-nfa-debug` | Track debug provenance (TokenID / CharOrigin) inside the TNFA. |
| `--dump [parts...]` | Dump certain parts of the program. |
| `--ddall` | Dump everything. |
| `--dd <dir>` | Directory to dump into. |
| `--dump-nfa-from-rule` | Dump the NFA built from a rule. |