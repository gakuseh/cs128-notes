# Day 4: Expressions and Statements

**Expression**: bunch of operators and operands, specifies a computation, and
**results in a value**.

Precedence is basically just order of operations. Operators of higher precedence
takes its operands before an operator of lower precedence.

Parentheses override precedence.

Precedence, higest to lowest. Same row means same precedence

| Operators            | Description                         |
| -------------------- | ----------------------------------- |
| `!`, unary `-`       | logical negation, negation          |
| `*`, `/`, `%`        | multiplication, division, remainder |
| `+`, binary `-`      | addition, subtraction               |
| `<<`                 | stream insertion                    |
| `<`, `<=`, `>`, `>=` | relational comparison               |
| `==`, `!=`           | equality comparison                 |
| `&&`                 | logical and                         |
| `\|\|`               | logical or                          |
| `=`                  | assignment                          |

Notice, it's mostly like PEMDAS, then stream insertion, then comparison, then
boolean operators, then assignment

Also, from left to right

# Associativity

What happens when we have an expression of operators of all equal precedence?

e.g.

```cpp
20 - 15 - 3
```

Depends on **left or right associativity**

`-` is left associative, so operators on the left are grouped together

```cpp
20 - 15 - 3 // compiler sees all equal precedence. cannot separate, so start assoiciativity
(20 - 15) - 3
5 - 3
2
```

had `-` been right associative, then

```cpp
20 - 15 - 3
20 - (15 - 3)
20 - 12
8
```

**ASSIGNMENT is RIGHT associative. Also, assignment results in an expression**
**that returns the value stored in the variable.**

```cpp
x = y = 5
x = (y = 5)
x = (5)
x
```

> Precedence and associativity fix the grouping of an expression. They do not
> fix the order in which the operands are evaluated.

So `left && right`. Nothing forces && to evaluate the left or right first, or
skip one entirely. This allows for "short circuiting"

# Statements

expressions evaluate to value, but statements are run "for their effect". they
gotta do something, and form the basis of the program

> A compound statement is a sequence of statements enclosed in braces, and it is
> a single statement wherever one statement is expected [...] The body of main
> is a compound statement.

It is a STATEMENT, not an expression, so this can't be put where expressions are
expected.

> A semicolon on its own is a null statement, which is a statement that does
> nothing. It is written deliberately where the grammar requires a statement and
> no work is to be performed.
