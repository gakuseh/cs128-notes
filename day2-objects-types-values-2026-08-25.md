# Day 2: Objects, types, and values

2026-08-25

**Objects** retain data during the duration of a C++ program.

> An object occupies memory, and memory holds only bits. Bits alone carry no
> meaning, so an object is useless without a rule for reading them, and that
> rule is its type.

Basic primitives: bool, char, int, double

**Objects** can be thought of as the fundamental unit of data in C++. Objects
alone, as stated above, are only bits in memory. The bits decoded according to
its **type** is the **value** of the object.

Objects can be named so that they can be reused; named objects are
**variables**. A **declaration** is a statement that creates an object and gives
it a name (i.e. a variable).

Objects require types, and the variable needs a name, so a declaration requires
at least a type and a name.

```cpp
int age;
```

Also, you would want an initializer to store a default value into the variable

```cpp
int age = 1;
```

Not putting an initializer --> object gets whatever bits are already there -->
no promise about what it could be (i.e. undefined) --> very unsafe

> In this course [CS 128], every declaration carries one [an initializer].

# Memory tracing

when tracing memory changes in diagrams, never erase an old value. instead,
cross out old value and write the new one next to it

ofc, in the actual language, the memory is overwritten (you know in most casees
for primitives; heap stuff is different story)

# Constants

**constexpr**: value is known during COMPILATION

**const**: value known only during runtime, but when the variable is declared

you may like `kPascalCaseName` for constants (or js use a linter??)

# Scope

Scopes only affect names, not the object. (Big problem for using heap memory,
but js use smart pointers)

Within a scope, a name can only be declared once

HOWEVER, different scopes, outer scope name gets SHADOWED by inner scope.
Shadowing is **two different objects, one same name**.

**It is idiomatic to declare variables in the NARROWEST scope, and to**
**initialize at the same time as declaring it.**
