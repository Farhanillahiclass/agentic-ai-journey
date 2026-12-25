# Week 02 — Control Flow & Problem Solving

**Program:** From Zero to Agentic AI — One-Year Diploma  
**Stage:** 01 — Programming Foundations  
**Week:** 02  
**Level:** Beginner  
**Learning status:** In progress

## Week Overview

Week 02 builds on the Python fundamentals from Week 01. It introduces decision-making in Python and a basic workflow for working with the command line, Git, and GitHub.

This README and the class notebook are based on the Week 02 material already present in this repository. The original class topics and the 20 weekly-task questions are preserved.

## Classes

### Class 03 — Control Flow & Problem Solving

Topics recorded in the class notebook:

- Conditions and Boolean results: `True` and `False`.
- Making a decision with `if`.
- Choosing between two paths with `if ... else`.
- Checking multiple conditions with `if ... elif ... else`.
- Logical operators: `and`, `or`, and `not`.
- Planning a solution with pseudocode.
- Representing decisions with flowcharts.
- Tracing a program manually with a dry run.
- Applying decisions to examples such as even/odd checks, grades, and a shop discount.

### Class 04 — Command Line & Git Basics

Topics recorded in the class notebook:

- Terminal navigation: `pwd`, `ls`, `mkdir`, `cd`, and `clear`.
- Initialising a Git repository with `git init`.
- Checking changes with `git status`.
- Staging changes with `git add`.
- Recording a snapshot with `git commit`.
- Reviewing history with `git log --oneline`.
- Connecting a remote repository and pushing to GitHub.
- Writing a README using Markdown headings, lists, bold text, links, and inline code.

**Important distinction:** Git Bash commands are terminal commands. They are not Python statements and should not be run in a Python code cell.

## Learning Files

| File | Purpose | Status |
|---|---|---|
| [`README.md`](./README.md) | Week overview, topics, file inventory, and progress | Updated |
| [`Class-Notes.ipynb`](./Class-Notes.ipynb) | Class 03 and Class 04 notes, examples, and added explanations | Updated |
| [`Weekly-Task.ipynb`](./Weekly-Task.ipynb) | Original set of 20 practice problems | Available |
| `Class-Notes.pdf` | PDF version of class notes | Empty 0-byte placeholder; not a usable PDF |

## Notebook Review — Findings and Clarifications

The existing class notebook contains 14 cells: 8 Markdown cells and 6 code cells. It includes five live Python examples for Class 03 and notes for Class 04.

The notebook has been expanded with additional beginner-friendly explanations while preserving the original lesson material.

### Points to review while practising

1. **Temperature category mismatch:** the task description says Cold below 15°C, Pleasant from 15–30°C, and Hot above 30°C. The existing example code uses additional Warm and Extremely Hot ranges. These are not the same rule. Follow the exact range stated by your instructor; the original example is retained as a class example and the mismatch is documented.
2. **Grade boundaries:** the grade example checks ranges from 0 to 100. Test boundary values such as 39, 40, 59, 60, 69, 70, 79, 80, 100, and values outside the valid range.
3. **Triangle classification:** equal-side comparisons classify side patterns, but a complete solution should first verify that all sides are positive and satisfy the triangle inequality.
4. **Ticket age input:** the original code should be tested with a negative age because its final `else` branch otherwise treats any remaining value as the oldest age group.
5. **Dry-run discipline:** compare the expected result with the actual result. Saved notebook output is only an example from a previous run; it does not prove every possible input works.
6. **Git workflow:** `git add .` stages all changes in the current repository. Check `git status` first so unrelated files are not accidentally included.

These are review observations, not changes to the original weekly-task requirements.

## Weekly Task — 20 Problems

The existing `Weekly-Task.ipynb` contains 20 exercises:

1. Even or Odd
2. Can Vote
3. Absolute Value
4. Exactly Three Digits
5. Larger of Two Numbers
6. Profit or Loss
7. Temperature Category
8. Grade Calculator
9. Greeting by Hour
10. Ticket Price by Age
11. Triangle Classification
12. Vowel or Consonant
13. FizzBuzz
14. Triangle Validity
15. Username and Password
16. Number Between 1 and 100
17. Problem Solving (Plan → Code → Dry Run)
18. Electricity Bill
19. Parking Fee
20. Quadrant or Axis

The weekly task asks learners to solve all 20 problems and run the notebook cells so outputs are visible.

**Task status:** The task file is available. Completion and submission have not been confirmed, so this README does not mark it as submitted.

## Progress Tracker

| Activity | Status |
|---|---|
| Class 03 — Control Flow & Problem Solving | Recorded in notebook |
| Class 04 — Command Line & Git Basics | Recorded in notebook |
| Class notes notebook review | Complete |
| Additional explanations in notebook | Added |
| Weekly task — 20 problems | Available; completion not confirmed |
| Task submission | Not confirmed |
| Class notes PDF | Needs generation |

## How to Study This Week

1. Read the Markdown explanation before running a code cell.
2. Predict which branch should execute.
3. Write down the condition and its Boolean result.
4. Run the cell and compare the output with your prediction.
5. Test boundary values, not only the example input.
6. For each problem, write a short plan before writing Python code.
7. Draw a flowchart for problems with several decision paths.
8. Use a dry-run table to track variable values line by line.
9. Practise Git commands in a safe practice folder and check `git status` before staging.
10. Keep the weekly task separate from the class-notes notebook.

---

**Next step:** Finish and verify the 20 weekly exercises, then record the actual submission status.
