# DSA in C++

Collection of **247** C++ Data Structures, Algorithms, and competitive programming practice implementations organized across 22 topic directories.

## Topics Covered

| Category | Directory | Programs | Focus Areas |
|---|---|---|---|
| Arrays & Matrices | `2D_Array/` | 5 | Matrix multiplication, transpose, Pascal's triangle |
| Dynamic Programming | `DP/`, `2D_DP/` | 5 | Dice combinations, Frog 1, coin minimization, 2D DP |
| Binary Search | `BinarySearch/`, `BinarySearchOnAnswer/` | 20 | Rotated arrays, lower/upper bounds, parametric search |
| Bit Manipulation | `Bitwise/` | 4 | Odd/even checks, powers of 2, divisibility |
| Strings & Char Arrays | `String/`, `CharacterArray/` | 31 | Palindromes, compression, anagrams, substrings |
| Linked Lists & Assignments | `DSA_Assignments/` | 16 | Singly, doubly, and circular linked list operations |
| Recursion | `Recursion/` | 26 | Subsets, sorting, backtracking, digit problems |
| Vectors & General DSA | `Vectors/`, `Questions/`, `Practice/` | 79 | Two-pointer, sliding window, prefix sum, Dutch flag |
| STL & Containers | `Maps/`, `Sets/`, `Pair/`, `Stl/`, `Lamdas/`, `Point/`, `Pointer/` | 16 | Maps, sets, pairs, pointers, lambdas, comparators |
| Contest Solutions | `Contest/` | 27 | Timed competitive programming solutions |
| Pattern Problems | `Patterns/` | 18 | Nested-loop geometric and numeric patterns |

## Getting Started

### Prerequisites

- A C++17+ compiler (GNU `g++` recommended; several competitive programming solutions use `#include <bits/stdc++.h>`, which is standard in GCC/libstdc++ rather than Apple Clang)

### Compile & Run a Program

Compile and execute any individual `.cpp` file locally:

```bash
g++ -std=c++17 -O2 BinarySearch/MinRotated.cpp -o min_rotated
./min_rotated
```

## Repository Hygiene

- Compiled binaries, `.dSYM` artifacts, `.DS_Store`, and IDE scratch files (`tempCodeRunnerFile*`) are excluded via `.gitignore`.
- No external third-party libraries or secrets are required.

## Notes & Limitations

- Educational C++ practice repository; programs read standard input (`stdin`) or use inline sample cases rather than a unified test runner.
- Non-web CLI codebase — not intended for web hosting.

## License

Licensed under the [MIT License](LICENSE).
