# Learning NumPy

This course teaches NumPy arrays through explained examples and practice. It assumes you can run basic Python code, use variables, and understand lists. If those are new, start with the [Python course](../python/README.md).

## Follow the lessons in order

1. [Array foundations](notebooks/01-array-foundations.ipynb) — create arrays; inspect `dtype`, `ndim`, and `shape`; index, slice, and copy data.
2. [Array math and shapes](notebooks/02-array-math-and-shapes.ipynb) — vectorized arithmetic, broadcasting, Boolean masks, matrix multiplication, reductions, and stacking.
3. [Random sampling](notebooks/03-random-sampling.ipynb) — random generators, reproducible results, distributions, shuffling, and sampling.

Read the [NumPy learning guide](docs/learning-guide.md) when you want a compact explanation of the main ideas. The earlier practice notebooks are preserved in [archive](archive/README.md); use the numbered notebooks as the course.

## Install and open the notebooks

Use the Python environment setup in the Hub's [Beginner's Guide](../docs/BEGINNER_GUIDE.md#2-set-up-python-courses). Activate that environment, then install the packages for this course:

```bash
python -m pip install numpy jupyter
```

Start Jupyter from the repository root with `jupyter notebook`, then open the NumPy notebook folder. Run each notebook from top to bottom. If you restart the kernel, earlier variables are cleared and earlier cells need to be run again.

## Study and practice

Before an operation, predict the result's shape. After it runs, inspect `.shape` and `.dtype`. Try changing the input shape or values to see why an operation works. When a slice is changed, check whether it shares data with the original array; use `.copy()` when you need independent data.

The course examples use small arrays and reproducible random generators. The optional script in `examples/` is for extra practice.
