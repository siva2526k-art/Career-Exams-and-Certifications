# Week 0 (5-Day Head-Start Bootcamp): 2 Hours C + 2 Hours Python Per Day

> **Goal:** Before Week 1 begins next week, master 100% of core **C** and **Python** fundamentals in **5 days (4 hours/day = 20 hours total)** so you enter Week 1 ready for GATE-level tracing and Data Structures.
> - **Hardcopy Books Used:** Reema Thareja (*Programming in C* & *Python*)
> - **Soft-Copy Supplements:** `Beej's Guide to C` (for Day 4 pointers)

---

## Daily 4-Hour Structure (Day 1 to Day 5)

```
┌────────────────────────────────────────────────────────────────────────────┐
│ 4-HOUR DAILY BOOTCAMP SPLIT                                                │
├─────────────────────────────────────┬──────────────────────────────────────┤
│ SESSION 1 (2 Hours): C Programming  │ SESSION 2 (2 Hours): Python          │
│ 60m Concept + 60m Dry-Run & Code    │ 60m Concept + 60m Hands-on Coding    │
└─────────────────────────────────────┴──────────────────────────────────────┘
```

---

## Day 1: Basics, Types, Operators & Slicing

### Session 1 (2 Hours): C Basics & Traps *(Reema Thareja)*
- **Hour 1 (Concepts):**
  - Compilation pipeline (`gcc`), `#include`, `main()`, `printf`/`scanf` format specifiers (`%d`, `%f`, `%c`, `%zu`).
  - Data types (`char`, `int`, `short`, `long`, `float`, `double`), `signed` vs `unsigned`, `sizeof()`.
  - Integer division trap (`7 / 2 == 2`), implicit promotion & explicit casting `(float)a / b`.
  - Precedence/associativity (`++i` vs `i++`), short-circuiting (`&&`, `||`), Bitwise operators (`&`, `|`, `^`, `~`, `<<`, `>>`).
- **Hour 2 (Practice Programs):**
  1. Print ASCII values and sizes of every data type.
  2. Swap two integers using XOR (`^`) without a temporary variable.
  3. Check even/odd and power-of-2 using bitwise `&`.
  4. Dry-run 8 precedence & short-circuit C expressions on paper, then verify with `gcc`.

### Session 2 (2 Hours): Python Core & Strings *(Reema Thareja)*
- **Hour 1 (Concepts):**
  - Variables, dynamic typing (`type()`, `id()`), numeric operators (`/`, `//`, `%`, `**`), `f-strings`.
  - Strings: positive/negative indexing, **Slicing** (`s[start:end:step]`, `s[::-1]`), string methods (`.split()`, `.join()`, `.strip()`, `.lower()`).
  - Conditionals: `if / elif / else`, truthiness (`0`, `""`, `[]`, `None`), chained comparisons (`10 < x < 20`).
- **Hour 2 (Practice Programs):**
  1. Palindrome checker using slicing.
  2. Reverse words in a sentence (`" ".join(s.split()[::-1])`).
  3. Grade & leap-year calculator using clean chained comparisons.

---

## Day 2: Control Flow, Loops, Functions & Recursion

### Session 1 (2 Hours): C Control Flow, Scope & Recursion
- **Hour 1 (Concepts):**
  - Dangling `else`, `switch-case` fallthrough (with/without `break`), `for`, `while`, `do-while`, comma operator `(a, b)`.
  - Functions & prototypes, pass-by-value.
  - **Storage Classes:** `auto` vs **`static`** (local variable retaining state across calls — classic GATE question!) vs `extern`.
  - Recursion & Call-Stack activation records (hand-tracing recursive trees).
- **Hour 2 (Practice Programs):**
  1. Static counter function showing persistent values across 5 calls.
  2. Factorial & Fibonacci (both iterative `for` loop and recursive).
  3. Trace 5 recursive C functions with `static` variables on paper.

### Session 2 (2 Hours): Python Loops, Functions & Recursion
- **Hour 1 (Concepts):**
  - Loops: `for` with `range()`, `enumerate()`, `zip()`, `while`, `break`, `continue`, `for ... else`.
  - Functions: `def`, positional/keyword args, **mutable default argument trap** (`def f(x=[]):`), `*args`, `**kwargs`, tuple returns.
  - Scope (**LEGB rule**: Local, Enclosing, Global, Built-in) and `global`/`nonlocal`.
  - Python recursion basics & `sys.getrecursionlimit()`.
- **Hour 2 (Practice Programs):**
  1. Prime number checker + list all primes up to $N$.
  2. Count vowels/consonants/digits in a sentence using `enumerate()`.
  3. Recursive Fibonacci with memoization dictionary preview + Binary Search preview.

---

## Day 3: Arrays & C-Strings vs. Python Lists & Tuples

### Session 1 (2 Hours): C Arrays & Strings
- **Hour 1 (Concepts):**
  - 1D Arrays: contiguous memory layout, indexing formula, array size limits (`sizeof(arr)/sizeof(arr[0])`).
  - 2D Arrays: row-major memory layout, passing 1D/2D arrays to functions (why column dimension is required in parameter `int a[][C]`).
  - C Strings: `'\0'` null terminator, `char s[] = "hi"` vs `char *s = "hi"`, `strlen` vs `sizeof`, `<string.h>`.
- **Hour 2 (Practice Programs):**
  1. Reverse an array in-place and find min/max/second-largest.
  2. Linear search and Binary search in C.
  3. Matrix addition & transpose (2D array).
  4. Manual `my_strlen()` and string reverse without `<string.h>`.

### Session 2 (2 Hours): Python Lists, Comprehensions & Tuples
- **Hour 1 (Concepts):**
  - **`list`:** Dynamic arrays, `.append()`, `.pop()`, `.insert()`, `.extend()`, slicing, `copy()` vs deep copy trap (`[[0]*3]*3` bug!).
  - **List Comprehensions:** `[x*x for x in range(10) if x % 2 == 0]`.
  - Sorting: `.sort()` vs `sorted(arr, key=lambda x: ...)`.
  - **`tuple`:** Immutability, packing/unpacking (`a, b = b, a`).
- **Hour 2 (Practice Programs):**
  1. Rotate a list left/right by $k$ positions using slicing.
  2. Build a $3 \times 3$ matrix cleanly and compute its transpose with list comprehension.
  3. Sort a list of `(name, score)` tuples by descending score, then alphabetical name.
  4. Remove duplicates from a list while preserving original order.

---

## Day 4: C Pointers & `malloc` vs. Python Dicts & Sets

### Session 1 (2 Hours): C Pointers & Dynamic Memory *(Reema Thareja + Beej's Guide)*
- **Hour 1 (Concepts):**
  - Address-of (`&`) and Dereference (`*`) operators; pointer variables (`int *p = &x;`).
  - **Pointer Arithmetic:** `p + 1` advances by `sizeof(*p)` bytes; `p2 - p1`.
  - **Pointers & Arrays:** `a[i]` is identical to `*(a + i)`; traversing arrays with pointers; passing by reference (`void swap(int *a, int *b)`).
  - **Dynamic Memory Allocation (`<stdlib.h>`):** `malloc()`, `calloc()`, `realloc()`, `free()`, `NULL` pointers, memory leaks & dangling pointers.
- **Hour 2 (Practice Programs):**
  1. Write `swap(int *a, int *b)` and verify addresses with `%p`.
  2. Allocate a dynamic array of size $N$ using `malloc`, read values, compute sum, and `free()` it.
  3. Reverse an array using two pointers (`left` and `right`).
  4. Trace 6 GATE-style pointer & 2D array (`*(*(a+i)+j)`) snippets on paper.

### Session 2 (2 Hours): Python Dictionaries & Sets *(Hash-Map Superpowers)*
- **Hour 1 (Concepts):**
  - **`dict`:** Key-value hash table ($O(1)$ lookup), `.get()`, `.keys()`, `.values()`, `.items()`, `in` operator, immutable-key rule.
  - **`collections` Power Tools:** `Counter` and `defaultdict(list / int)`.
  - **`set`:** Unique elements ($O(1)$ lookup), `.add()`, `.remove()`, union `|`, intersection `&`, difference `-`, symmetric difference `^`.
  - Dict & Set Comprehensions.
- **Hour 2 (Practice Programs):**
  1. **Two-Sum in $O(n)$:** Given list `nums` and `target`, find indices using a `dict`.
  2. Word & character frequency counter using `dict` and `Counter`.
  3. Group a list of words by their first letter / length using `defaultdict(list)`.
  4. Find intersection and missing numbers between two lists using `set`.

---

## Day 5: C Structs & Linked Nodes vs. Python OOP & Mixed Mini-Test

### Session 1 (2 Hours): C Structures, Unions & Linked List Bridge
- **Hour 1 (Concepts):**
  - `struct` declaration, `.` dot operator vs `->` arrow operator on struct pointers.
  - `typedef struct` shortcut, `struct` vs `union` (shared memory & `sizeof`), memory padding basics.
  - **Self-Referential Structs:** `struct Node { int data; struct Node *next; };` — how C builds Linked Lists and Trees in memory!
- **Hour 2 (Practice Programs):**
  1. Create a `Student` struct array and print top scorer using a pointer `->`.
  2. Manually allocate 3 `struct Node` blocks with `malloc`, link `n1->next = n2; n2->next = n3;`, and write `printList(struct Node *head)`!

### Session 2 (2 Hours): Python OOP + Final 5-Day Mini-Test
- **Hour 1 (Concepts + Code — Python OOP for DSA):**
  - `class`, `__init__`, `self`, instance attributes vs class attributes, `__str__`.
  - Build `class Node` and `class LinkedList` (with `append()` and `display()`) in Python — see how clean it looks compared to C!
- **Hour 2 (60-Min Self-Assessment Mini-Test):**
  - **Part A (30 mins — C Tracing):** Solve 5 tricky C questions (integer division, `static` recursion, bitwise XOR, pointer arithmetic, struct `->`) on paper first.
  - **Part B (30 mins — Python Coding):** Code from scratch without looking at notes:
    1. Valid Anagram (using `dict`/`Counter`)
    2. Move zeroes to end of list in-place
    3. Merge two sorted lists into one sorted list

---

## Ready for Week 1!
Once Day 5 finishes, you enter **Week 1** ([Week_01_Daily_Timetable.md](Week_01_Daily_Timetable.md)) already fluent in both **C pointers/structs** and **Python lists/dicts/sets/OOP**.
