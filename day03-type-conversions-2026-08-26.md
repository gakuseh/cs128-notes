# Day 3: Type Conversions

2026-08-26

**Nothing in an expression defines the type of the value**. Thus, the resulting
type of the expression depends on the values of the operands.

The type of the destination (i.e. the type of the variable the value is being
stored in) plays no role in evaluating the initializer.

Arithmetic operators must be performed on two operands of the same type. Thus,
C++ automatically converts values of one type into the correct type.

int --> double

char, bool --> int

these are **implicit**

# Explicit cast

use `static_cast`

```cpp
static_cast<type>(expression)
```

Widening: No data lost, bc dest data val can hold every bit of info as source

Narrowing: Data must be lost because destination value is too small.

Double greater than max int then convert to int is undefined

Casts create a new object, and the old object/value is not overwritten
