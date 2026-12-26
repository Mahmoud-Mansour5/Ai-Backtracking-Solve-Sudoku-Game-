# Sudoku with a CSP backtracking solver

A desktop Sudoku game in PyQt5: it generates a puzzle, solves it with constraint-satisfaction
backtracking, and plays against you in a 9×9 grid with a timer and difficulty levels.

![Sudoku](preview-sudoku.png)

## What it does

- **Puzzle generation** — a full grid is built, then cells are removed according to the chosen
  difficulty (45 removed by default).
- **Solver** — every cell keeps a domain of 1-9; the solver assigns values and backtracks when a
  domain empties, the classic CSP formulation of Sudoku.
- **Play** — editable cells with validation, a timer, and a check against the stored solution.
- **Interface** — Qt widgets: grid of line edits, buttons for new game / solve / check.

## Run it

```bash
pip install PyQt5
python test.py
```

## Files

```
test.py   the whole application: UI, generator, CSP solver
```
