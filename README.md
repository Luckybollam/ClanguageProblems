# K&R C Exercises

**My solutions to 80+ exercises from *The C Programming Language* (Kernighan & Ritchie), worked through over the summer of 2025 to learn pointers, memory management and data structures in C.**

These are learning exercises, not finished software. Some solutions are partial or have known bugs, and they're kept here as a record of working through the book.

## Highlights

| Exercise | File | What it covers |
|---|---|---|
| **Custom `malloc` and `free`** | [`myMandF.c`](myMandF.c) | A memory allocator that manages a free list of blocks |
| **RPN calculator** (4-3 to 4-11) | [`chapter4/4.3-11.c`](chapter4/4.3-11.c) | Reverse Polish notation calculator built on a stack, with extra operators (`%`, `^`) and stack commands (print top, swap, duplicate, clear) |
| **Unix-style `sort`** (5-14 to 5-17) | [`chapter5/5.14-17.c`](chapter5/5.14-17.c) | Sorts lines with options for numeric, reverse, case-insensitive and field sorting, using a quicksort that takes a function pointer as its comparison |
| **Declaration parser** (5-18) | [`chapter5/5.18.c`](chapter5/5.18.c) | Recursive-descent parser that turns C declarations into plain English, with support for qualifiers like `const` and `volatile` |
| **Word-frequency counter** (6-4) | [`chapter6/6.4.c`](chapter6/6.4.c) | Counts word frequencies with a self-referential binary tree, then prints the words sorted by how often they appear |

## Contents

| Folder | K&R chapter | Topics |
|---|---|---|
| [`chapter1`](chapter1) | 1. A Tutorial Introduction | Variables, loops, character I/O, arrays |
| [`chapter2`](chapter2) | 2. Types, Operators and Expressions | Type conversion, bitwise operators |
| [`chapter3`](chapter3) | 3. Control Flow | Conditionals, loops, `switch` |
| [`chapter4`](chapter4) | 4. Functions and Program Structure | Multi-file programs, scope, recursion |
| [`chapter5`](chapter5) | 5. Pointers and Arrays | Pointer arithmetic, pointer arrays, function pointers |
| [`chapter6`](chapter6) | 6. Structures | Structs, binary trees, hash tables |
| [`chapter7`](chapter7) | 7. Input and Output | Formatted I/O, variable-length argument lists |
| [`chapter8`](chapter8) | 8. The UNIX System Interface | Low-level I/O, storage allocation |

Files are named by exercise number, so `chapter5/5.3.c` is exercise 5-3. A file like `4.3-11.c` covers a range of exercises that build on the same program.

## Building and running

Each exercise is a standalone C file. Compile it with any C compiler, for example:

```bash
gcc -Wall -o exercise chapter5/5.3.c -lm
./exercise
```

---

By [Likhith Bollam](https://www.linkedin.com/in/likhith-bollam)
