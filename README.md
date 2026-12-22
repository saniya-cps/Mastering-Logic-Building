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
