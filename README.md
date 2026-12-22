# K&R C Exercises

**My solutions to about 100 exercises from *The C Programming Language* (Kernighan & Ritchie), worked through over the summer of 2025 to learn pointers, memory management and data structures in C.**

These are learning exercises, not finished software. Some solutions are partial or have known bugs, and they're kept here as a record of working through the book.

## Highlights

| Exercise | Where | What it covers |
|---|---|---|
| **Custom `malloc` and `free`** | [`myMandF.c`](myMandF.c) | A memory allocator that manages a free list of blocks |
| **RPN calculator** (4-3 to 4-10) | [`chapter4/`](chapter4) | Reverse Polish notation calculator built on a stack, with extra operators and stack commands |
| **Unix-style `sort`** (5-14 to 5-17) | [`chapter5/`](chapter5) | Sorts lines with options for numeric, reverse, case-insensitive and field sorting, using a quicksort that takes a function pointer as its comparison |
| **Declaration parser** (5-18 to 5-20) | [`chapter5/`](chapter5) | Recursive-descent parser that converts between C declarations and plain-English descriptions |
| **Binary-tree word counter** | [`chapter6/`](chapter6) | Counts word frequencies using a self-referential binary tree |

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

## Building and running

Each exercise is a standalone C file.

```bash
gcc -Wall -o exercise chapter5/<file>.c -lm
./exercise
```

---

By [Likhith Bollam](https://www.linkedin.com/in/likhith-bollam)
