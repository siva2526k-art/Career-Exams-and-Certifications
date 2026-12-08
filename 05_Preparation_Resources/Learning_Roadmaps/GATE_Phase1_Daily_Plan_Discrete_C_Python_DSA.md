# GATE Phase 1 Daily Execution Plan: Discrete Math + C Programming & DSA + Python DSA

> **Daily Time Commitment:** **2 Hours 30 Minutes** (150 mins)
> - **Slot 1 (60 mins):** Discrete Mathematics (`[GATE CS + DA Logic Overlap]`)
> - **Slot 2A (60 mins):** C Programming & Data Structures (`[GATE CS Depth]`)
> - **Slot 2B (30 mins):** Python Programming + Implementing DSA in Python (`[GATE DA + AI/ML Depth]`)

---

## Daily Schedule Breakdown

```
┌────────────────────────────────────────────────────────────────────────────┐
│ 2.5-HOUR DAILY EXECUTION SPLIT (PHASE 1: DISCRETE + PROGRAMMING + DSA)     │
├──────────────────────┬────────────────────┬────────────────────────────────┤
│ SLOT 1 (60 Mins)     │ SLOT 2A (60 Mins)  │ SLOT 2B (30 Mins)              │
│ Discrete Mathematics │ C Prog & DSA (CS)  │ Python + DSA Concepts (DA)     │
└──────────────────────┴────────────────────┴────────────────────────────────┘
```

---

## Slot 1 (60 Mins Daily): Discrete Mathematics — Exact Topics

Follow these 5 units strictly in order:

### Unit 1: Propositional & First-Order Logic *(Also covers GATE DA's AI Logic!)*
1. **Propositional Logic:** Propositions, logical connectives ($\land, \lor, \neg, \rightarrow, \leftrightarrow$), truth tables, tautology, contradiction, contingency.
2. **Logical Equivalences & Normal Forms:** De Morgan's laws, implication identities, Conjunctive Normal Form (CNF), Disjunctive Normal Form (DNF).
3. **Rules of Inference:** Modus Ponens, Modus Tollens, Hypothetical Syllogism, testing validity of arguments.
4. **First-Order (Predicate) Logic:** Predicates, Universal ($\forall$) and Existential ($\exists$) quantifiers, **nested quantifiers** (order matters!), negating quantifiers, translating English sentences to FOL.

### Unit 2: Set Theory, Relations, Functions & Lattices
1. **Set Theory:** Operations, Venn diagrams, cardinality, power set, Cartesian product.
2. **Binary Relations:** Matrix & digraph representation, Reflexive, Irreflexive, Symmetric, Antisymmetric, Asymmetric, Transitive closures (Warshall's basics).
3. **Equivalence Relations:** Equivalence classes, partitions, counting equivalence relations (Bell numbers).
4. **Partial Orders (Posets) & Lattices:** Hasse diagrams, maximal/minimal/greatest/least elements, upper/lower bounds (LUB/GLB), **Lattices** (bounded, distributive, complemented).
5. **Functions:** One-to-one (injective), onto (surjective), bijective, inverse, composition, counting functions between finite sets.

### Unit 3: Algebraic Structures (Group Theory)
1. Binary operations, closure, associativity, identity, inverse.
2. Semi-groups, Monoids, **Groups**, Abelian groups.
3. Subgroups, Cyclic groups & generators, Order of element/group, Cosets & **Lagrange's Theorem**.

### Unit 4: Combinatorics & Recurrence Relations
1. Counting rules (Sum & Product), Permutations & Combinations (with and without repetition), Stars & Bars method.
2. **Pigeonhole Principle** (basic & generalized).
3. **Principle of Inclusion-Exclusion (PIE)** & Derangements ($D_n$).
4. **Generating Functions** & **Recurrence Relations** (homogeneous & non-homogeneous linear recurrences).

### Unit 5: Graph Theory
1. Graph terminology, Handshaking Lemma ($\sum \deg(v) = 2|E|$), degree sequences (Havel-Hakimi).
2. Special graphs: Complete ($K_n$), Bipartite ($K_{m,n}$), Regular, Cycle, Complement.
3. Connectivity: Walks, trails, paths, cycles, cut-vertices, bridges, Trees & Spanning Trees (Cayley's formula $n^{n-2}$).
4. **Eulerian & Hamiltonian Graphs:** Exact conditions for Euler circuit/path; Dirac/Ore conditions.
5. **Planar Graphs & Coloring:** Euler's formula ($V - E + F = 2$), Kuratowski's theorem ($K_5, K_{3,3}$), Chromatic number ($\chi(G)$), Vertex Cover & Matching basics.

---

## Slot 2A (60 Mins Daily): C Programming & Data Structures (GATE CS)

Follow these 4 phases strictly in order:

### Phase 1: Programming in C *(Focus on GATE Output-Tracing Traps)*
1. **Basics & Operators:** Data types, integer promotion, signed/unsigned overflow, operator precedence & associativity, short-circuiting (`&&`, `||`), bitwise operators (`&`, `|`, `^`, `<<`, `>>`).
2. **Control Flow & Functions:** `switch-case` fallthrough, loop edge cases, static vs automatic variables, **storage classes** (`auto`, `static`, `extern`, `register`), lexical vs dynamic scoping.
3. **Recursion:** Call stack activation records, tail vs non-tail recursion, recursive tree tracing (GATE's favorite trap!).
4. **Pointers & Arrays (Critical Weightage):**
   - Pointer arithmetic (`p + i`, `p1 - p2`), `void*`, null/dangling pointers.
   - 1D & 2D array decay (`a[i][j]` vs `*(*(a + i) + j)`), pointer to an array vs array of pointers.
   - Strings (`char*` literal vs `char[]` array), `strlen` vs `sizeof`.
5. **Structs, Unions & Dynamic Memory:** Memory alignment/padding, `struct` vs `union`, self-referential structures, `malloc`, `calloc`, `realloc`, `free`.

### Phase 2: Linear Data Structures
1. **Arrays:** Row-major and column-major address calculation formulas, sparse matrix representations.
2. **Stacks:** Array & linked implementation, **Infix-to-Postfix conversion**, **Postfix evaluation**, Balanced parentheses, Towers of Hanoi call trace.
3. **Queues:** Simple queue, **Circular queue** (`(rear + 1) % N == front`), Deque, Priority queue.
4. **Linked Lists:** Singly, Doubly, Circular linked lists — insertion/deletion pointer updates, middle element, reversal, loop detection, time complexities of each operation.

### Phase 3: Trees & Binary Heaps
1. **Binary Trees:** Strict/Full/Complete binary tree node-height formulas, leaf vs internal node relation ($L = I_2 + 1$).
2. **Tree Traversals:** Inorder, Preorder, Postorder, Level-order; constructing unique tree from `(Inorder + Preorder)` or `(Inorder + Postorder)`.
3. **Binary Search Trees (BST):** Search, insert, **deletion (0, 1, 2 children cases)**, worst-case skewed vs average height, Catalan numbers for counting unique BSTs.
4. **AVL Trees:** Balance factor ($-1, 0, +1$), **LL, RR, LR, RL rotations**, minimum/maximum nodes for given height $h$.
5. **B & B+ Trees:** Order $p$, calculating max/min keys & block pointers per node, split operations.
6. **Binary Heaps:** Min-heap & Max-heap array index formulas (`parent = (i-1)/2`), `insert` ($O(\log n)$), `extract_max` ($O(\log n)$), **`build_heap` ($O(n)$ proof)**, Heapsort.

### Phase 4: Hashing
1. Hash functions (division, multiplication), load factor ($\alpha = n/m$).
2. Collision resolution: **Separate Chaining** vs **Open Addressing** (Linear Probing, Quadratic Probing, Double Hashing).
3. Primary & secondary clustering, deletion markers (tombstones), expected probe analysis.

---

## Slot 2B (30 Mins Daily): Learning Python + DSA Concepts (GATE DA)

> **Rule:** First spend **Week 1–2** learning Python fundamentals; from **Week 3 onward**, code in Python the **exact same Data Structure** you learned in Slot 2A that day!

### Weeks 1–2: Core Python Foundations (30 mins/day)
1. **Syntax & Types:** Variables, dynamic typing, numeric types, strings & **slicing** (`s[start:end:step]`).
2. **Control Flow & Functions:** `if/elif/else`, `for` with `range`/`enumerate`/`zip`, `while`, `def`, default arguments, `*args`, `**kwargs`, **recursion** (`sys.getrecursionlimit`), scope (**LEGB rule**).
3. **Python Built-in Data Structures & Their Internal Time Complexities:**
   - **`list`** (dynamic array: append $O(1)$ amortized, insert/pop(0) $O(n)$, indexing $O(1)$).
   - **`tuple`** (immutable sequence, hashable if elements are immutable).
   - **`dict`** (hash table: get/set/in $O(1)$ average).
   - **`set`** (hash set: membership $O(1)$, union/intersection/difference).
4. **Pythonic Idioms:** List/dict/set comprehensions, `lambda`, `map`, `filter`, `sorted(..., key=...)`.

### Weeks 3 Onward: Synced DSA Practice in Python (30 mins/day)
1. **Arrays & Strings:** Two-pointer & sliding window problems using Python lists & slicing.
2. **Stacks & Queues:**
   - Stack via `list` (`.append()`, `.pop()`) and `collections.deque`.
   - Queue & Circular Queue via `collections.deque` (`.append()`, `.popleft()` in $O(1)$).
   - Write Infix-to-Postfix & Postfix evaluator in Python.
3. **Linked Lists:** Build `class Node` & `class LinkedList` (insert, delete, reverse iteratively & recursively).
4. **Trees & BST:** Build `class TreeNode`, implement recursive Preorder/Inorder/Postorder + iterative BFS Level-Order using `deque`, implement BST insert/search/delete.
5. **Heaps:** Practice Python's `heapq` (`heapify`, `heappush`, `heappop`, min-heap & max-heap negation trick) + write custom `sift_up` / `sift_down`.
6. **Hashing & Graph Prep:**
   - Frequency counting & Two-Sum patterns via `dict`, `collections.Counter`, `defaultdict`.
   - Build Adjacency List (`defaultdict(list)`) and code **BFS** & **DFS** in Python (bridging straight into Algorithms!).

---

> **Strategy Rule:** Use **C in Slot 2A** purely to understand memory, pointers, internals, and GATE CS code-tracing questions. Use **Python in Slot 2B** as your fast problem-solving & interview coding language (`list`, `dict`, `set`, `deque`, `heapq`). Do **not** grind LeetCode in C!

---

## 10-Week Synchronized Execution Plan

| Week | **Slot 1 (60m): Discrete Math** | **Slot 2A (60m): C Internals & GATE CS** | **Slot 2B (30m): Python Coding & DSA** | **Weekend (45m)** |
| :--- | :--- | :--- | :--- | :--- |
| **Week 1** | Propositional Logic, Truth Tables, CNF/DNF, Inference Rules | C Basics: Data types, Precedence, Bitwise, `switch`/Loops | Python Core: Dynamic typing, Strings, Slicing, Loops, Functions | Logic PYQs + Aptitude |
| **Week 2** | First-Order Logic ($\forall, \exists$, Nested Quantifiers) | C Functions, Storage Classes (`static`, `extern`), Recursion Stack | Python Internals: `list`, `tuple`, `dict`, `set` complexities + Comprehensions | FOL PYQs + Trace C Recursion |
| **Week 3** | Set Theory, Binary Relations & Properties | C **Pointers**, Pointer Arithmetic, 1D/2D Arrays, Strings (`char*`) | Python Lists & Two-Pointer / Sliding Window Problems | C Pointer GATE PYQs |
| **Week 4** | Equivalence Relations, Partitions, Posets, Hasse Diagrams | `struct` vs `union`, Dynamic Memory (`malloc`/`free`), 1D/Row-Major Arrays | Python Classes (`Node`), OOP Basics & Recursion Practice | Poset/Relation PYQs |
| **Week 5** | Lattices & Functions (Injective, Surjective, Bijective) | **Linked Lists** in C (Singly, Doubly, Circular via `struct` + pointers) | Linked Lists in Python (Reversal, Cycle detection, Merge sorted) | Lattice + LL PYQs |
| **Week 6** | Algebraic Structures (Monoids, Groups, Subgroups, Lagrange) | **Stacks & Queues** in C (Circular Queue, Infix-to-Postfix, Postfix Eval) | Stacks/Queues using `deque` (Valid Parentheses, Next Greater, Postfix) | Group Theory + Stack PYQs |
| **Week 7** | Counting, Permutations/Combinations, Pigeonhole Principle | **Binary Trees** in C (Node formulas, Traversals, Tree Reconstruction) | Tree Traversals in Python (`TreeNode`, Recursive DFS + BFS with `deque`) | Combinatorics PYQs |
| **Week 8** | Inclusion-Exclusion, Derangements, Recurrence Relations | **BST & AVL Trees** (Deletion cases, LL/RR/LR/RL rotations, B/B+ Basics) | BST Coding Problems in Python (Validate BST, LCA, Kth Smallest) | Recurrence + AVL PYQs |
| **Week 9** | Graph Basics, Handshaking Lemma, Bipartite, Spanning Trees | **Binary Heaps** (Array mapping, `build_heap` $O(n)$, Heapsort) | Python `heapq` Module (Top-K Elements, Merge K Sorted, Min/Max Heap) | Graph + Heap PYQs |
| **Week 10** | Eulerian, Hamiltonian, Planarity ($V-E+F=2$), Coloring | **Hashing** (Chaining, Linear/Quadratic Probing, Double Hashing) | Python `dict`/`Counter`/`defaultdict` Patterns + Adjacency List BFS/DFS | Full Phase 1 Revision Test |

---

## Checkpoints: How You Know You Are Done With Phase 1
- **Discrete Math:** Can solve all previous 15 years of GATE CS Discrete Math PYQs cleanly (especially FOL quantifiers, Posets/Lattices, Counting, and Graph Euler/Planarity).
- **C & DSA (CS):** Can trace tricky C pointer + static recursion snippets on paper without running a compiler, and hand-trace AVL rotations, BST deletions, heapify, and hash probing.
- **Python DSA (DA):** Can write clean, bug-free Python implementations for Stacks, Queues, Linked Lists, BST traversals, Heaps, and Hash Maps without relying on memorization.
