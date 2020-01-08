# 02: Why Python for CWL bootstrap

* newbie-friendly and popular
  * huge amount of help and tutorials
* easy to read and write
* does not use any brain-cracking syntax or methodology like Haskell, Lisp, Prolog or OCaml
* has lite and fast virtual machine (Java die!)

The power and speed of the CWL bootstrap version are not mattered. The **goal of the *bootstrap*** is making a minimal batch-operated system able to rebuild itself from its description in the `metaL` language (**metacircular implementation**), and generate interpreter core source code:
* `bootstrap-0` in Python, and
* `bootstrap-1` in C++ (or maybe Nim, Rust, Java,..?)
