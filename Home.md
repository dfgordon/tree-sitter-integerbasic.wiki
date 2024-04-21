# Introduction


## The Language

Integer BASIC is the first high level language developed by Apple computer.  It is a BASIC without floating point numbers, hence the name.  It is of interest today mainly as a matter of historical interest or nostalgia.  It is an interpreted language, designed to be programmed by means of line entry.  In particular, the programmer would enter a line, which was immediately parsed, error checked, and tokenized (mainly replacing keywords with negative ASCII characters).  The program could be listed back by way of a detokenizer, or changed by re-entering lines.  In this programming cycle, line numbers are central.

## The Parser

The parser is a machine that takes lines of code and produces a syntax tree.  Analyzing code is generally carried out by producing the syntax tree, and then walking through the nodes of the tree.  The parser is a C library, but bindings exist for other languages, such as Rust, WASM, and Python.

## References

Apple's documentation is a good starting point

* Apple I Manual, 1976