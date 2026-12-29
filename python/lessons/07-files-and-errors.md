# Lesson 7: Files and errors

## Read and write safely

Use `with open(...)` so Python closes a file even if an error occurs. Choose a mode deliberately: `"r"` reads, `"w"` replaces or creates, and `"a"` appends.

```python
with open("notes.txt", "w", encoding="utf-8") as file:
    file.write("Learn a little each day.\n")

with open("notes.txt", "r", encoding="utf-8") as file:
    notes = file.read()
print(notes)
```

Be careful with `"w"`: it erases previous contents. Relative paths are resolved from the current working directory.

For a small text file, `readlines()` returns a list with one string per line. `strip()` removes the newline and surrounding whitespace from each string:

```python
with open("names.txt", "r", encoding="utf-8") as file:
    names = [line.strip() for line in file]

print(names)
```

This expects `names.txt` to exist in the current working directory. If it does not, Python raises `FileNotFoundError`. Use a known sample file or create the file first; do not catch the error unless your program can explain or recover from it.

## Handle expected exceptions

```python
try:
    quantity = int(input("Whole-number quantity: "))
except ValueError:
    print("Please enter digits for a whole number.")
else:
    print(f"Double quantity: {quantity * 2}")
```

Catch a specific expected error such as `ValueError`, rather than a bare `except` that hides unrelated bugs. The `else` block runs only when the `try` block succeeds; `finally` is for cleanup that must always happen.

## Try it

1. Save three names to a text file and read them back.
2. Ask for a number; handle invalid text and zero before dividing.
3. Add a high score to a file only when it is higher than the saved score.

Related original examples: `io.py`, `exceptionhandling.py`, and the text sample files.
