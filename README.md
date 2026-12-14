<div align="center">

# shell-in-c

**A tcsh-style shell built from zero in C: its own parser, its own line editor, a git-aware prompt.**

![C](https://img.shields.io/badge/language-C-00599C?logo=c&logoColor=white)
![Build](https://img.shields.io/badge/build-make-427819?logo=gnu&logoColor=white)
![Dependencies](https://img.shields.io/badge/dependencies-zero-brightgreen)
![License](https://img.shields.io/badge/license-GPLv3-blue)

<img src="docs/demo.png" alt="42sh session: variables, pipes, aliases, && / ||, if, repeat and history, with the git branch in the prompt" width="900">

<sub>A real session, captured from <code>./42sh</code> in a pseudo-terminal, inside this repository (hence <code>(main)</code>).</sub>

</div>

## Highlights

- **tcsh flavored language**: pipes, `;`, `&&`, `||`, `<`, `>`, `>>`, backtick substitution and globbing.
- **Scripting**: `if` / `then` / `else` / `endif`, `foreach`, `while`, run from a script file or piped stdin.
- **Variables**: `set` / `unset`, `setenv` / `unsetenv`, and `$?` for the last exit status.
- **Aliases** (`alias`, `unalias`) that `which` and `where` understand.
- **Own line editor** (`lib/42readline`) with tab completion for commands, paths and aliases.
- **Persistent history** in your home directory, browsable with `history`.
- **Prompt you can shape** with `PS1` (`\u`, `\w`, `\W`, `\g`); the default one shows the current git branch.
- **Startup and hooks**: `~/.42shrc`, `precmd` and `cwdcmd` aliases, `ignoreeof`.

<details>
<summary><b>Scripting, also a real run</b></summary>
<br>
<img src="docs/scripting.png" alt="42sh running a script with foreach and while loops" width="800">
</details>

## Quickstart

```sh
make
./42sh
./42sh script.csh     # or: cat script.csh | ./42sh
```

## How it works

```mermaid
flowchart LR
    A[42readline<br/>line editing, completion] --> B[42parser<br/>tokens to syntax tree]
    B --> C[interpreter<br/>variables, aliases, globs]
    C --> D{builtin?}
    D -- yes --> E[run in the shell]
    D -- no --> F[fork + exec<br/>pipes and redirections]
    E --> G[history, $?, prompt]
    F --> G
```

Builtins: `alias cd echo env exec exit history reload repeat set setenv unalias unset unsetenv version where which`.
Full reference in [`docs/`](docs/): [builtins](docs/builtins.org), [operators](docs/operators.org), [statements](docs/statements.org), [variables](docs/variables.org).

## Project layout

```
main.c              entry point
src/shell/          main loop, interpreter, history, autocomplete, prompt
src/builtins/       one file per builtin
src/data/           shell state: variables, aliases, environment
lib/42parser/       parser library
lib/42readline/     line editor library
tests/              Criterion unit tests and tcsh-compared functional tests
```

`make debug` and `make sanitize` (AddressSanitizer) for development, `make tests_run` / `make ftests_run` for the test suites.

## Team

A group project, built by a team of students.

## License

GPLv3, see [LICENSE](LICENSE).

---

Want to see a shell I built on my own? Check out [mysh](https://github.com/OmarCodes022/mysh).
