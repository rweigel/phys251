```mdextension
Title: Advanced Function Definitions
```

# Advanced Function Definitions

(Not covered in class or on quizzes or exams.)

## Positional and Keyword Arguments

A **positional argument** is matched to a parameter by its position. A **keyword argument** is matched by name. In the function below, `a` and `b` are required, and `c` and `d` are optional because they have defaults. All four parameters can be passed by position or by name.

The examples show every combination of positional, keyword, and omitted arguments for this function, without argument unpacking. Positional arguments come first and fill parameters from left to right. Keyword arguments can be reordered without changing which parameter receives each value.

```python-run
def example_function(a, b, c=3, d=4):
  print(f"a={a}, b={b}, c={c}, d={d}")

# No positional arguments: naming every value makes its role explicit.
example_function(a=1, b=2)
example_function(a=1, b=2, c=4)
example_function(a=1, b=2, d=5)
example_function(a=1, b=2, c=4, d=5)

# One positional argument: keep the first value short and name the rest.
example_function(1, b=2)
example_function(1, b=2, c=4)
example_function(1, b=2, d=5)
example_function(1, b=2, c=4, d=5)

# Two positional arguments: keep the required values short and name options.
example_function(1, 2)       # Use both defaults
example_function(1, 2, c=4)  # Change c and keep the default for d
example_function(1, 2, d=5)  # Change d without supplying c
example_function(1, 2, c=4, d=5)

# Three positional arguments: compact when the first three roles are clear.
example_function(1, 2, 4)       # Use the default for d
example_function(1, 2, 4, d=5)  # Make the last value's role explicit

# Four positional arguments: shortest when the parameter order is clear.
example_function(1, 2, 4, 5)
```

For example, `example_function(1, 2, d=5, c=4)` is equivalent to `example_function(1, 2, c=4, d=5)`. Passing all four values by position is shorter, but readers have to know the parameter order to tell what `4` and `5` mean.

These calls are not valid:

```python
# SyntaxError: positional argument follows keyword argument
example_function(a=1, 2)

# TypeError: missing the required argument b
example_function(1)

# TypeError: a receives both a positional and a keyword argument
example_function(1, 2, a=3)
```

## Variable-Length Arguments

A function can accept a variable number of positional arguments using `*args` and a variable number of keyword arguments using `**kwargs`.

```python
def variable_length_example(a, *args, **kwargs):
  print(f"a={a}")
  print(f"args={args}")
  print(f"kwargs={kwargs}")

variable_length_example(1)
variable_length_example(1, 2, 3)
variable_length_example(1, 2, 3, x=4, y=5)
```

## Enforcing Keyword-Only Arguments

A function can enforce that certain arguments must be specified using keyword form by placing them after a `*` in the parameter list.

```python
def keyword_only_example(a, *, b, c=3):
  print(f"a={a}, b={b}, c={c}")

keyword_only_example(1, b=2)
keyword_only_example(1, b=2, c=4)

# The following call would raise a TypeError because b must be specified as a keyword argument
# keyword_only_example(1, 2)
```

## Enforcing Positional-Only Arguments

A function can enforce that certain arguments must be specified using positional form by placing them before a `/` in the parameter list.

```python
def positional_only_example(a, b, /, c, d=4):
  print(f"a={a}, b={b}, c={c}, d={d}")

positional_only_example(1, 2, c=3)

# The following call would raise a TypeError because a and b must be specified as positional arguments
# positional_only_example(a=1, b=2, c=3)
```

## Combining Positional-Only and Keyword-Only Arguments

A function can have both positional-only and keyword-only arguments by using both `/` and `*` in the parameter list.

```python
def combined_example(a, b, /, c, *, d=4):
  print(f"a={a}, b={b}, c={c}, d={d}")

combined_example(1, 2, 3, d=5)

# The following calls would raise TypeError
# combined_example(a=1, b=2, c=3, d=5)  # a and b must be positional
# combined_example(1, 2, 3, 5)          # d must be keyword-only
```
