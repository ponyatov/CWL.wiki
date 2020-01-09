# 23: `bootstrap-1` in Rust

The `Rust` port of bootstrap interpreter has a goal to replace Python version of `bootstrap-0`.

* `CWL.rs`
* `Cargo.toml`
* part of Makefile

### Goals of `bootstrap-1`

* provide more fast and compact interpreter by removing the need of Python distro required to run
* make graph interpreter able to run on any mid-level embedded devices (such as SOHO routers and low-power dev boards) to be used as experimental scripting engine as-is