```mdextension
Title: Operators
```

Besides mathematical operators, there are comparison and logical operators.

# Comparison operators

In this table, `x` and `y` are integers (`int`) or floating-point numbers (`float`). Complex numbers support equality (`==`) and inequality (`!=`), but not ordering with `<`, `<=`, `>`, or `>=`.

| Test      | Result                                      |
| ----------| --------------------------------------------|
| `x < y`   | `True` if `x` less than `y`                 |
| `x > y`   | `True` if `x` greater than `y`              |
| `x == y`  | `True` if `x` equal to `y`                  |
| `x <= y`  | `True` if `x` less than or equal to `y`     |
| `x >= y`  | `True` if `x` greater than or equal to `y`  |
| `x != y`  | `True` if `x` not equal to `y`              |

Python allows chained comparisons. For example, `x < y < z` means `(x < y) and (y < z)`, except that Python evaluates `y` only once.

The operators also apply to non-numeric values. For example, `"b" > "a"` is `True` and `True > False` is `True`. Such use is generally not needed in scientific programs. Also, code is usually easier to read if this use is avoided.

## Examples

What is displayed when these comparisons are made?

1. 
   ```python
   x = 3
   y = 5
   print(f"1. x < y: {x < y}")
   print(f"2. x > y: {x > y}")
   print(f"3. x == y: {x == y}")
   print(f"4. x <= y: {x <= y}")
   print(f"5. x >= y: {x >= y}")
   print(f"6. x != y: {x != y}")
   ```

   <details>
   <summary>Answer</summary>

   ```text
   1. x < y: True
   2. x > y: False
   3. x == y: False
   4. x <= y: True
   5. x >= y: False
   6. x != y: True
   ```

   </details>

# Logical operators

When `x` and `y` are either `True` or `False`.

| Test      | Meaning                                |
| ----------| ---------------------------------------|
| `x and y` | `True` if `x` and `y` are both `True`  |
| `x or y`  | `True` if `x`, `y`, or both are `True` |
| `not x`   | `True` if `x` is `False`               |

These operators also apply to non-boolean values. For example, `"" or "hello"` is `hello`. Such use is generally not needed in scientific programs. Also, code is usually easier to read if this use is avoided.

## Examples

What is displayed when these logical operations are performed?

1. 
   ```python
   x = True
   y = False
   print(f"1. x and y: {x and y}")
   print(f"2. x or y: {x or y}")
   print(f"3. not x: {not x}")
   ```

   <details>
   <summary>Answer</summary>

   ```text
   1. x and y: False
   2. x or y: True
   3. not x: False
   ```

   </details>

2. 
   ```python
   x = 1
   y = 2
   print(f"1. (x > 0) and (y > 0): {(x > 0) and (y > 0)}")
   print(f"2. (x > 0) and (y > 3): {(x > 0) and (y > 3)}")
   print(f"3. (x > 0) or (y > 0): {(x > 0) or (y > 0)}")
   print("4. (x > 0) or (y > 10): {(x > 0) or (y > 10)}")
   print(f"5. not (x > 0): {not (x > 0)}")
   print(f"6. not (x != 1): {not (x != 1)}")
   ```

   <details>
   <summary>Answer</summary>

   ```text
   1. (x > 0) and (y > 0): True
   2. (x > 0) and (y > 3): False
   3. (x > 0) or (y > 0): True
   4. (x > 0) or (y > 10): {(x > 0) or (y > 10)}
   5. not (x > 0): False
   6. not (x != 1): True
   ```

   The fourth `print()` call is missing the `f` prefix, so it prints the braces and their contents literally.

   </details>

## Problems

1. What will the following code print?

   ```python
   x = -10
   y = 0
   print(f"1. (x > 0) and (y > 0): {(x > 0) and (y > 0)}")
   print(f"2. (x > 0) and (y > 3): {(x > 0) and (y > 3)}")
   print(f"3. (x > 0) or (y > 0): {(x > 0) or (y > 0)}")
   print("4. (x > 0) or (y > 10): {(x > 0) or (y > 10)}")
   print(f"5. not (x > 0): {not (x > 0)}")
   print(f"6. not (x != 1): {not (x != 1)}")
   ```

# Order of Operations

Comparison operators have precedence over logical operators. The precedence order, from highest to lowest, is:

1. [mathematical operators](math.html)
2. `==`, `!=`, `<`, `<=`, `>`, `>=`
3. `not`
4. `and`
5. `or`

(A mnemonic for `not`, `and`, `or` as in Nice And Old, like grandparents. Maybe.)

Not all programmers remember the order of operations. Always use parentheses to disambiguate.

## Examples

1. Should parentheses be used to clarify the order of operations?
   1. True
   2. False

   <details>
   <summary>Answer</summary>
   True. Clarity matters more than parsimony.
   </details>

What is displayed when these logical operations are performed?

1. 
   ```python
   x = True
   y = False
   print(f"x != False and y: {x != False and y}")
   ```

   <details><summary>Answer</summary>

   ```text
   x != False and y: False
   ```

   Comparison operators have precedence over logical operators, so the expression is evaluated as `(x != False) and y`, which simplifies to `(True) and False`.

   </details>

2. Evaluate `True and False or False or True`:
   <details><summary>Answer</summary>

   `and` has higher precedence than `or`, so the expression groups as `((True and False) or False) or True`. Its result is `True`. Python evaluates the left operand first and skips the right operand if the left operand determines the result: `and` skips it when the left operand is false, and `or` skips it when the left operand is true. This is called *short-circuiting*.

   </details>

## Problems

1. Should parentheses be used to clarify the order of operations?
   1. True
   2. False

2. Should parentheses be used to clarify the order of operations?
   1. True
   2. False

3. For emphasis, problems 1. and 2. are intentionally identical:
   1. True
   2. False

4. Which statements are equivalent to `x != y and y == z`?
   1. `(x != y) and (y == z)`
   2. `x != (y and y) == z`
   3. `x != (y and y == z)`

5. Evaluate `2 > 1 and 3 > 1 or 10 == 11`.

6. Evaluate `not 1 == 2 or True`.

7. Evaluate `True or False and False`.
