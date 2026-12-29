# Learning pandas

This course teaches table-shaped data work in pandas. It assumes basic Python: variables, lists, function calls, and simple conditions. If those are unfamiliar, start with the [Python course](../python/README.md). You do not need an external dataset for the main lessons; examples use small data created in the notebook.

## Follow the lessons in order

1. [Load and inspect data](notebooks/01-loading-and-inspecting.ipynb) — `read_csv`, `head`, `info`, `shape`, and column types.
2. [Series and DataFrames](notebooks/02-series-and-dataframes.ipynb) — table structure, labels, indexes, and selecting rows or columns.
3. [Filter data](notebooks/03-filtering-data.ipynb) — Boolean masks, `loc`, `isin`, and combined conditions.
4. [Update data](notebooks/04-updating-data.ipynb) — rename labels, assign values, transform columns, combine, and sort.
5. [Analyze and clean](notebooks/05-analysis-and-cleaning.ipynb) — summaries, `groupby`, missing values, and data types.

Read the [pandas learning guide](docs/learning-guide.md) for a quick explanation of common operations. Earlier notebooks are preserved in [archive](archive/README.md); the numbered notebooks are the guided path.

## Install and open the notebooks

Use the Python environment setup in the Hub's [Beginner's Guide](../docs/BEGINNER_GUIDE.md#2-set-up-python-courses). Activate that environment, then install pandas and Jupyter:

```bash
python -m pip install pandas jupyter
```

Run `jupyter notebook` from the repository root and open the `notebooks/` folder. Run cells from top to bottom. If you restart the kernel, run the setup cells again.

## Practice carefully

Inspect `df.head()`, `df.shape`, and `df.dtypes` before changing a table. After every filtering, update, or cleaning step, inspect the result and check how many rows remain. Keep raw data separate when working with a real dataset, and write down assumptions used to fill missing values or convert categories to numbers.

An optional large survey dataset is described in [data/README.md](data/README.md). It is not required for any of the five core lessons.
