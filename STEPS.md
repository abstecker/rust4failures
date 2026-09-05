# Steps

This repository is generated from the book *rust4failures*. Do not open
pull requests here — change the book instead. Every row below is one
commit, and every tag is a permanent link to the code at that point.

| # | Tag | Expect | Subject | Source |
|---|---|---|---|---|
| 001 | `step-001-cargo-init` | pass | init | [src/1stPerspective/ch01-local_development.md](https://abstecker.github.io/rust4failures/1stPerspective/ch01-local_development.html#step-cargo-init) |
| 002 | `step-002-clippy-pendantic` | pass | adding rust-toolchain.toml | [src/1stPerspective/ch01-local_development.md](https://abstecker.github.io/rust4failures/1stPerspective/ch01-local_development.html#step-clippy-pendantic) |
| 003 | `step-003-command_line_pk` | pass | Simple env based command line tool | [src/1stPerspective/ch01a-scratch.md](https://abstecker.github.io/rust4failures/1stPerspective/ch01a-scratch.html#step-command_line_pk) |
| 004 | `step-004-pkio_session` | pass | feat: a Session that answers one line at a time | [src/1stPerspective/ch01a-scratch.md](https://abstecker.github.io/rust4failures/1stPerspective/ch01a-scratch.html#step-pkio_session) |
| 005 | `step-005-command_line_pkio` | pass | Creating example repl | [src/1stPerspective/ch01a-scratch.md](https://abstecker.github.io/rust4failures/1stPerspective/ch01a-scratch.html#step-command_line_pkio) |
| 006 | `step-006-clear-the-kata` | pass | refactor: the Hello kata has done its job | [src/1stPerspective/ch03-rank.md](https://abstecker.github.io/rust4failures/1stPerspective/ch03-rank.html#step-clear-the-kata) |
| 007 | `step-007-rank-enum` | pass | feat: the Rank enum | [src/1stPerspective/ch03-rank.md](https://abstecker.github.io/rust4failures/1stPerspective/ch03-rank.html#step-rank-enum) |
| 008 | `step-008-from-char-broken` | compile_fail | feat: Rank::from(char) (does not compile) · exercise: Make this compile | [src/1stPerspective/ch03-rank.md](https://abstecker.github.io/rust4failures/1stPerspective/ch03-rank.html#step-from-char-broken) |
| 009 | `step-009-from-char` | pass | fix: Rank::from(char) answers for every char | [src/1stPerspective/ch03-rank.md](https://abstecker.github.io/rust4failures/1stPerspective/ch03-rank.html#step-from-char) |
| 010 | `step-010-from-char-tested` | pass | test: from(char), brute force | [src/1stPerspective/ch03-rank.md](https://abstecker.github.io/rust4failures/1stPerspective/ch03-rank.html#step-from-char-tested) |
| 011 | `step-011-kata` | pass | init | [src/2ndPerspective/ch02-cicd.md](https://abstecker.github.io/rust4failures/2ndPerspective/ch02-cicd.html#step-kata) |

## Follow along

`bower-follow` walks this repository one step at a time, on a branch of
your own, and runs the same checks that verified the book:

```sh
cargo install --git https://github.com/ImperialBower/bower bower-follow
bower-follow start --from from-char-broken  # a branch `follow` at that step
bower-follow where  # the step, its chapter, its link
bower-follow check  # the book's own verification, on your tree
bower-follow next   # the next step's diff and files
bower-follow next --hands-on  # only its tests and build files: you write the rest
```

On an exercise, `check` judges your answer and `next` accepts a tree
that passes. In a fork's CI, `bower-follow check --at <step>` judges a
step with no `start`. Nothing here leaves your machine.
