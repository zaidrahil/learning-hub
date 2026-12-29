# Lesson 5: Strings and collections

Collections group related values. Pick one based on whether order, change, or uniqueness matters.

## Strings

A string is an immutable sequence of characters. Indexes start at 0; slices exclude their stop position.

```python
name = "python"
print(name[0])       # p
print(name[1:4])     # yth
print(name[::-1])    # nohtyp
print(name.upper())  # PYTHON
```

Common methods include `.lower()`, `.strip()`, `.split()`, and `.replace(old, new)`. They return new strings because the original string cannot be changed in place.

## Lists and tuples

A list is ordered and changeable. A tuple is ordered and cannot be reassigned after creation.

```python
scores = [70, 85]
scores.append(92)
scores[0] = 75
point = (3, 4)
```

Use `len(scores)` for the number of entries. Lists support `.append()`, `.insert()`, and `.remove()`; `.pop()` removes and returns an item.

## Dictionaries and sets

A dictionary maps unique keys to values. A set keeps unique items.

```python
prices = {"tea": 100, "soup": 150}
prices["salad"] = 120
print(prices.get("juice", "not listed"))

languages = {"Python", "MATLAB", "Python"}
print(languages)  # Python appears once
```

Use `key in dictionary` or `item in set` to test membership. Use `.get(key, default)` if a dictionary key might be missing.

### Count items with a dictionary

```python
words = "tea coffee tea water coffee tea".split()
counts = {}

for word in words:
    counts[word] = counts.get(word, 0) + 1

print(counts)  # {'tea': 3, 'coffee': 2, 'water': 1}
```

`split()` makes a list of words. For each word, `get(word, 0)` reads the current count or uses 0 when the key is new. Adding 1 updates the dictionary entry. This pattern is called a frequency count.

## Try it

1. Store five scores in a list and calculate the average.
2. Count the words in a sentence with a dictionary.
3. Use a set to remove duplicate names.

Related original examples: `stringengenergy.py`, `lists1.py`, `top.py`, `dictionary.py`, and `sets.py`.
