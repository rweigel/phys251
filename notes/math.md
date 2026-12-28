```mdextension
Title: Basic Math
```

# Built-In Operators

The following list of basic operators applies to numbers or variables assigned to a number (e.g., `a`, `b`) that have been assigned a number. (Some operators apply to other data types, which will be covered later.)

```text
a+b     addition
a−b     subtraction
a*b     multiplication
a/b     division
a//b    floor division (round towards -∞); Math symbol: ⌊a/b⌋
a % b   modulo (remainder after division)
−a      unary minus (negation)
a**b    exponentiation (not a^b!)
```

Order of operations (operator precedence):

PEMDAS applies:

* P - Parentheses, then
* E - Exponentiation, then
* MD - Multiplication and division, left to right, then
* AS - Addition and subtraction, left to right

`//` and `%` have the same precedence  MD and are also evaluated left to right.

Not all programmers remember the order of operations. Even if they do, parentheses allow for faster interpretation of code by humans. Always use parentheses to disambiguate. I won't give problems where anything other than PEMDAS is needed.

References
* [Full list of operator precedence](https://docs.python.org/3/reference/expressions.html#operator-precedence)
* [Real Python](https://realpython.com/python-operators-expressions/)
* [W3 Schools](https://www.w3schools.com/python/python_operators_arithmetic.asp)

## Examples

1. Basic arithmetic

   ```py
   a = 1
   b = 2
   z = a*b + b

   print(z)
   # 4

   print(f"The value of z is {z}")
   # The value of z is 4

   print(f"z = {a}*{b} + {b} = {z}")
   # z = 1*2 + 2 = 4
   ```

2. Modify the `Your code here` line in

   ```python
   x = 10
   # Your code here
   ```

   so that it prints

   ```python
   x = 10; 10 mod 2 = 0
   ```

   _Answer_

   Non-general solution: Our print command will only be correct when `x = 10`.

   ```python
   x = 10
   print(f"x = 10; 10 mod 2 = {10 % 2}")
   # x = 10; 10 mod 2 = 0
   ```

   General solution: Works for any `x`

   ```python
   x = 8
   print(f"x = {x}; {x} mod 2 = {x % 2}")
   # x = 8; 8 mod 2 = 0
   ```

## Problems

1. Write a program that prints the value of $2^{10}$

2. Add a print statement

   ```python-run
   z = 2
   # Add print statement here
   ```

   so that
   
   `z = 2; z^3 = 2*2*2 = 8`

   is printed. If the line `z = 2` is changed to `z = 3`, it should print

   `z = 3; z^3 = 3*3*3 = 27`

   without needing to modify your print statement.

3. An approximation for $2^x$ is $10^{0.3x}$. Add code to the following

   ```python
   x = 20
   # Your code here
   ```

   so that it prints

   ```text
   2^20        = 1048576
   10^{0.3*20} = 1000000.0
   ```

4. If I only change the first line of your answer to part 2. from `x = 20` to `x = 10`, it should print

   ```text
   2^10        = 1024
   10^{0.3*10} = 1000.0
   ```

   If your solution to part 2. does not do this, modify your code so that it does.

# Built-In Math Functions

These are functions that can be used without needing a package.

```text
abs(a)    absolute value of a
min(a)    minimum value of a
max(a)    maximum value of a
round(a)  round a to nearest integer
```

# `math` Package Functions

There are many other [math functions](https://docs.python.org/3/library/math.html) that can be used. To use these functions, you need to `import` them, e.g.,

```py
import math                     # Import the math module
b = math.log10(100)
print(b)                        # prints '2.0'
print(f"The value of b is {b}") # prints 'The value of b is 2.0'
```

The meaning of `import` will be covered later. For now, think of it as a way of telling Python to add new capabilities.

See also
* Section 1.4 of [Think Python](http://greenteapress.com/thinkpython2/thinkpython2.pdf)
* [Real Python](https://realpython.com/python-operators-expressions/)
* [Python 3 Math module documentation](https://docs.python.org/3/library/math.html)
