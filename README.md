# Sudoku Solver 

This project implements a Sudoku Solver using the backtracking algorithm in Java. The program takes an unsolved 9x9 Sudoku grid and fills in the missing values while satisfying all Sudoku constraints.

##  Features

* Solves any valid 9x9 Sudoku puzzle
* Uses backtracking algorithm
* Validates row, column, and 3x3 subgrid constraints
* Displays completed Sudoku grid

## Tech Stack

* Java (Core Java)
* IntelliJ IDEA

##  How It Works

The algorithm:

1. Finds an empty cell
2. Tries numbers from 1 to 9
3. Checks if placement is valid
4. Recursively solves the rest of the board
5. Backtracks if a conflict occurs

