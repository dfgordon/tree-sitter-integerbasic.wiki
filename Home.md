# Introduction


## The Language

Integer BASIC is the first high level language developed by Apple computer.  It is a BASIC without floating point numbers, hence the name.  It is of interest today mainly as a matter of historical interest or nostalgia.  It is an interpreted language, designed to be programmed by means of line entry.  In particular, the programmer would enter a line, which was immediately parsed, error checked, and tokenized.  The program could be listed back by way of a detokenizer, or changed by re-entering lines.  In this programming cycle, line numbers are central.

## The Parser

The parser is a machine that takes lines of code and produces a syntax tree.  Analyzing code is generally carried out by producing the syntax tree, and then walking through the nodes of the tree.  The parser is a C library, but bindings exist for other languages, such as Rust, WASM, and Python.

## Tokenization

The parser is designed to make tokenization easy by including the lookahead dependence in the token name.  For example,
```bas
10 PRINT A$;A;
```
will produce the S expression
```s
(source_file [0, 0] - [1, 0]
  (line [0, 0] - [1, 0]
    (linenum [0, 0] - [0, 3])
    (statement [0, 3] - [0, 14]
      (statement_print_str [0, 3] - [0, 8])
      (str_name [0, 9] - [0, 11]
        (dollar [0, 10] - [0, 11]))
      (sep_print_int [0, 11] - [0, 12])
      (int_name [0, 12] - [0, 13])
      (sep_print_null [0, 13] - [0, 14]))))
```
Then, one can apply a simple one-one mapping to produce the tokens.  Notice the lookahead dependence of the `PRINT` and `;` tokens is already resolved.

## Emulation

This parser is intended to emulate the behavior of the Apple parser.  A large number of tests have been constructed to verify this.  Caveats are as follows.

* The Apple parser forbids assignment (without `LET`) to variables that begin with `DSP`, `NODSP`, `NEXT`, and `INPUT`, while this parser allows such assignments.  Downstream tools can easily check `int_name` and `str_name` nodes to correct for this.

* The Apple parser forbids certain immediate mode commands in a program.  This parser allows any immediate mode command in a program.  This is because programmers could, and did, insert illegal commands into the tokenized code using back door methods.

## References

Apple's documentation is a good starting point

* Apple I Manual, 1976