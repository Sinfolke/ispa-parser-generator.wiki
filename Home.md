<html><head></head><body><h1>Welcome to ISPA 👋</h1>
<p>Hi, and thanks for stopping by!</p>
<p><strong>ISPA</strong> is a parser generator written from scratch in modern C++ (C++20/C++23). You describe your language in a grammar, and ISPA hands you back a fast lexer, a parser, and a <strong>fully typed AST</strong> you can actually enjoy working with. No callbacks. No post-processing pass. No digging through untyped trees.</p>
<blockquote>
<p><strong>About the name:</strong> ISPA stands for <em>Internally Standalone Parser Generator</em>. Yes, it's a mouthful, and no, it doesn't describe the project very well anymore. It's a leftover from the early days, and we've kept it out of affection. 🙂</p>
</blockquote>
<hr>
<h2>Why you might like it</h2>
<ul>
<li>⚡ <strong>A quick DFA-table lexer.</strong> Tokens are matched with compact tables, not slow backtracking.</li>
<li>🎯 <strong>Capture only what you need.</strong> Mark parts of a token or rule with <code>@</code> and ISPA builds AST nodes for exactly those parts, with the types deduced for you.</li>
<li>🌳 <strong>A typed AST, built while parsing.</strong> The tree comes out of the parser ready to traverse.</li>
<li>🔀 <strong>Pick your parsing algorithm.</strong> ISPA can generate <strong>LL(k)</strong> parsers as well as the <strong>LR family</strong> (LR(0), LR(1), LALR, LR(*)). The LR parsers <strong>disambiguate automatically at runtime</strong>, so you never have to write state disambiguation in your grammar or anywhere else.</li>
<li>🧠 <strong>Semantic actions inside the grammar</strong> (Python-style pseudocode), so context-sensitive lexing is possible. (Not available yet when generating LR-family parsers, see below.)</li>
<li>🩹 <strong>Custom error messages and recovery</strong> with fail blocks (still early, see [[Error Recovery]]).</li>
<li>🪆 <strong>Nested rules</strong>, so one rule can neatly hold another.</li>
<li>🌍 <strong>Backend-agnostic design.</strong> Output goes through a <strong>LangAPI IR</strong>, so more target languages can be added. Today, <strong>C++17</strong> is the one that's ready.</li>
</ul>
<h2>A small taste</h2>
<pre><code>NUMBER:
  @ [0-9]+ ('.' @ [0-9]+)?
  @{decimal, floating}
;

ID:
  @ ([a-zA-Z_][a-zA-Z0-9_]*)
  {@}
;
</code></pre>
<p>Two tokens, a handful of symbols. <code>@</code> says "capture this", <code>@{decimal, floating}</code> names the captures, and <code>{@}</code> says "this captured thing <em>is</em> the node". Don't worry if that's not clear yet, [[Your First Grammar]] walks through it slowly.</p>
<h2>Honest status</h2>
<p>We'd rather tell you where things stand than surprise you later:</p>

Area | Status
-- | --
Lexer (DFA tables, selective captures, semantic actions) | ✅ Working, under heavy testing
LL(k) parser | 🧪 Mostly correct, still being tuned and tested
LR family (LR(0), LR(1), LALR, LR(*)) | 🧪 Generated, with automatic runtime disambiguation. No Python pseudocode (advanced rules) and no proper failure handling yet
C++17 output | ✅ Compiles and runs
Fail blocks (error recovery) | 🧪 Limited for now, and not yet supported for LR-family parsers
Rules inside tokens | 🔮 Planned, not implemented yet
PLL algorithm, Python target, grammar standard library | 🔮 Planned


<p>More detail in [[Roadmap and Status]].</p>
<h2>Where to go next</h2>
<ol>
<li>[[Getting Started]]: build ISPA and run it for the first time</li>
<li>[[Your First Grammar]]: a gentle walkthrough</li>
<li>[[Grammar Syntax]]: the full reference</li>
<li>[[Command Line Reference]]: every flag</li>
<li>[[Generated Code]]: what ISPA gives you back</li>
<li>[[Runtime API]]: the lexer and parser base classes</li>
<li>[[Error Recovery]]: fail blocks</li>
<li>[[Roadmap and Status]]: what's coming</li>
</ol>
<p>If something is confusing, that's a documentation bug, and we'd love to hear about it. Open an <a href="https://github.com/Sinfolke/ispa-parser-generator/issues">issue</a> or start a <a href="https://github.com/Sinfolke/ispa-parser-generator/discussions">discussion</a>.</p></body></html># Welcome to ISPA 👋

Hi, and thanks for stopping by!

**ISPA** is a parser generator written from scratch in modern C++ (C++20/C++23). You describe your language in a grammar, and ISPA hands you back a fast lexer, a parser, and a **fully typed AST** you can actually enjoy working with. No callbacks. No post-processing pass. No digging through untyped trees.

> **About the name:** ISPA stands for *Internally Standalone Parser Generator*. Yes, it's a mouthful, and no, it doesn't describe the project very well anymore. It's a leftover from the early days, and we've kept it out of affection. 🙂

---

## Why you might like it

- ⚡ **A quick DFA-table lexer.** Tokens are matched with compact tables, not slow backtracking.
- 🎯 **Capture only what you need.** Mark parts of a token or rule with `@` and ISPA builds AST nodes for exactly those parts, with the types deduced for you.
- 🌳 **A typed AST, built while parsing.** The tree comes out of the parser ready to traverse.
- 🔀 **Pick your parsing algorithm.** ISPA can generate **LL(k)** parsers as well as the **LR family** (LR(0), LR(1), LALR, LR(\*)). The LR parsers **disambiguate automatically at runtime**, so you never have to write state disambiguation in your grammar or anywhere else.
- 🧠 **Semantic actions inside the grammar** (Python-style pseudocode), so context-sensitive lexing is possible. (Not available yet when generating LR-family parsers, see below.)
- 🩹 **Custom error messages and recovery** with fail blocks (still early, see [[Error Recovery]]).
- 🪆 **Nested rules**, so one rule can neatly hold another.
- 🌍 **Backend-agnostic design.** Output goes through a **LangAPI IR**, so more target languages can be added. Today, **C++17** is the one that's ready.

## A small taste

```
NUMBER:
  @ [0-9]+ ('.' @ [0-9]+)?
  @{decimal, floating}
;

ID:
  @ ([a-zA-Z_][a-zA-Z0-9_]*)
  {@}
;
```

Two tokens, a handful of symbols. `@` says "capture this", `@{decimal, floating}` names the captures, and `{@}` says "this captured thing *is* the node". Don't worry if that's not clear yet, [[Your First Grammar]] walks through it slowly.

## Honest status

We'd rather tell you where things stand than surprise you later:

| Area | Status |
|---|---|
| Lexer (DFA tables, selective captures, semantic actions) | ✅ Working, under heavy testing |
| LL(k) parser | 🧪 Mostly correct, still being tuned and tested |
| LR family (LR(0), LR(1), LALR, LR(\*)) | 🧪 Generated, with automatic runtime disambiguation. No Python pseudocode (advanced rules) and no proper failure handling yet |
| C++17 output | ✅ Compiles and runs |
| Fail blocks (error recovery) | 🧪 Limited for now, and not yet supported for LR-family parsers |
| Rules inside tokens | 🔮 Planned, not implemented yet |
| PLL algorithm, Python target, grammar standard library | 🔮 Planned |

More detail in [[Roadmap and Status]].

## Where to go next

1. [[Getting Started]]: build ISPA and run it for the first time
2. [[Your First Grammar]]: a gentle walkthrough
3. [[Grammar Syntax]]: the full reference
4. [[Command Line Reference]]: every flag
5. [[Generated Code]]: what ISPA gives you back
6. [[Runtime API]]: the lexer and parser base classes
7. [[Error Recovery]]: fail blocks
8. [[Roadmap and Status]]: what's coming

If something is confusing, that's a documentation bug, and we'd love to hear about it. Open an [[issue](https://github.com/Sinfolke/ispa-parser-generator/issues)](https://github.com/Sinfolke/ispa-parser-generator/issues) or start a [[discussion](https://github.com/Sinfolke/ispa-parser-generator/discussions)](https://github.com/Sinfolke/ispa-parser-generator/discussions).