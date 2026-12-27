# Daily Logic Building Practice

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1NmQKcVnWx-vfKxFUVjyTTIHbSJHz5sQC)
![Language](https://img.shields.io/badge/Language-Python-2B5B84?style=flat-square)
![Cadence](https://img.shields.io/badge/Practice-Daily-333333?style=flat-square)
![Source](https://img.shields.io/badge/Source-Code%20with%20Nischal-4A4A4A?style=flat-square)

## Overview

This repository serves as a structured daily log of algorithmic and logic-building exercises sourced from **Code with Nischal**. All solutions, dry runs, and implementation notes are documented in a Google Colab notebook (`Logic Building.ipynb`) with the objective of strengthening foundational problem-solving skills and analytical rigor.

---

## Objectives

- Develop systematic problem decomposition and algorithmic thinking through daily practice.
- Strengthen core programming fundamentals, including control flow, iteration, recursion, and data manipulation.
- Document edge cases, complexity considerations, and alternative approaches for ongoing revision.
- Maintain clean, readable, and reproducible code implementations.

---

## Repository Structure

```text
.
├── Logic Building.ipynb    # Primary Colab notebook containing daily solutions and notes
└── README.md               # Repository documentation and progress log
```

---

## Progress Log

| Day | Date | Phase | Level | Question Number | Topic | Problem | Status | Key Takeaway |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 01 | 2026-12-22 | 1 | 1 | 1 | Simple Conditions | Positive, Negative, or Zero | Completed | Applied standard `if-elif-else` branching to classify sign and handle zero explicitly |
| 01 | 2026-12-22 | 1 | 1 | 2 | Simple Conditions | Even or Odd | Completed | Implemented modulo (`% 2`) alongside bitwise masking (`n & 1`) with short-circuit evaluation |
| 01 | 2026-12-22 | 1 | 1 | 3 | Simple Conditions | Divisibility by 5 | Completed | Compared modulo (`% 5`), repeated subtraction, and base-4 2-bit bitwise chunking (`n & 3`, `n >>= 2`) |
| 01 | 2026-12-22 | 1 | 1 | 4 | Simple Conditions | Divisibility by Both 3 and 5 | Completed | Reduced compound checks to a single LCM check (`n % 15 == 0`) in O(1) time and space since 3 and 5 are coprime |
| 01 | 2026-12-22 | 1 | 1 | 5 | Simple Conditions | Leap Year Check | Completed | Combined Gregorian divisibility rules (`% 4`, `% 100`, `% 400`) using short-circuit evaluation |
| 01 | 2026-12-22 | 1 | 1 | 6 | Simple Conditions | Larger of Two Numbers | Completed | Implemented ternary comparison and an `abs()`-based mathematical formula, both running in O(1) time and space |
| 01 | 2026-12-22 | 1 | 1 | 7 | Simple Conditions | Largest of Three Numbers | Completed | Compared nested ternary expressions against a two-step `abs()` mathematical formula in O(1) time and space |
| 01 | 2026-12-22 | 1 | 1 | 8 | Simple Conditions | Temperature Range Classification | Completed | Used chained range conditions (`15 <= temp <= 30`) to classify inputs into Cold, Warm, and Hot |
| 01 | 2026-12-22 | 1 | 1 | 9 | Simple Conditions | Vowel or Consonant Check | Completed | Implemented character classification to distinguish vowels from consonants |
| 01 | 2026-12-22 | 1 | 1 | 10 | Simple Conditions | Character Type Classification | Completed | Categorized characters into uppercase, lowercase, digit, or special character |
| 02 | 2026-12-23 | 1 | 2 | 1 | Nested If & Multiple Conditions | Valid Triangle Check | Completed | Applied the Triangle Inequality Theorem and optimized to a single check (`a + b + c > 2 * max(a, b, c)`) with positive-side validation |
| 02 | 2026-12-23 | 1 | 2 | 2 | Nested If & Multiple Conditions | Triangle Type Classification | Completed | Combined validity guards with chained equality checks to classify Equilateral, Isosceles, and Scalene triangles |
| 02 | 2026-12-23 | 1 | 2 | 3 | Nested If & Multiple Conditions | Marks to Grade Mapping | Completed | Compared `if-elif-else` range checks against an O(1) string lookup table (`"FFFFFFDCBAA"[int(marks) // 10]`) |
| 02 | 2026-12-23 | 1 | 2 | 4 | Nested If & Multiple Conditions | Multiple of Another Number | Completed | Checked bidirectional divisibility (`a % b == 0 or b % a == 0`) with explicit zero guards to prevent `ZeroDivisionError` |
| 02 | 2026-12-23 | 1 | 2 | 5 | Nested If & Multiple Conditions | Time of Day Greeting | Completed | Mapped 24-hour inputs (0–23) to greetings using ordered threshold checks and range validation |
| 02 | 2026-12-23 | 1 | 2 | 6 | Nested If & Multiple Conditions | Voting Eligibility | Completed | Validated non-negative age inputs before evaluating the 18+ eligibility threshold |
| 02 | 2026-12-23 | 1 | 2 | 7 | Nested If & Multiple Conditions | Even/Odd Pair Check | Completed | Used nested ternary conditions to classify two integers as both even, both odd, or mixed |
| 02 | 2026-12-23 | 1 | 2 | 8 | Nested If & Multiple Conditions | Alphabet Half Check (`a`–`m` / `n`–`z`) | Completed | Enforced single-character validation and manual ASCII case conversion (`ord(ch) + 32`) before range checks |
| 02 | 2026-12-23 | 1 | 2 | 9 | Nested If & Multiple Conditions | Day Name Lookup | Completed | Replaced multi-branch conditionals with an immutable tuple lookup indexed via `day - 1` |
| 02 | 2026-12-23 | 1 | 2 | 10 | Nested If & Multiple Conditions | Days in a Month | Completed | Mapped month numbers (1–12) to their respective day counts (ignoring leap years) |
| 03 | 2026-12-25 | 1 | 3 | 1 | Math and Number Logic | Distinct Digits in a 3-Digit Number | Completed | Used nested digit-extraction loops (`% 10`, `//= 10`) with `abs()` and 3-digit range validation to verify uniqueness in O(1) extra space |
| 03 | 2026-12-25 | 1 | 3 | 2 | Math and Number Logic | Middle Digit Comparison | Completed | Extracted hundreds, tens, and units digits via floor division and modulo, then classified the middle digit using chained ternary conditions |
| 03 | 2026-12-25 | 1 | 3 | 3 | Math and Number Logic | First and Last Digit Equality (4-Digit) | Completed | Isolated the first (`n // 1000`) and last (`n % 10`) digits after validating the 4-digit range |
| 03 | 2026-12-25 | 1 | 3 | 4 | Math and Number Logic | Digit Count Classification | Completed | Counted digits with a `while n > 0` loop and added an explicit `n == 0` guard so zero is correctly classified as single-digit |
| 03 | 2026-12-25 | 1 | 3 | 5 | Math and Number Logic | Multiple of 7 or Ends with 7 | Completed | Combined divisibility (`n % 7 == 0`) with last-digit extraction (`n % 10 == 7`) in O(1) time |
| 03 | 2026-12-25 | 1 | 3 | 6 | Math and Number Logic | Coordinate Quadrant Determination | Completed | Handled origin and axis edge cases (`x == 0` or `y == 0`) first before branching on coordinate signs for Quadrants I–IV |
| 03 | 2026-12-25 | 1 | 3 | 7 | Math and Number Logic | Currency Note Divisibility (2000, 500, 100) | Completed | Applied sequential divisibility checks across 2000, 500, and 100 currency denominations |
| 03 | 2026-12-25 | 1 | 3 | 8 | Math and Number Logic | Three-Digit Range Check (`[100, 999]`) | Completed | Compared direct chained bounds (`100 <= n <= 999`) against a digit-counting loop (`count == 3`) |
| 03 | 2026-12-25 | 1 | 3 | 9 | Math and Number Logic | Third Angle of a Triangle | Completed | Computed the remaining interior angle using the triangle angle-sum property (`180 - (a + b)`) |
| 03 | 2026-12-25 | 1 | 3 | 10 | Math and Number Logic | Perfect Square Check (No `sqrt`) | Completed | Verified whether an integer is a perfect square without using the built-in square root function |
| 04 | 2026-12-26 | 1 | 1–3 | All (1–30) | Revision & Consolidation | Comprehensive Review of Phase 1 (Levels 1–3) | Completed | Reviewed conditional branching, nested logic, edge-case handling, and mathematical/bitwise optimizations across all 30 problems |
| 05 | 2026-12-27 | 1 | 3 | Bonus | Math and Number Logic | Reverse a Number (No String Conversion) | Completed | Reversed integers mathematically in a `while n > 0` loop using `rev = rev * 10 + n % 10` and `n //= 10` |
| 05 | 2026-12-27 | 1 | 4 | 1 | Logic Operators & Compound Statements | Character Type Check (Letter, Digit, or Neither) | Completed | Enforced single-character input validation and classified characters using compound ASCII range comparisons |
| 05 | 2026-12-27 | 1 | 4 | 2 | Logic Operators & Compound Statements | FizzBuzz Classification | Completed | Ordered the compound divisibility check (`% 3 == 0 and % 5 == 0`) first in a chained ternary expression |
| 05 | 2026-12-27 | 1 | 4 | 3 | Logic Operators & Compound Statements | Median of Three Numbers | Completed | Compared compound range conditionals against an O(1) arithmetic formula (`a + b + c - min - max`) |
| 05 | 2026-12-27 | 1 | 4 | 4 | Logic Operators & Compound Statements | 24-Hour Time to AM/PM | Completed | Validated hour (`0–23`) and minute (`0–59`) bounds before branching on `hours < 12` |
| 05 | 2026-12-27 | 1 | 4 | 5 | Logic Operators & Compound Statements | Tax Eligibility Check | Completed | Evaluated dual threshold conditions (`age > 18 and income > 500000`) with a concise ternary expression |
| 05 | 2026-12-27 | 1 | 4 | 6 | Logic Operators & Compound Statements | Positive Pair with Sum Less Than 100 | Completed | Combined positivity checks and sum constraints using compound logical `and` operators |
| 05 | 2026-12-27 | 1 | 4 | 7 | Logic Operators & Compound Statements | Single Digit to Word | Completed | Validated `0–9` range and mapped digits to words via an O(1) immutable tuple lookup |
| 05 | 2026-12-27 | 1 | 4 | 8 | Logic Operators & Compound Statements | Weekday or Weekend Check | Completed | Validated day numbers (`1–7`) and used a chained range check (`1 <= day <= 5`) to separate weekdays from weekends |
| 05 | 2026-12-27 | 1 | 4 | 9 | Logic Operators & Compound Statements | Slab-Based Electricity Bill Calculator | Completed | Implemented progressive tiered pricing across unit slabs with negative-input validation and formatted currency output |
| 05 | 2026-12-27 | 1 | 4 | 10 | Logic Operators & Compound Statements | Password Strength Validation | Completed | Built basic validation with `any()`, strong validation with early short-circuiting, and a 4-bit bitmask (`|=`, `mask == 15`) to pack boolean flags into a single integer |

**Status Indicators:** `Completed` | `In Progress` | `Needs Review`

---

## Execution

### Google Colab (Recommended)

Select the **Open in Colab** badge at the top of this document to inspect and execute `Logic Building.ipynb` directly in a hosted environment without local configuration.

### Local Environment

1. Clone the repository:
   ```bash
   git clone [https://github.com/](https://github.com/)<your-username>/<your-repo-name>.git
   cd <your-repo-name>
   ```

2. Open the notebook in Jupyter or Visual Studio Code:
   ```bash
   jupyter notebook "Logic Building.ipynb"
   ```

---

## Problem-Solving Methodology

1. **Specification Analysis:** Review problem statements, input constraints, and expected outputs.
2. **Algorithmic Design:** Formulate step-by-step logic and perform manual dry runs on representative test cases prior to implementation.
3. **Implementation & Testing:** Write modular Python solutions in Colab and validate against boundary and edge cases.
4. **Refinement:** Record key patterns, time/space complexity observations, and potential optimizations.

---
