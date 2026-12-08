# Week 1 Exact Day-by-Day Timetable & Topic Checklist

> **Daily Time Commitment:** **2 Hours 30 Minutes** (Mon–Sat) + **1 Hour** Revision & PYQs (Sun)
> - **Slot 1 (60 mins):** Discrete Mathematics *(MIT 6.042J Ch. 1 & 3 + YouTube + GATE Overflow Vol 1)*
> - **Slot 2A (60 mins):** C Programming *(Reema Thareja Hardcopy + YouTube + GATE Overflow Vol 2)*
> - **Slot 2B (30 mins):** Python Basics *(Reema Thareja Python Hardcopy + Hands-on Coding)*

---

## Week 1 Day-by-Day Execution Timetable (Day 1 to Day 7)

### Day 1 (Monday)
- **Slot 1 (60m) — Discrete Math:**
  - What is a proposition? Propositional variables & basic connectives: Negation ($\neg$), AND ($\land$), OR ($\lor$), XOR ($\oplus$).
  - Practice constructing Truth Tables for 2 and 3 variables.
- **Slot 2A (60m) — C Programming *(Reema Thareja)*:**
  - Compilation flow (Source $\rightarrow$ Preprocessor $\rightarrow$ Compiler $\rightarrow$ Assembler $\rightarrow$ Linker).
  - Basic C data types (`char`, `int`, `short`, `long`, `float`, `double`), `signed` vs `unsigned`, `sizeof()`.
- **Slot 2B (30m) — Python *(Reema Thareja)*:**
  - Setup Python interpreter / VS Code; variables & dynamic typing (`type()`, `id()`).
  - Numeric operations (`/`, `//` integer division, `%`, `**`), `input()` and `print()` formatting (`f-strings`).

---

### Day 2 (Tuesday)
- **Slot 1 (60m) — Discrete Math:**
  - Conditional ($\rightarrow$: *If $p$, then $q$*) and Biconditional ($\leftrightarrow$) truth tables.
  - Converse, Inverse, and Contrapositive (crucial GATE favorite!).
  - Tautology, Contradiction, and Contingency.
- **Slot 2A (60m) — C Programming *(Reema Thareja)*:**
  - Integer promotion & implicit vs. explicit type casting.
  - Arithmetic, Relational, and Logical operators; **Short-circuit evaluation** in `&&` and `||` (write and trace 5 trick examples).
- **Slot 2B (30m) — Python *(Reema Thareja)*:**
  - Python Strings: Indexing (positive & negative), **Slicing** (`s[start:end:step]`, string reversal `s[::-1]`), immutability, common methods (`.split()`, `.join()`, `.strip()`).

---

### Day 3 (Wednesday)
- **Slot 1 (60m) — Discrete Math:**
  - Logical Equivalences ($\equiv$): De Morgan's Laws, Distributive Laws, Implication Law ($p \rightarrow q \equiv \neg p \lor q$), Absorption Laws.
  - Simplify 8–10 compound propositions algebraically without truth tables.
- **Slot 2A (60m) — C Programming *(Reema Thareja)*:**
  - **Operator Precedence & Associativity table** (Unary, Postfix `i++` vs Prefix `++i`, Assignment right-to-left).
  - Trace 10 tricky C precedence expressions on paper, then verify by compiling.
- **Slot 2B (30m) — Python *(Reema Thareja)*:**
  - Conditionals (`if / elif / else`), truthiness (`0`, `""`, `[]`, `None` are `False`), chained comparisons (`10 < x < 20`), `and`/`or`/`not`.

---

### Day 4 (Thursday)
- **Slot 1 (60m) — Discrete Math:**
  - **Normal Forms:** Conjunctive Normal Form (CNF), Disjunctive Normal Form (DNF), Minterms & Maxterms.
  - Functional completeness (why $\{\neg, \land\}$, $\{\neg, \lor\}$, `{NAND}`, `{NOR}` are complete).
- **Slot 2A (60m) — C Programming *(Reema Thareja)*:**
  - **Bitwise Operators:** `&`, `|`, `^` (XOR properties!), `~`, Left Shift (`<<`), Right Shift (`>>`).
  - Practice bit tricks: check even/odd, check power of 2, swap with XOR, count set bits.
- **Slot 2B (30m) — Python *(Reema Thareja)*:**
  - Loops: `for` with `range(start, stop, step)`, `enumerate()`, `zip()`, `while` loops, `break`, `continue`, and Python's `for ... else` syntax.

---

### Day 5 (Friday)
- **Slot 1 (60m) — Discrete Math:**
  - **Rules of Inference:** Modus Ponens, Modus Tollens, Hypothetical Syllogism, Disjunctive Syllogism, Resolution.
  - Testing validity of multi-line English arguments by converting to propositional logic.
- **Slot 2A (60m) — C Programming *(Reema Thareja)*:**
  - Control flow edge cases: Dangling `else` rule, `switch-case` fallthrough (missing `break`), `for(;;)` vs `while` vs `do-while`, comma operator `(a, b)` inside conditions.
- **Slot 2B (30m) — Python *(Reema Thareja)*:**
  - Functions in Python: `def`, positional vs. keyword arguments, default mutable argument trap (`def f(x=[])`), `*args`, `**kwargs`, returning multiple values (tuples).

---

### Day 6 (Saturday)
- **Slot 1 (60m) — Discrete Math *(PYQ Day)*:**
  - Open **`GATE_CS_2027_Vol1_Math_Aptitude.pdf`** -> Go to **Propositional Logic** chapter.
  - Solve 15–20 GATE CS Previous Year Questions without checking answers first; review every mistake.
- **Slot 2A (60m) — C Programming *(PYQ Day)*:**
  - Open **`GATE_CS_2027_Vol2_CoreCS_Part1.pdf`** -> Go to **Programming in C (Basics/Operators/Loops)** questions.
  - Trace 15 GATE output-prediction questions strictly on paper using dry-run boxes before compiling.
- **Slot 2B (30m) — Python *(Mini Coding Drill)*:**
  - Write 4 small clean Python functions from scratch:
    1. Palindrome check using slicing
    2. Prime check & Fibonacci generator
    3. Binary bit-count / parity check
    4. Word frequency counter on a string (preview of `dict`).

---

### Day 7 (Sunday — 60 Mins Total: Review + Aptitude)
1. **30 mins — Weekly Error Log & Short Notes:**
   - Summarize all Logical Equivalences, Precedence traps, and Bitwise rules onto **2 A4 revision sheets**.
   - Re-solve only the questions you got wrong on Saturday.
2. **30 mins — General Aptitude (GA):**
   - Solve 10 GATE General Aptitude questions (Percentages/Ratios + Verbal Comprehension) from `GATE_CS_2027_Vol1_Math_Aptitude.pdf`.

---

## Quick Suggested Daily Clock Slots *(Adjust Around Your College Timings)*

| Scenario | Slot 1 (60m: Discrete Math) | Slot 2A (60m: C Programming) | Slot 2B (30m: Python Coding) |
| :--- | :--- | :--- | :--- |
| **Option A (Morning + Evening)** | **6:30 AM – 7:30 AM** *(Fresh brain for Math!)* | **6:30 PM – 7:30 PM** | **7:40 PM – 8:10 PM** |
| **Option B (All Evening)** | **6:00 PM – 7:00 PM** | **7:15 PM – 8:15 PM** | **9:00 PM – 9:30 PM** *(After dinner coding)* |

> **Golden Rule:** Never skip **Day 7 Revision**. Reviewing 15 mistakes on Sunday locks in 90% of what you studied all week!
