# 42sh

**We built our own Unix shell from zero in C: its own parser, its own line editor, scripting, aliases, history and a git-aware prompt. Zero external dependencies.**

```sh
> set name=world
> echo hello $name | cat
hello world
> alias ll ls -l
> repeat 3 echo beat
beat
beat
beat
> if ( 1 ) then
? echo scripted
? endif
scripted
```

## Features

**Language**
- Pipes, `;`, `&&`, `||`, input and output redirections (`<`, `<<`, `>`, `>>`).
- `if` / `then` / `endif`, `while` and `for` loops.
- Local variables (`set`, `unset`) and environment variables (`setenv`, `unsetenv`, `env`), with `$?` exit status.
- Aliases (`alias`, `unalias`), resolved by `which` and `where` too.
- Runs scripts passed as files, not only interactive input.

**Interactive experience**
- Custom line editing through its own readline library.
- Persistent command history (`history`) saved to a file.
- **Custom prompt** via `PS1` with `\u`, `\w` and `\W`, plus a **git integration** that shows the current branch, fish-style.
- `~/.42shrc` loaded at startup, `precmd` and `cwdcmd` hooks, `ignoreeof`.

**Builtins**
`cd`, `echo`, `exit`, `exec`, `env`, `setenv`, `unsetenv`, `set`, `unset`, `alias`, `unalias`, `history`, `repeat`, `which`, `where`, `reload`, `version`.

Full reference in [`docs/`](docs/): [builtins](docs/builtins.org), [operators](docs/operators.org), [statements](docs/statements.org), [variables](docs/variables.org).

## Build and run

Needs `gcc` and GNU `make`. No other dependency.

```sh
make            # release build, produces ./42sh
./42sh
```

Other builds: `make debug`, `make sanitize` (AddressSanitizer, for testing). `make fclean` removes everything.

## Tests

```sh
make tests_run      # unit tests (Criterion), then `gcovr .` for coverage
make ftests_run     # functional tests: compares 42sh output against tcsh
```

The functional test runner in `tests/` supports inline cases and file-based scripts (`##file`).

## Team

A group project, built by a team of students.

## License

See [LICENSE](LICENSE).
