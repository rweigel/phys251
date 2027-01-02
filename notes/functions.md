```mdextension
Title: Functions
```

# Overview
A **function** in Python is similar to a function in mathematics. In general, it takes zero or more input **arguments** and returns an output.

In the following the input to the built-in function `sum()` is a `list` and the output is a numeric [data type](data-types.html) (integer, float, etc.)

```python-run
s = sum([1, 2]) # One input.
print(s)
# 3
```

Creating a function:

```python-run
def add_numbers(a, b):
  # Content inside must be indented by the same amount
  return a + b

# The function definition ends at non-indented content (this line)
print(add_numbers(3, 4))
# 7
```

A parameter with a default value is **optional**. In the function below, `a` and `b` are required, and `print_result` defaults to `False`. All three parameters can be passed by position or by name.

```python-run
def add_numbers(a, b, print_result=False):
  c = a + b
  if print_result:
    print(c)
  return c

# Does not print anything because default is `print_result=False`
s = add_numbers(3, 4)

# Does not print anything
s = add_numbers(3, 4, print_result=False)

# Prints the result
s = add_numbers(3, 4, print_result=True)
# 7
```

Functions are commonly used to simplify code. Whenever you see code that is repeated, consider creating a function to encapsulate the repeated calculation, statement, or action.

In the following program, the call to `print()` is repeated three times and the arguments to print are similar.

```python-run
a = 3
b = 4
print(f"The sum of {a} and {b} is: {a + b}")

c = 5
d = 6
print(f"The sum of {c} and {d} is: {c + d}")

e = 7
f = 8
print(f"The sum of {e} and {f} is: {e + f}")
```

This program can be simplified:

```python-run
def print_sum(a, b):
  print(f"The sum of {a} and {b} is: {a + b}")

print_sum(3, 4)
print_sum(5, 6)
print_sum(7, 8)
```

# Examples

# Problems

1. Write a function named `multiply_numbers` that takes two numbers and always returns their product. Add an optional parameter `print_result` that defaults to `False`. If `print_result` is `True`, also print the product.

   ```python-run
   ```

2. What is printed when the following is executed?

   ```python-run
   def print_sum(a, b, sum_word="sum"):
     print(f"The {sum_word} of {a} and {b} is: {a + b}")

   print_sum(3, 4)
   print_sum(3, 4, sum_word="sum")
   print_sum(3, 4, sum_word="total")
   ```

3. Write a function named `sum_ends` that takes a list and returns the sum of its first and last elements. If the list has zero or one element, return `None`.

   ```python-run
   ```

4. Reduce the repeated code in this program using a function.

   ```python-run
   a = 1
   b = 5
   c = 6
   r1 = (-b + (b**2 - 4*a*c)**0.5) / (2*a)
   r2 = (-b - (b**2 - 4*a*c)**0.5) / (2*a)
   print(f"The roots of ax^2 + bx + c = 0 are {r1:.2f} and {r2:.2f}")
   if r1 == r2:
     print("The equation has a repeated root.")

   a = 3
   b = 6
   c = 3
   r1 = (-b + (b**2 - 4*a*c)**0.5) / (2*a)
   r2 = (-b - (b**2 - 4*a*c)**0.5) / (2*a)
   print(f"The roots of ax^2 + bx + c = 0 are {r1:.2f} and {r2:.2f}")
   if r1 == r2:
     print("The equation has a repeated root.")
   ```

5. Modify your answer to 4. so that if `a=0` it prints the correct solution to the linear equation `bx + c = 0`. Assume $b \neq 0$.

   ```python-run
   ```
