# Beginner's Guide

Welcome! This guide helps you choose a course, set up the tools, and get unstuck. You can learn at your own pace; you do not need to understand every term before you begin.

## 1. Pick a path

- **Completely new to coding?** Start with [Python](../python/README.md). It teaches general programming ideas.
- **Already know Python basics?** Continue with [NumPy](../numpy/README.md) for numerical arrays, then [pandas](../pandas/README.md) for tables and data analysis.
- **Want to learn MATLAB?** Go directly to [MATLAB](../matlab/README.md). That course is independent of the Python courses.

You do not have to finish every course. Choose the path that matches what you want to build.

## 2. Set up Python courses

Install Python 3 from [python.org](https://www.python.org/downloads/) or use a trusted Python distribution already installed. Check it in a terminal with `python --version`. On some macOS or Linux systems, use `python3 --version`.

From the Learning Hub folder, create and activate an isolated environment.

**Windows PowerShell:**

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**macOS or Linux:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Install Jupyter and the libraries used by the courses:

```bash
python -m pip install jupyter numpy pandas
```

The Python fundamentals course uses the standard library and needs no extra package. You may install only the package needed for a course, such as `python -m pip install jupyter numpy` for NumPy.

Start Jupyter from the Learning Hub folder:

```bash
jupyter notebook
```

Open the course folder and its `notebooks/` folder. In VS Code, install the Python and Jupyter extensions, open this repository, and select the `.venv` interpreter when prompted. To run a Python file, use `python path/to/your_file.py` from the repository folder.

## 3. Set up MATLAB

Open the numbered `.ipynb` lessons in MATLAB or MATLAB Online and run cells from top to bottom. MATLAB access may require an account or license; check MathWorks for the options available to you.

## 4. Use a repeatable study routine

1. Read the lesson goal and explanation.
2. Predict what a code cell will do before running it.
3. Run it and inspect the output, type, shape, or chart.
4. Change one input or option and run it again.
5. Try the exercise without copying the example.
6. Summarize the idea in one or two sentences.

Notebook text cells explain concepts; code cells run examples. Run cells in order. If a cell says a variable is undefined, run the earlier cell that creates it. Restarting the kernel clears variables, so run the notebook again from the beginning.

Keep your answers in a copy or a separate practice file. Never put passwords, API keys, or private data in notebooks you plan to share.

## 5. Common setup problems

| Problem | What to try |
| --- | --- |
| `python` is not recognized | Install Python, reopen the terminal, and try `python --version` or `python3 --version`. |
| `No module named ...` | Activate the course environment and install the package with `python -m pip install package-name`. |
| Notebook uses the wrong Python | In VS Code or Jupyter, select the interpreter or kernel inside this repository's `.venv`. |
| PowerShell blocks activation | Use `.\.venv\Scripts\python.exe -m pip ...` directly, or follow your device administrator's guidance. |
| CSV or file not found | Follow the course's expected folder and filename. Run commands from the repository root unless the lesson says otherwise. |
| A variable is undefined | Run the earlier setup cells, or restart and run the notebook from the top. |

## 6. Ask for help or contribute

When asking for help, include the course, lesson filename, what you expected, what happened, and the error text with personal information removed. Do not include secrets or private datasets.

Found a typo or want to make a lesson clearer? See [Contributing](../CONTRIBUTING.md). Small changes are welcome; open an issue first if you are unsure what to change.
