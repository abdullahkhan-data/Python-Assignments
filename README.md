# Python Assignments

Course work for a third-semester university Python programming course: file handling, string processing and operator overloading.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)

## Overview

This repository contains three graded assignments from an introductory Python course (Fall 2021). Each folder includes the assignment brief (PDF) and my solution. Topics progress from reading text files, to counting substrings in DNA sequences and parsing a protein structure file, to building a vector class with Python's special methods.

## What's inside

| Assignment | Topics | Files |
|------------|--------|-------|
| Assignment 1 | Opening and reading files; counting duplicate lines with a dictionary | [Brief](Assignment%201/a01.pdf) · [Task 1](Assignment%201/u2020024%20a1%20t1.py) · [Task 2](Assignment%201/u2020024%20a1%20t2.py) |
| Assignment 2 | Counting n-length substrings in a DNA sequence; extracting atom data from a PDB file with `**kwargs` | [Brief](Assignment%202/a02%201.pdf) · [Solution](Assignment%202/u2020024_a02.py) · [Sample data (1BTA.pdb)](Assignment%202/1bta.pdb) |
| Assignment 3 | Operator overloading: `MyVector` class with `__add__`, `__mul__`, `__getitem__`, `__setitem__`, `__abs__`, `__bool__`, `__lshift__` and more | [Brief](Assignment%203/a03_OpOverload.pdf) · [Starter/tests](Assignment%203/a03_OpOverload.py) · [Solution](Assignment%203/u2020024_a03.py) |

## Tech stack

- Python 3 (standard library only)

## How to run

Run scripts from inside their assignment folder so relative file paths resolve:

```bash
cd "Assignment 2"
python u2020024_a02.py
```

Assignment 1 scripts expect an `input.txt` / `Input.txt` file in the working directory, which is not included.

## Project structure

```
.
├── Assignment 1/   # file handling
├── Assignment 2/   # DNA substrings, PDB parsing
└── Assignment 3/   # operator overloading (MyVector)
```

---

Built by [Abdullah Khan](https://abdullahkhan-data.github.io) · [LinkedIn](https://www.linkedin.com/in/ak901d)
