# GATE CS-First + DA-Depth Merged Syllabus & Portions Plan

> **Strategy:** Complete **GATE CS** first while upgrading every overlapping topic (Math, Python DSA, DBMS/Warehousing) directly to **GATE DA depth**. Once GATE CS is complete, only **Machine Learning** and **AI Search/Uncertainty** remain to achieve 100% readiness for **both GATE CS and GATE DA**.

---

## Visual Completion Architecture

```
PHASE 1: COMPLETE GATE CS (With DA Depth Mixed Into Overlapping Units)
 ├── Block 1: Unified Math [CS Math + Full DA Depth (SVD, Gradient Descent, Hypothesis Tests)]
 ├── Block 2: Programming, DSA & DBMS [C + Python Dual Practice + Warehousing/OLAP]
 ├── Block 3: Pure CS Core [Digital Logic, COA, OS, TOC, Compilers, Computer Networks]
 └── Block 4: General Aptitude [Common 15 Marks for CS & DA]
         │
         ▼  (~85% of GATE DA is ALREADY completed as a byproduct!)
PHASE 2: REMAINING GATE DA PORTIONS (Only 2 Units Left!)
 ├── Remaining Unit 1: Machine Learning (Regression, SVM, Trees, PCA, Clustering, MLP)
 └── Remaining Unit 2: Artificial Intelligence (Informed/Adversarial Search, Uncertainty Inference)
```

---

## Phase 1: Portions to Complete GATE CS (With Mixed DA Depth)

Cover these 4 blocks in order. Topics marked **`[+DA Mix]`** go beyond standard CS depth so you never have to revisit those subjects when preparing for DA.

### Block 1: Unified Mathematics (CS + Full DA Depth)

#### Portion 1A: Linear Algebra `[CS + DA Depth]`
- **Core CS Base:** Matrices, determinants, systems of linear equations ($Ax=b$), Gaussian elimination, rank, nullity, eigenvalues and eigenvectors, Cayley-Hamilton theorem, LU decomposition.
- **`[+DA Mix]` Upgrade to DA Depth:** Vector spaces, subspaces, linear dependence and independence, projection matrix, orthogonal matrix, idempotent matrix, partition matrix and properties, quadratic forms, **Singular Value Decomposition (SVD)**.

#### Portion 1B: Probability & Statistics `[CS + DA Depth]`
- **Core CS Base:** Sample space, events, axiomatic probability, conditional probability, independent & mutually exclusive events, Bayes' theorem, discrete/continuous random variables, PMF, PDF, CDF, expectation, variance, Uniform, Binomial, Poisson, Normal, Exponential distributions.
- **`[+DA Mix]` Upgrade to DA Depth:** Marginal & joint probability, conditional expectation and variance, mean/median/mode, standard deviation, covariance and correlation, Bernoulli, Standard Normal, $t$-distribution, $\chi^2$-distribution, **Central Limit Theorem (CLT)**, **confidence intervals**, **hypothesis testing ($z$-test, $t$-test, $\chi^2$-test)**.

#### Portion 1C: Calculus & Optimization `[CS + DA Depth]`
- **Core CS Base:** Single-variable functions, limits, continuity, differentiability, Mean Value Theorems, local maxima and minima, Taylor and Maclaurin series, definite and indefinite integrals.
- **`[+DA Mix]` Upgrade to DA Depth:** Derivatives of vector functions, **gradient, divergence, curl**, multivariable chain rule, **convex functions**, unconstrained optimization (**gradient descent**), constrained optimization fundamentals.

#### Portion 1D: Discrete Mathematics `[CS Core + DA Logic Overlap]`
- **Shared with DA (AI Unit):** **Propositional and First-Order (Predicate) Logic** (truth tables, equivalences, quantifiers, normal forms, valid arguments).
- **CS Only:** Set theory, relations (equivalence, partial orders, lattices), functions, groups, monoids, combinatorics (counting, pigeonhole, inclusion-exclusion, generating functions, recurrence relations), graph theory (connectivity, trees, planar graphs, graph coloring, Eulerian/Hamiltonian circuits, matching, bipartite graphs).

---

### Block 2: Programming, DSA, Algorithms & DBMS (CS + DA Depth)

#### Portion 2A: Programming & Data Structures `[C for CS + Python Dual Practice]`
- **CS Only (Language & Memory):** **Programming in C** — data types, operators, precedence, recursion tracing, parameter passing, scope/storage classes, **pointers & pointer arithmetic**, structures, unions, `malloc`/`calloc`/`realloc`/`free`.
- **Shared Core DS (Practice in BOTH C and Python):** Arrays, Stacks, Queues (simple, circular, deque, priority), Linked Lists (singly, doubly, circular), Trees, Binary Search Trees (BST), Binary Heaps (min/max, heapify, heapsort), Hashing (chaining, linear/quadratic probing, double hashing).
- **CS Only Structures:** **AVL trees** (rotations, balance factor), sparse matrices.
- **`[+DA Mix]` Python Constructs:** Python control flow, functions, recursion, `list`, `tuple`, `dict`, `set` internals and time complexities.

#### Portion 2B: Algorithms `[Full CS Depth — Automatically Covers All DA Algorithms]`
- **Shared with DA:** Searching (linear, binary), Sorting (selection, bubble, insertion, Mergesort, Quicksort), Graph traversals (BFS, DFS), Shortest path algorithms.
- **CS Only Depth:** Asymptotic analysis ($O, \Omega, \Theta, o, \omega$), recurrence relations & Master Theorem, Greedy algorithms (Fractional Knapsack, Huffman coding, Activity Selection, Kruskal's & Prim's MST with Disjoint Set), Dynamic Programming (Matrix Chain Multiplication, LCS, 0/1 Knapsack, Bellman-Ford, Floyd-Warshall, OBST), Topological sort, Kosaraju/Tarjan SCC, P/NP/NP-Complete/NP-Hard reductions.

#### Portion 2C: Databases (DBMS) & Data Warehousing `[CS + DA Depth]`
- **Shared Core:** ER diagrams & schema reduction, Relational Algebra, Tuple Relational Calculus, SQL (joins, nested/correlated subqueries, `GROUP BY`, `HAVING`, aggregates, views, triggers), Functional Dependencies, attribute closure, candidate keys, Normal Forms (**1NF, 2NF, 3NF, BCNF**), **B & B+ tree indexing**.
- **CS Only:** Domain Relational Calculus, lossless-join & dependency-preserving decomposition, Transaction states, ACID, conflict & view serializability, precedence graphs, recoverability, **Two-Phase Locking (2PL)**, Wait-Die/Wound-Wait, timestamp-ordering, primary/secondary/clustering indexes.
- **`[+DA Mix]` Upgrade to DA Depth:** Data types and preprocessing (**normalization, discretization, sampling, compression**), Data Warehouse modeling (**Star schema, Snowflake schema**, concept hierarchies, measures, **OLAP operations**).

---

### Block 3: Pure Computer Science Systems & Architecture (`[CS Only]`)
None of these 6 subjects appear in GATE DA, but all are required to finish GATE CS:

1. **Portion 3A — Digital Logic:**
   - Boolean algebra, K-maps (up to 5 variables), Quine-McCluskey minimization.
   - Combinational circuits (MUX, DEMUX, decoders, encoders, adders, comparators) and Sequential circuits (SR/JK/D/T flip-flops, setup/hold times, shift registers, synchronous/asynchronous counters, Mealy & Moore FSMs).
   - Number representations (2's complement, **IEEE 754 single/double precision**).
2. **Portion 3B — Computer Organization & Architecture (COA):**
   - Instruction formats, addressing modes, ALU & datapath, hardwired vs. microprogrammed control.
   - Instruction pipelining, hazards (structural, data, control), forwarding, branch prediction, speedup/CPI.
   - Cache mapping (direct, associative, set-associative), write policies, replacement (LRU, FIFO, Optimal), EMAT, SRAM/DRAM, virtual memory & TLB, I/O & DMA modes.
3. **Portion 3C — Operating Systems (OS):**
   - Processes, PCB, user/kernel threads, IPC, CPU scheduling (FCFS, SJF, SRTF, RR, Priority, MLQ/MLFQ).
   - Critical section, Peterson's algorithm, hardware locks, semaphores, mutex, Producer-Consumer / Reader-Writer / Dining Philosophers.
   - Deadlocks (RAG, Banker's algorithm), Paging, multi-level paging, segmentation, demand paging, page replacement, Belady's anomaly, thrashing, disk scheduling (FCFS, SSTF, SCAN, C-SCAN, LOOK).
4. **Portion 3D — Theory of Computation (TOC):**
   - DFA, NFA, $\epsilon$-NFA, DFA minimization (Myhill-Nerode), regular expressions, Pumping Lemma (regular & CFL).
   - CFG, parse trees, ambiguity, CNF, Pushdown Automata (DPDA, NPDA), Chomsky Hierarchy.
   - Turing Machines, recursive & recursively enumerable languages, Halting problem, Post Correspondence Problem (PCP), Rice's theorem, reducibility.
5. **Portion 3E — Compiler Design:**
   - Lexical analysis (tokens, patterns, lexemes), Top-down parsing (LL(1), First & Follow sets), Bottom-up parsing (LR(0), SLR(1), LALR(1), canonical LR(1), conflict resolution).
   - Syntax-Directed Translation (synthesized/inherited attributes, S-attributed & L-attributed), Three-address code (quadruples, triples), runtime stack/heap allocation, basic blocks & code optimization.
6. **Portion 3F — Computer Networks (CN):**
   - OSI & TCP/IP stack, packet vs. circuit switching, framing, Hamming code, CRC, Checksum, Stop-and-Wait, Go-Back-N, Selective Repeat, ALOHA/CSMA-CD/CA, IEEE 802.3 Ethernet.
   - IPv4 subnetting, supernetting, CIDR, fragmentation, IPv6, ICMP, ARP, DHCP, NAT, Distance Vector (Bellman-Ford/RIP) & Link State (Dijkstra/OSPF), BGP.
   - TCP 3-way handshake, sliding window, congestion control (AIMD, slow start, fast retransmit/recovery), UDP, DNS/SMTP/POP3/HTTP/HTTPS, basic crypto (DES, AES, RSA, SSL/TLS).

---

### Block 4: General Aptitude `[Common to Both CS & DA — 15 Marks]`
- **Verbal Aptitude:** Grammar, vocabulary, reading comprehension, narrative sequencing.
- **Quantitative Aptitude:** Ratios, percentages, data interpretation, numerical computation, geometry.
- **Analytical & Spatial Aptitude:** Deduction, induction, sequences, analogies, 2D/3D shape transformations, paper folding/rotation.

---

## Phase 2: Remaining GATE DA Portions (After Completing Phase 1!)

Once Phase 1 is finished, **75%–85% of GATE DA (Math, Python DSA, DBMS/Warehousing, AI Logic, General Aptitude) is already done**. You ONLY need to cover these **2 remaining units** to complete 100% of GATE DA:

### Remaining Unit 1: Machine Learning (`[DA Only]`)
- **Supervised Learning:**
  - Simple linear regression, multiple linear regression, ridge regression.
  - Logistic regression, k-nearest neighbour (k-NN), Naive Bayes classifier, Linear Discriminant Analysis (LDA).
  - Support Vector Machine (SVM), Decision Trees.
  - Model evaluation & generalization: Bias-variance trade-off, cross-validation (leave-one-out, k-folds).
  - Neural basics: Multi-Layer Perceptron (MLP), feed-forward neural network.
- **Unsupervised Learning:**
  - Clustering: k-means, k-medoid, hierarchical clustering (top-down, bottom-up, single-linkage, multiple-linkage).
  - Dimensionality reduction: Principal Component Analysis (PCA).

### Remaining Unit 2: Artificial Intelligence (`[DA Only]`)
- **Search Algorithms:**
  - Uninformed search (BFS, DFS, uniform-cost, iterative deepening).
  - Informed / Heuristic search (Greedy Best-First, A\* search, admissible/consistent heuristics).
  - Adversarial search (Minimax, Alpha-Beta pruning).
- **Reasoning Under Uncertainty:**
  - Conditional independence representation (Bayesian networks basics).
  - Exact inference through variable elimination.
  - Approximate inference through sampling.
*(Note: Propositional & Predicate/First-Order Logic in the AI section was already completed inside Discrete Mathematics in Phase 1, Portion 1D!)*

---

## Smart Execution Strategy: Daily 1-Hour Math + Block 2 First, Then Block 3

Do **NOT** finish all of Block 2 & 3 before touching Math. Instead, run a **hybrid parallel split**:

### 1. Why "1 Hour Daily Maths" in Parallel Beats Postponing Math
- **High Combined Weightage:** Math is **13–15 marks in GATE CS** and **~35–40 marks in GATE DA**.
- **Prerequisite Effect:** Discrete Math (logic, induction, graphs, combinatorics) directly supports **Algorithms, TOC, and COA**; Linear Algebra + Calculus + Probability directly power **Machine Learning** (PCA, SVM, Ridge, Gradient Descent).
- **Habit Over Cramming:** 1 hour daily prevents math fatigue and builds calculation speed steadily across semesters.

### 2. Ideal Daily Time Split (~2 to 2.5 Hours/Day During College)
- **Slot 1 (45–60 mins daily — Morning or First Slot): Block 1 (Math)**
  - Sequence: **Discrete Math (Logic -> Sets/Relations -> Graphs/Combinatorics)** $\rightarrow$ **Linear Algebra** $\rightarrow$ **Probability & Statistics** $\rightarrow$ **Calculus & Optimization**.
- **Slot 2 (60–90 mins daily): Core Technical (Block 2 First, Then Block 3)**
  - **First (Block 2 — High ROI & Sem 4 Alignment):** Programming & DSA (C + Python) $\rightarrow$ Algorithms $\rightarrow$ DBMS + Warehousing/OLAP.
  - **Next (Block 3 — Exact Dependency Order):**
    1. **Digital Logic** $\rightarrow$ **Computer Organization & Architecture (COA)** *(COA builds directly on Digital Logic)*
    2. **Operating Systems (OS)** *(connects naturally after COA & DBMS)*
    3. **Theory of Computation (TOC)** $\rightarrow$ **Compiler Design** *(Compilers depend directly on TOC)*
    4. **Computer Networks (CN)**
- **Slot 3 (Weekend / 15 mins daily): General Aptitude** (easy 15/15 scoring habit via PYQs).

---

## Smart Execution Note (For Your Semester 4–8 Plan)
- Your **NPTEL AI Domain** courses (*AI: Search Methods* in Sem 4 + *Introduction to Machine Learning* in Sem 5) naturally cover **100% of Phase 2's Remaining DA Units**!
- Meanwhile, focusing your GATE prep time on **Phase 1 (CS + DA Math/Python/SQL Upgrades)** sets you up to sit confidently for **both GATE CS and GATE DA** in February 2028 (3rd Year) and February 2029 (4th Year).
