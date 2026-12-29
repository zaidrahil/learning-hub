# Lesson 8: Classes and objects

A class describes the data and behavior that its objects share. An object is one instance of that class. The initializer `__init__` sets up each instance, and `self` refers to that specific instance.

```python
class Student:
    def __init__(self, name, score):
        self.name = name
        self.score = score

    def passed(self):
        return self.score >= 50

student = Student("Asha", 82)
print(student.name)
print(student.passed())
```

Here `Student(...)` creates an object. `name` and `score` are instance attributes. `passed` is an instance method; Python supplies the object as `self` when the method is called.

Use a class when several related objects need the same structure and behavior. For a single calculation, a function is simpler.

Each object stores its own attribute values. Creating a second student does not change the first one:

```python
first = Student("Asha", 82)
second = Student("Ravi", 45)

print(first.passed())   # True
print(second.passed())  # False
```

Both objects use the same `passed` method, but `self.score` refers to the score stored on the object receiving the call. This is the main benefit of an instance method: the behavior works with each object's own data.

## Try it

1. Create a `Book` class with title and author attributes.
2. Add a method that returns a short description.
3. Create two books and call the method on each.

Related original examples: `oops.py` and `oops2.py`.
