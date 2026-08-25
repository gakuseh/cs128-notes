# Day 1 2026-08-24 Howdy, World

> Programming is understanding; when you can program a task, you understand it.
>
> \- Stroustrup

So, first understand the problem before writing code. Sound it out in natural
language.

Every part of the program's code should account for the program's purpose.

# insertion operator

`<<` is insertion operator

can be chained like in

```cpp
std::cout << "Hello" << std::endl;;
```

# Software development process

To build software, follow the process

1. Analysis
2. Design
3. Implementation
4. Repeat

## Analysis

- Read instructions carefully
- What are the requirements? What are the specifications?
- What problems need to be solved?
- What is your current understanding of the problem?
- What process do you _need_ to do to solve them
- Are there **edge cases** to consider?

## Design

- Establish general structure of your SOLUTION

- Focused on problem solving

- Independent of language

- Consider programming components: What functions, flow structure (loops? if
  statements? recursion?), data structures, libraries you may need to solve the
  problem

- How are the components connected together?

## Implementation

- Implementation begins with TEST CASES, not the final software

- Consider each part of your program, what it takes in, and what it SHOULD
  return

- THEN, write code AGAINST the test case, i.e. using the test cases as a ruler

## Repeat

Don't be afraid to go back steps!

Perhaps your code fails to pass tests. You may need to go back to implementation
(perhaps a misspelled line or two), or perhaps the design phase if there are big
changes. Or, even going back all the way to the analysis part, to reconsider the
constraints (perhaps the code is too slow/too resource intensive, and there now
needs to be a requirement for that)

> Most real progress is made on the return to Analysis.

# C++ Syntax and Semantics

**Token**: Smallest unit that carries meaning in C++; analogous to words. Some
are operands (e.g. `2`) and some are operators (e.g. `+`)

**Expression**: Collection of tokens that evaluates to some result. E.g. , `2`
and `+` can produce the expression `2 + 2`, which evaluates to `4`. Analogous to
sentences

**Statement**: Expressions finally combine to form statements, analogous to
sentences.

**Semantics** is the MEANING of the language. An English sentence may be
grammatically correct, but may not make sense. Likewise, a C++ statement may be
syntatically correct, but be semmantically incorrect.

For example, printing the string "2 + 2" rather than the result 2 + 2.

The compiler **only checks for syntatic mistakes**.

Whether a statement semantically makes sense depends only on the programmer's
choice, which is why the compiler cannot know.
