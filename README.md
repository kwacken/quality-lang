# quality
Finally a quality programming language

Written by Milo Turner & Zachery Casey

# Example

```
# cat example/hello.ql

include(`stdio.ql')

main :: -> int
main = {
    puts("Hello world!")
    0
}

# ./qcc -c -I stdlib example/hello.ql
Compiling...
Completed with code 0

# ls
a.out  qcc

# ./a.out
Hello world!
```

# Compiler
Compiles to C or uses `cc` to compile to a binary.

# File extension
All quality source files are appended with the extension '.ql'. The compiler refuses to take input without such an extension.

# Macro system
M4 is currently being used for the macro system... Official writeup of usage is TODO. Currently, default M4 usage is supported, rather than an official style.

# Requirements
- M4
- ocaml
- Menhir (opam install menhir)
- Batteries (See Batteries docs)
