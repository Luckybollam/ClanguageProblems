# K&R C Exercises

**About 100 exercises from *The C Programming Language* (Kernighan & Ritchie), worked through over a summer to learn pointers, memory management and data structures in C.**

## Highlights

| Project | Where | What it shows |
|---|---|---|
| **Custom `malloc` and `free`** | [`myMandF.c`](myMandF.c) | A memory allocator that manages a free list of blocks: pointers, structs and low-level memory |
| **RPN calculator** | [`chapter4/4.3-11.c`](chapter4) | Reverse Polish notation calculator with a stack, supporting `+ - * / % ^` and stack commands (print top, duplicate, swap, clear) |
| **Binary-tree word counter** | [`chapter6/`](chapter6) | Counts word frequencies by inserting words into a self-referential binary tree |

<!-- TODO: link straight to the .c file for the RPN calculator and word counter -->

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
gcc -Wall -o exercise chapter5/<file>.c
./exercise
```

---

By [Likhith Bollam](https://www.linkedin.com/in/likhith-bollam)
