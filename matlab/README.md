# Learning MATLAB

This short course introduces MATLAB's workspace, arrays, matrix math, plots, conditions, loops, and functions. You can study it without taking the Python courses first.

## Follow the lessons in order

1. [MATLAB foundations](notebooks/01-matlab-foundations.ipynb) — values, workspace, vectors, matrices, dimensions, the colon operator, and indexing.
2. [Math, analysis, and plots](notebooks/02-matlab-math-and-plots.ipynb) — matrix versus element-wise operations, logical indexing, reductions, charts, loops, and functions.

Use the [MATLAB learning guide](docs/learning-guide.md) as a reference for syntax and common errors. The original notebook is preserved in [archive](archive/README.md); the numbered notebooks are the guided course.

## Open the lessons

The notebook code cells contain MATLAB code. Open the files in an environment that supports MATLAB notebooks, or copy the code examples into MATLAB scripts or the Live Editor and run them in order. MATLAB indexing starts at 1. A semicolon suppresses displayed output; while learning, remove it when you want to inspect an intermediate result.

## Practice routine

Read the explanation, predict the output, then run the example. Change one input and describe what changed. Check dimensions with `size` when an operation behaves unexpectedly. Pay attention to the difference between matrix operations (`*`, `/`, `^`) and element-wise operations (`.*`, `./`, `.^`).
