```mdextension
Title: Basic Math
```

# Built-In Operators

A built-in operator is an operator that does not require importing a module. (Python modules add functionality - an example is the `math` package described later in this section.)

The following list of basic operators applies to numbers or variables assigned to a number (labeled as `a` and `b` below) that have been assigned a number. Some operators apply to other data types, which will be covered later.

```text
a+b     Addition
a-b     Subtraction
a*b     Multiplication
a/b     Division
a//b    Floor division (round towards -∞; math symbol: ⌊a/b⌋)
a % b   Modulo (remainder after division)
-a      Unary minus (negation)
a**b    Exponentiation (not a^b, as often written in text!)
```

The order of operations (operator precedence) follows PEMDAS:

* P - Parentheses
* E - Exponentiation
* MD - Multiplication and division, left to right
* AS - Addition and subtraction, left to right

with two additions:

1. Floor division (//) and modulo (%) have the same precedence as multiplication (*) and division (/).
2. Unary minus (negation) has a precedence below exponentiation and above multiplication and division. For example, `8 / -1 * 2` means `(8 / (-1)) * 2`, which gives `-16`. In `-2**2`, the exponentiation comes first: `-(2**2)` gives `-4`.

Not all programmers remember the order of operations. Even if they do, parentheses allow for faster interpretation of code when reading. Always use parentheses to disambiguate. I won't give problems where anything other than the PEMDAS is needed.

References: [Full list of operator precedence](https://docs.python.org/3/reference/expressions.html#operator-precedence); [Real Python](https://realpython.com/python-operators-expressions/); [W3 Schools](https://www.w3schools.com/python/python_operators_arithmetic.asp)

## Examples

1. Basic arithmetic

   ```python-run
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

2. What is printed by the following code?

   ```python-run
   a = 10 / 2 * 3
   print(a)
   ```

   <details><summary>Answer</summary>

   Working left to right, we first divide 10 by 2, then multiply by 3:

   `10 / 2 * 3 = (10 /2) * 3 = 15.0`

   </details>

3. What is printed by the following code?

   ```python-run
   a = 10 // 3
   print(a)
   ```

   <details><summary>Answer</summary>
   `10/3 = 3.3̅`. Rounded towards -∞, we get `10 // 3 = 3`.
   </details>

4. What is printed by the following code?

   ```python-run
   a = 10 + 2**2/4
   print(a)
   ```

   <details><summary>Answer</summary>

   Exponentiation has higher precedence than multiplication, division, addition, and subtraction:

   `2**2 / 4 = (2**2) / 4 = 4 / 4 = 1`
   </details>

5. Modify the `Your code here` line in

   ```python-run
   x = 10
   # Your code here
   ```

   so that it prints

   ```python
   x = 10; 10 mod 2 = 0
   ```

   <details><summary>Answer</summary>

   Non-general solution: Our print command will only be correct when `x = 10`.

   ```python-run
   x = 10
   print(f"x = 10; 10 mod 2 = {10 % 2}")
   # x = 10; 10 mod 2 = 0
   ```

   General solution: Works for any `x`

   ```python-run
   x = 8
   print(f"x = {x}; {x} mod 2 = {x % 2}")
   # x = 8; 8 mod 2 = 0
   ```

   </details>

## Problems

1. Write a program that prints the value of $2^{10}$

   ```python-run
   # Enter code here
   ```

2. Add a `print()` statement to

   ```python-run
   z = 2
   # Add print statement here
   ```

   so that

   `z = 2; z^3 = 2*2*2 = 8`

   is printed. If the line `z = 2` is changed to `z = 3`, it should print

   `z = 3; z^3 = 3*3*3 = 27`

   without needing to modify your print statement.

3. A right triangle has sides of length 1 and 2. Write a program to print the length of the hypotenuse.

   ```python-run
   # Enter code here
   ```

4. An approximation of $2^x$ is $10^{0.3x}$. Add code to the following

   ```python-run
   x = 20
   # Your code here
   ```

   so that it prints

   ```text
   2^20        = 1048576
   10^{0.3*20} = 1000000.0
   ```

   If I only change the first line of your answer to the previous problem from `x = 20` to `x = 10`, it should print

   ```text
   2^10        = 1024
   10^{0.3*10} = 1000.0
   ```

# Built-In Math Functions

Buit-in functions are functions that can be used without needing to import a module.

```text
abs(a)    absolute value of a
round(a)  round a to nearest integer
```

## Examples

1. Round the number `-1.1` and then compute its absolute value. Print the result.

   ```python-run
   # Enter code here
   ```

   <details closed><summary>Answer</summary>

   ```python-run
   print(abs(round(-1.1)))
   # 1
   ```

   </details>

2. Modify the `???` so that

   $$
   y = \begin{cases}
   0 & \text{if } x < 0, \\
   x & \text{otherwise.}
   \end{cases}
   $$

   ```python-run
   x = 1
   y = ???
   print(f"x = {x}; y = {y}")
   ```

   <details closed><summary>Answer</summary>

   ```python-run
   x = 1
   y = (x + abs(x))/2
   print(f"x = {x}; y = {y}")

   # Check negative case:
   x = -1
   y = (x + abs(x))/2
   print(f"x = {x}; y = {y}")
   ```

   </details>

## Problems

1. What will be printed when the following is executed?

   ```python-run
   x = 1.9
   y = x - round(x)
   print(f"x = {x}; x - round(x) = {y}")
   ```

# `math` Module Functions

See also the [Python 3 Math module documentation](https://docs.python.org/3/library/math.html).

There are many other [math functions](https://docs.python.org/3/library/math.html) available in the `math` module. A partial list is

```text
math.log10(x)
math.log2(x)
math.sqrt(x)
math.cos(x)
math.sin(x)
math.tan(x)
math.acos(x)
math.asin(x)
math.atan(x)
math.atan2(y, x)
```

The math module also provides constants (these are also called "attributes" of the `math` module):

```
math.e     2.718281828459045
math.pi    3.141592653589793
math.tau   2*3.141592653589793
```
To use these functions and attributes, you need to `import math` first:

```python-run
import math                     # Import the math module
b = math.log10(100)
print(f"The value of b is {b}")
# The value of b is 2.0
```

The meaning of `import` will be covered later. For now, think of it as a way of telling Python to add new capabilities.

## Examples

1. Print $e$, $\pi$, and $\tau$ to three decimal places using Python.

   <details closed><summary>Answer</summary>

   ```python-run
   import math
   print(f"e = {math.e:.3f}")
   # e = 2.718
   print(f"π = {math.pi:.3f}")
   # π = 3.142
   print(f"τ = {math.tau:.3f}")
   # τ = 6.283
   ```

   </details>

2. Compute $\cos(45^\circ)$

   <details closed><summary>Answer</summary>

   ```python-run
   import math

   pi = math.pi
   print(f"π = {pi}")

   # The cos() function uses radians, so convert 45° to radians.
   d2r = math.pi/180 # Degree to radian conversion
   print(f"π/180 = {d2r}")

   y = math.cos(d2r*45)
   print(f"cos(45°) = {y}")
   print(f"Expected answer: {1/math.sqrt(2)}")
   ```

   </details>

3. A right triangle has sides 3, 4, and 5. Write a Python program to compute the non-90$^\circ$ angles. Print the angles to two decimal places.

   <details closed><summary>Answer</summary>

   ```python-run
   import math

   pi = math.pi
   print(f"π = {pi}")
   # π = 3.141592653589793

   r2d = 180/math.pi # Radian to degree conversion
   print(f"180/π = {r2d}")
   # 180/π = 57.29577951308232

   a1 = math.atan(3/4)
   a2 = math.atan(4/3)

   print(f"Angles are {a1:.2f} and {a2:.2f} radians")
   # Angles are 0.54 and 0.67 radians

   print(f"Angles are {r2d*a1:.2f} and {r2d*a2:.2f} degrees")
   # Angles are 30.96 and 38.66 degrees
   ```

   </details>

## Problems

1. Compute $e^\pi$ and print the result.

   \vspace{1in}

2. Convert $10^\circ$ to radians and print the result to two decimal places.

   \vspace{1in}

3. Convert $1.571$ to degrees and print the result to two decimal places.

   \vspace{1in}

4. Compute $\cos^2(10^\circ) + \sin^2(10^\circ)$ using Python and print the result to 16 decimal places.

   \vspace{1in}

5. Use the quadratic equation,

   $$\frac{-b\pm \sqrt{b^2-4ac}}{2a},$$

   to print the roots of $x^2 + 4x + 1 = 0$.

   \vspace{1in}
