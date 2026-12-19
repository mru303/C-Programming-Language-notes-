# C Programming Journey

A collection of C programming notes, practice programs and mini-projects, documenting my progress from the fundamentals to data structures and problem-solving.

## Learning roadmap

| Topic | Focus |
| --- | --- |
| [01 — Basics](01-basics/) | Variables, data types, input and output |
| [02 — Operators](02-operators/) | Arithmetic, relational and logical operators |
| [03 — Conditionals](03-conditionals/) | if, else and switch statements |
| [04 — Loops](04-loops/) | for, while and do-while loops |
| [05 — Arrays](05-arrays/) | One-dimensional and multidimensional arrays |
| [06 — Strings](06-strings/) | Character arrays and string handling |
| [07 — Functions](07-functions/) | Declarations, parameters and return values |
| [08 — Recursion](08-recursion/) | Base cases and recursive calls |
| [09 — Pointers](09-pointers/) | Addresses, dereferencing and pointer arithmetic |
| [10 — Structures and unions](10-structures-and-unions/) | Structures, unions and typedef |
| [11 — Dynamic memory](11-dynamic-memory/) | malloc, calloc, realloc and free |
| [12 — File handling](12-file-handling/) | Reading and writing files |
| [13 — Data structures](13-data-structures/) | Linked lists, stacks, queues, trees and graphs |
| [14 — Problem solving](14-problem-solving/) | Practice problems and algorithms |
| [15 — Mini projects](15-mini-projects/) | Small standalone C applications |

The folders are ready for new programs and notes as I learn. This is an ongoing learning repository, not a completed course.

## Running a program

From the repository root, compile a C source file using a C compiler such as Clang or GCC. For example, once `hello_world.c` has been added to `01-basics/`:

```sh
mkdir -p build
cc -std=c17 -Wall -Wextra 01-basics/hello_world.c -o build/hello_world
./build/hello_world
```

## Adding new work

- Save source files in the relevant topic folder with descriptive names, such as `linear_search.c`.
- Add notes or comments to explain important concepts and approaches.
- Use meaningful commit messages and keep compiled executables out of the repository.

## Goals

- Strengthen C programming fundamentals.
- Improve problem-solving and understand data structures.
- Build practical projects and develop good Git and GitHub habits.
