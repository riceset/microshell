<h1 align="center">microshell</h1>

<p align="center"><b><i>A compact C shell experiment for 42 exam practice.</i></b></p>

<p align="center"><img src="docs/assets/demo.png" alt="Actual pipeline and command separator demonstration." width="760"></p>

*Actual pipeline and command separator demonstration. Terminal transcript rendered as PNG.*


Single-file implementation exploring `fork`, `execve`, pipes, `dup2`, process waiting and a built-in `cd`. It takes commands as arguments rather than providing an interactive prompt.

## Compile

```sh
git clone https://github.com/riceset/microshell.git
cd microshell
cc -Wall -Wextra micro.c -o microshell
```

## Example: pipes and command separators

```sh
./microshell /bin/echo 'hello from microshell' '|' \
  /usr/bin/tr 'a-z' 'A-Z' ';' /bin/echo 'done'
```

Actual output:

```text
HELLO FROM MICROSHELL
done
```

The pipe and semicolon are quoted so the parent shell passes them as arguments to microshell.


This is historical exam practice, not a complete or production-ready shell. The implementation is in [micro.c](micro.c).
