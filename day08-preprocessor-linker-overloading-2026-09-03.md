Four stages to convert source into executable

1. Preprocessor
2. Compiler
3. Assembler
4. Linker

# Preprocessor

`#include` is a preprocessor directive.

`#include` tells to put the entire source of `<iostream>` into the file, as if
it had been typed out at the top.

> The two forms of the directive name two places to look: quotes name a file
> belonging to the project, and angle brackets name one the toolchain supplies.

A preprocessor produces a **translation unit**, i.e. a source file and any
included files.

# Include guard

Multiple includes result in a declaration appearing multiple times in the file.
This results in an error.

To solve this: include guard

```cpp
#ifndef FILENAME_HPP
#define FILENAME_HPP

/* Declarations ... */
#endif
```

# Compiler & Assembler

Compiler turns C++ into assembly code (still human readable but pretty much
1-to-1 to machine code), and then Assembler turns assembly into machine code
(literally just 0 and 1)

Each **translation unit** (see above) is **compiled & assembled separately**,
resulting in **object files**

**object file** is the compiled & assembled result of a SINGLE SOURCE (and
headers)

# Linker

Linker takes multiple object files and links them together. For example, one
source might declare & define a function, while another source only declares and
then uses the function.

Linker lets you use functions you declared and defined in another file

# Overload ranking

1. Exact matches
2. Promoting casts that don't change the value at all
3. Other built in conversions

`int` to `double` is not promoting, because floating point rep is different from
`int`.

If all overloads are at the same rank, then the compiler will throw error

> error: call to '...' is ambiguous

No match argument? Then

> error: no matching function for call to '...'

# Multiple declarations/definitions

multiple declarations ok, multiple definitions are bad
