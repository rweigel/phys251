```mdextension
Title: Iteration
```

# Overview

In computing, iteration means "repeat calculation". Simulating a model of a physical system usually requires iteration.

For example, suppose the population of the number of rabbits on an island doubles every year and the population was initially `10` rabbits.  The population in year `2` could be computed by entering

```python
P = 10
P = 2*P
```

To compute the population in year 5, we could use

```python-run
P = 10   # Year 1
P = 2*P  # Year 2
P = 2*P  # Year 3
P = 2*P  # Year 4
P = 2*P  # Year 5
print(f"The population in year 5 is {P}")
```

The command `P = 2*P` has been repeated four times.

Suppose that you want to compute the population in year `1000`, don't want to type all the commands required to do the computation, and don't recognize that the geometric sequence formula can be used.

Two options for iteration are

1. the `for` loop
2. the `while` loop

In programming, the word "loop" means repeat.

# Basic `for`

## Overview

A `for` loop allows you to rewrite a set of statements with fewer lines (usually).

The part with repeated pattern for the calculation of the rabbit populations is `P = 2*P`:

```python
P = 10
P = 2*P
P = 2*P
P = 2*P
P = 2*P
print(f"The population in year 5 is {P}")
```

Rewritten using a `for` loop, this is

```python-run
P = 10
for i in [0,1,2,3]: # Line A.
  P = 2*P           # Line B.
print(f"The population in year 5 is {P}")
```

The interpretation is

* Line A: Set an index variable `i` to the first value in the list `[0,1,2,3]`.
* Line B: Do the computation `P = 2*P`.
* If all of the possible values of `i` in the list `[0,1,2,3]` have been used, continue to the next unindented line (the `print` statement).  Otherwise, repeat lines A. and B. again with the next value of `i` in the list.

In this example, there was only one indented line after the `for` line. Later, there will be multiple indented lines.

What will happen if you replace `i in [0,1,2,3]` with `i in [7,8,9,10]` or `i in [1,3,5,7]`?

In this case, you will get the same result. The indented part (the body of the `for` loop) after the `for` line is repeated as many times as there are numbers in the list associated with `i`.  Because the body of the `for` loop does not reference the index variable `i`, it does not matter what numbers are in the square brackets, only that there are four numbers.

Problems where the body of the `for` loop includes the index variable is covered in the following two sections.

An index variable does not have to be named `i`. Provided it is a valid variable name, it can be used as an index variable. For example, `m, n, b1, J, etc.` would all be valid names for an index variable.

## Syntax

* The code after the `for` line that is to be iterated must be indented.
* `for` and `in` must be lower case (they are "case sensitive").
* The line that starts with `for` must end with a colon. The most common syntax error is missing colon.

## Examples

1. Can any part of the following be re-written using a `for` loop?

   ```python
   b = 1
   b = b+1
   c = 2*b
   b = b+1
   c = 2*b
   b = b+1
   c = 2*b
   ```

   <details><summary>Answer</summary>
   The two lines `b = b+1` and `c = 2*b` appear three times. These two lines could be placed in a `for` loop.
   </details>

2. Use a `for` loop to rewrite

   ```python-run
   x = 10
   x = x + 1
   x = x + 1
   x = x + 1
   x = x + 1
   x = x + 13
   print(f"The final value of x is {x}")
   ```

   <details><summary>Answer</summary>
   `x = x + 1` is repeated four times, so we can write:

   ```python-run
   x = 10
   for i in [0,1,2,3]:
     x = x+1
   x = x + 13
   print(f"The final value of x is {x}")
   ```

   </details>

   Note that the list following `in` can contain any four elements and the result will be the same.

3. Use a `for` loop to rewrite

   ```python-run
   a = 0
   z = a+1
   a = z+1
   z = a+1
   a = z+1
   print(f"The final value of a is {a}")
   print(f"The final value of z is {z}")
   ```

   <details><summary>Answer</summary>

   In this case, there are pairs of repeated lines, so we need two lines in the body of the `for` loop: 

   ```python-run
   a = 0
   for i in [1, 2]:
     z = a+1
     a = z+1
   print(f"The final value of a is {a}")
   print(f"The final value of z is {z}")
   ```

   A change in values in list associated with the index variable will give the same result:

   ```python-run
   a = 0
   for i in [99, 101]:
     z = a+1
     a = z+1
   print(f"The final value of a is {a}")
   print(f"The final value of z is {z}")
   ```

   </details>

## Problems

1. Can any part of the following be re-written using a `for` loop?

   ```python
   b = 1
   b = b+1
   b = b+1
   b = b+1
   ```

   <details><summary>Answer</summary>

   The line `b = b+1` is repeated three times, so these three lines can be re-written using a `for` loop.

   </details>

2. What error does each of the following examples produce?

   ```python-run
   for i = [1,2]:
     a = i
   ```

   <details><summary>Answer</summary>

   The line `for i` **=** `[1,2]` should be `for i` **in** `[1,2]`.

   </details>

   ```python-run
   for i in [1,2]:
   a = i
   ```

   <details><summary>Answer</summary>

   The `for` has no body. Execution of this code will lead to an error "IndentationError: expected an indented block".

   </details>

   ```python-run
   for j in [1,2,3]:
     c = a + j
   ```

   <details><summary>Answer</summary>

   The variable `a` was never defined, so Python raises a `NameError` when the loop runs.

   </details>

3. What will the following code print?

   ```python-run
   for i in [3, 4]:
     b = 3+i
     print(i, b)
   ```

   <details><summary>Answer</summary>

   The following will be displayed

   ```text
   3 6
   4 7
   ```

   </details>

4. What will the following code print?

   ```python-run
   b = 0
   for i in [3, 4]:
     print(f"i = {i}, b = {b}")
     b = 3+i
     print(f"i = {i}, b = {b}")
     print("")
   ```

   <details><summary>Answer</summary>

   ```python-run
   i = 3, b = 0
   i = 3, b = 6

   i = 4, b = 6
   i = 4, b = 7

   ```

   </details>

5. Rewrite the repeated commands using a `for` loop.

   ```python-run
   b = 1.0
   b = b + b*0.1
   b = b + b*0.1
   b = b + b*0.1
   b = b + b*0.1
   print(f"b = {b}")
   ```

   <details><summary>Answer</summary>

   ```python-run
   b = 1.0
   for i in range(4):
     b = b + b*0.1
   print(f"b = {b}")
   ```

   </details>

6. An object travels at a constant velocity of 11 m/s in the $x$ direction. Assume the initial position is $x = 0$ and the initial time is $t = 0$.

   **Without** using a `for` loop, compute the first three values of `x` at times `t=0, 0.1, 0.2`.

   When executed, your program should display the values of `t` and `x` in the form

   ```text
   time position
   0.0  0.0
   0.1  1.1
   0.2  2.2
   ```

   <details><summary>Answer</summary>

   For more complex problems, it is often easier to write a solution without a for loop before attempting to write a solution using a for loop.

   ```python-run
   # Without a a for loop for first few steps
   x = 0.0    # Initial position
   v = 11.0   # Object's velocity

   print('time position')

   t = 0.0
   x = v*t
   print(f'{t:.1f}  {x:.1f}')

   # Compute and print position at t = 0.1
   t = 0.1
   x = v*t
   print(f'{t:.1f}  {x:.1f}')

   t = 0.2
   x = v*t
   print(f'{t:.1f}  {x:.1f}')
   ```

   </details>

7. Modify your answer to problem 6 to use a `for` loop.

   <details><summary>Answer</summary>

   ```python-run
   x = 0.0    # Initial position
   v = 11.0   # Object's velocity

   print('time position')
   for t in [0.0, 0.1, 0.2]:
      x = v*t
      print(f'{t:.1f}  {x:.1f}')
   ```

   </details>

8. Your bank balance grows by an amount of 5% compounded on the last day of each year.  Your initial deposit is $100.

   When executed, your program should display

   ```text
   year balance
   1    105.0
   2    110.2
   3    115.8
   4    121.6
   ```

   <details><summary>Answer</summary>

   For more complex problems, it is often easier to write a solution without a `for` loop before attempting to write a solution using a `for` loop.

   ```python-run
   # Without a for loop for first 4 years
   r = 0.05 # Interest rate
   b = 100  # Initial account balance

   print('year balance')

   y = 1
   b = b + b*0.05 # At end of year 1 (after compounding)
   print(f'{y}    {b:.1f}')

   y = 2
   b = b + b*0.05 # At end of year 2 (after compounding)
   print(f'{y}    {b:.1f}')

   y = 3
   b = b + b*0.05 # At end of year 3 (after compounding)
   print(f'{y}    {b:.1f}')

   y = 4
   b = b + b*0.05 # At end of year 4 (after compounding)
   print(f'{y}    {b:.1f}')
   ```

   </details>

9. Modify problem 8 to use a `for` loop.

   <details><summary>Answer</summary>

   ```python-run
   r = 0.05 # Interest rate
   b = 100  # Initial account balance

   print('year balance')
   for y in [1,2,3,4]:
      b = b + b*r # At end of year y (after compounding)
      print(f'{y}    {b:.1f}')
   ```

   </details>

# General `for`

Thus far, we have used the number of values in list as an indicator of how many times the repeated part should be repeated.  What is actually happening when we enter

```python
for i in [1,2]:
  P = 2*P
```

is that Python is executing the commands

```python
 i = 1
 P = 2*P
 i = 2
 P = 2*P
```

That is, prior to executing the commands in the body of the `for` loop, Python is assigning a value to the index variable.

## Examples

1. Write the equivalent set of statements without a `for` loop.

   ```python
   for i in [1,2,3,4]:
     a = i*i
   ```

   <details><summary>Answer</summary>

   ```python
   i = 1
   a = i*i
   i = 2
   a = i*i
   i = 3
   a = i*i
   i = 4
   a = i*i
   ```

   The set of commands on the left are equivalent to the set of commands on the right. Note that because the index variable `i` appears in the body of the `for` loop, their actual values matter; a different set of four numbers in the list associated with `i` will give different values for `a`.

   ```python
   for i in [10,11,12,14]:
     a = i*i
   ```

   ```python
   i = 10
   a = i*i
   i = 11
   a = i*i
   i = 12
   a = i*i
   i = 14
   a = i*i
   ```

   </details>

2. Rewrite using a `for` loop.

   ```python-run
   i = 1
   a = 13
   i = 2
   a = i*i
   i = 3
   a = i*i
   i = 4
   a = i*i
   print(f"i = {i} a = {a}")
   ```

   <details><summary>Answer</summary>

   ```python-run
   i = 1
   a = 13
   for i in [2, 3, 4]:
     a = i*i
   print(f"i = {i} a = {a}")
   ```

   </details>

3. Rewrite using a `for` loop.

   ```python-run
   i = 1
   a = 13
   i = 2
   a = i*i
   a = a+1
   i = 3
   a = i*i
   a = a+1
   i = 4
   a = i*i
   a = a+1
   print(f"i = {i} a = {a}")
   ```

   <details><summary>Answer</summary>

   ```python-run
   i = 1
   a = 13
   for i in [2, 3, 4]:
     a = i*i
     a = a+1
   print(f"i = {i} a = {a}")
   ```

   </details>

## Problems

1. Are these two sets of commands equivalent?

   ```python
   i = 1
   b = 3+i
   i = 2
   b = 4+i
   ```

   ```python-run
   for i in [1, 2]:
     b = 3+i
   ```

   <details><summary>Answer</summary>
   These two sets of commands are not equivalent. This for loop evaluates:

   ```text
   i = 1
   b = 3+i
   i = 2
   b = 3+i
   ```

   </details>

# Populating Lists

The index variable can be used to populate elements of a list:

```python-run
A = [] # Declare A to be a list variable
for i in [0,1,2]:
  A.append(i*i) # Append result of i*i calc to end of A
print(A) # [0, 1, 4]
```

is the same as

```python-run
A = [0*0, 1*1, 2*2]
print(A) # [0, 1, 4]
```

## Examples

1. Create the list `A = [2,3,4,5]` and then display it

   <details><summary>Answer</summary>

   ```python
   A = [] # Declare A to be a list variable
   for i in [2,3,4,5]:
     A.append(i)
   print(A)
   ```

   </details>

2. Create the lists `A = [2,3,4,5]` and `B = [0,1,2,3]` and then display them.

   <details><summary>Answer</summary>

   In this problem, `A` and `B` each have four elements. We could create them using two `for` loops

   ```python-run
   A = []
   for i in [2,3,4,5]:
     A.append(i)
   print(A)
   B = []
   for i in [0,1,2,3]:
     B.append(i)
   print(A)
   print(B)
   ```

   In general, code with fewer loops will run faster. So it is more efficient to use

   ```python
   A = []
   B = []
   for i in [0,1,2,3]:
     A.append(i+2)
     B.append(i)
   print(A)
   print(B)
   ```

   </details>

3. Create the array `A = [5,4,3,2,1]` using `for i in [0,1,2,3,4]:`

   <details><summary>Answer</summary>

   ```python
   A = []
   for i in [0,1,2,3,4]:
     A.append(5-i)
   print(A) # [5, 4, 3, 2, 1]
   ```

   </details>

4. Rewrite problem 7 in the Basic `for` section so that it stores the values of `x` in a list.

## Problems

1. What will each of the following programs print? If a program raises an error, explain why.

   ```python
   A = []
   for k in [9, 10, 11]:
     A.append(k+1)
   print(A)
   ```

   ```python
   A = []
   B = []
   for k in [9, 10, 11]:
     B.append(k)
     A.append(B[k-9])
   print(A)
   print(B)
   ```

2. Rewrite the last four lines in the following using a `for` loop.

   ```python
   A = [1,2,3,4]
   A[0] = A[0] + 0
   A[1] = A[1] + 1
   A[2] = A[2] + 2
   A[3] = A[3] + 3
   ```

   <details><summary>Answer</summary>

   ```python
   A = [1,2,3,4]
   for i in range(4):
     A[i] = A[i] + i
   ```

   </details>

3. What will the following code print? Rewrite the last four lines using a `for` loop.

   ```python
   A = [1, 2, 3, 4]
   B = [11, 12, 13, 14, 15]
   A[0] = A[0] + B[1]
   A[1] = A[1] + B[2]
   A[2] = A[2] + B[3]
   A[3] = A[3] + B[4]
   print(A)
   ```

   <details><summary>Answer</summary>

   `[13, 15, 17, 19]` is printed.

   ```python
   A = [1, 2, 3, 4]
   B = [11, 12, 13, 14, 15]
   for i in range(4):
     A[i] = A[i] + B[i+1]
   print(A)
   ```

   </details>

4. What will the following code print? Rewrite the last four lines using a `for` loop.

   ```python
   A = [11, 12, 13, 14, 15]
   A[0] = A[0] + A[1]
   A[1] = A[1] + A[2]
   A[2] = A[2] + A[3]
   A[3] = A[3] + A[4]
   print(A)
   ```

   <details><summary>Answer</summary>

   `[23, 25, 27, 29, 15]` is printed.

   ```python
   A = [11, 12, 13, 14, 15]
   for i in range(4):
     A[i] = A[i] + A[i+1]
   print(A)
   ```

   </details>

5. Write a `for` loop that adds all of the elements in a list of arbitrary length. Do not use the `sum` function.

   <details><summary>Answer</summary>

   Without a `for` loop, an algorithm is

   ```python
   A = [11,12,13,14]
   s = A[0] # s is sum variable
   s = s + A[1]
   s = s + A[2]
   s = s + A[3]
   ```

   ```python
   A = [11,12,13,14]
   s = 0 # sum variable
   for i in range(len(A)):
     s = s + A[i]
   print(s)
   ```

   </details>

6. Rewrite the repeated lines with `append` using a `for` loop.

   ```python
   A = [11, 12, 13, 14]
   B = [20, 21, 22, 23]
   C = []
   C.append(A[1] + B[0])
   C.append(A[2] + B[1])
   C.append(A[3] + B[2])
   print(C)
   ```

   <details><summary>Answer</summary>

   ```python
   A = [11, 12, 13, 14]
   B = [20, 21, 22, 23]
   C = []
   for i in range(0, 3): # or for in [0, 1, 2]
     C.append(A[i+1] + B[i])
   print(C)
   ```

   </details>

7. Create the list `A = [9, 10, 11, 12]` using a `for` loop.

   <details><summary>Answer</summary>

   ```python
   A = []
   for i in range(0, 4):
     A.append(i + 9)
   print(A)
   ```

   or

   ```python
   A = []
   for i in range(9, 13):
     A.append(i)
   print(A)
   ```

   </details>

8. Create the list `A = [9, 12, 15, 18, 21, 24]` using a `for` loop.

   <details><summary>Answer</summary>

   ```python
   A = []
   for i in range(9, 25, 3):
     A.append(i)
   print(A)
   ```

   </details>

9. Create the list `A = [9, 6, 3, 0]` using a `for` loop.

   <details><summary>Answer</summary>

   ```python
   A = []
   for i in range(0, 4):
     A.append(9-i*3)
   print(A)
   ```

   or

   ```python
   A = []
   for i in range(9, -1, -3):
     A.append(i)
   print(A)
   ```

   </details>

10. Write a `for` loop that computes the sum of the squares of all elements in a list.  For example, if the list is `[1,2,3,4,5]`, the sum should be 1 + 4 + 9 + 16 + 25 = 55.  Do not use the functions `sum` function or functions from external libraries (i.e., no `import` statements).

11. Modify problem 9 in the Basic `for` section so that it stores the values of `b` in a list named `b_list`. When the loop is finished, print `b_list`.

12. What will the following code print?

   ```python-raw
   A = [1, 2, 3, 4]
   for i in A[1:3]:
     print(i)
   ```

# `range`

The notation

```python
for i in [0, 1, 2, 3, 4]:
```

is acceptable, but most often instead of specifying a list of values for the index variable, the `range` function is used. This is especially useful when the list would need to be very long.

For example, instead of writing:

```python
for i in [0,1,2,3,4,5,6,7,8,9]:
```

we can write:

```python
for i in range(10):
```

which is read, "Start at `0` and increment in steps of `1`. Stop at `10-1`.".

The range function can be used to start counting at a number other than zero and can also be used to count in steps. The syntax options are

```python
# Begin at 0 and count up by 1; end before stop
range(stop)

# Begin at start and count up by 1; end before stop
range(start, stop)

# Begin at start and add step each time; end before stop
range(start, stop, step)
```

The range function can be used to generate a list of numbers:

```python
list(range(5))        # [0, 1, 2, 3, 4]
list(range(2, 6))     # [2, 3, 4, 5]
list(range(1, 10, 2)) # [1, 3, 5, 7, 9]
list(range(9, 0, -2)) # [9, 7, 5, 3, 1]
```

If the given values for `start`, `stop`, and `step` are such that the sequence cannot progress towards `stop`, the range will be empty.

```python
list(range(5, 0, 1))  # []
list(range(0, 5, -1)) # []
```

The `list()` function converts the output of `range`, which is an "iterable", into a `list`.

## Examples

1. What will the following code print?

   ```python-run
   for i in range(3): # range(3) -> [0, 1, 2]
     print(f"i = {i}")
   ```

   <details><summary>Answer</summary>

   The notation `->` means results in iteration over the specified sequence.

   ```text
   i = 0
   i = 1
   i = 2
   ```

   </details>

2. What will the following code print?

   ```python-run
   for i in range(3, 6): # range(3, 6) -> [3, 4, 5]
     print(f"i = {i}")
   ```

   <details><summary>Answer</summary>

   ```text
   i = 3
   i = 4
   i = 5
   ```

   </details>

3. What will the following code print?

   ```python-run
   for i in range(3, 9, 2):
     print(f"i = {i}")
   ```

   <details><summary>Answer</summary>

   ```text
   i = 3
   i = 5
   i = 7
   ```

   </details>

4. What will the following code print?

   ```python-run
   for i in range(9, 0, -2):
     print(f"i = {i}")
   ```

   <details><summary>Answer</summary>

   ```text
   i = 9
   i = 7
   i = 5
   i = 3
   i = 1
   ```

   </details>

## Problems

1. What will the following code print?

   ```python-run
   for i in range(3):
     print(f"i = {i}")
   ```

2. What will the following code print?

   ```python-run
   for i in range(3, 6, 1):
     print(f"i = {i}")
   ```

3. What will the following code print?

   ```python-run
   for i in range(1, 10, 2):
     print(f"i = {i}")
   ```

4. What will the following code print?

   ```python-run
   for i in range(100, 0, -10):
     print(f"i = {i}")
   ```

# `while`

A second way of looping uses the `while` statement.  The loop executes as long as the `test` condition is true. The general syntax is

```python
while test:
  Commands
```

The following program prints "Here" indefinitely.

```python
while True:
  print("Here")
```

A common pattern with `while` loops is to use a counter variable. The counter variable is initialized before the loop and updated inside the loop. The program

```python-run
i = 0
while i < 3:
  print(f"i = {i}")
  i = i + 1
```

prints

```text
i = 0
i = 1
i = 2
```

Written without the `while` loop, an equivalent program is

```python-run
i = 0
if i < 3:
  print(f"i = {i}")
  i = i + 1 # i is now 1

if i < 3:
  print(f"i = {i}")
  i = i + 1 # i is now 2

if i < 3:
  print(f"i = {i}")
  i = i + 1 # i is now 3

if i < 3: # i < 3 is False, so the block will not execute
  print(f"i = {i}")
  i = i + 1 # i is now 4
```

## Examples

1. Rewrite the repeated commands using a `while` loop.

   ```python-run
   b = 1.0
   b = b + b*0.1
   b = b + b*0.1
   b = b + b*0.1
   b = b + b*0.1
   print(f"b = {b}")
   ```

   <details><summary>Answer</summary>

   With a `while` loop, we need the stopping condition to be based on something that changes in the loop. We don't know the value of `b` that we want to stop at. However, we know that the line `b = b + b*0.1` needs to be executed four times. We can count the number of times this statement is executed using the following technique:

   ```python-run
   b = 1.0
   i = 0    # Counter variable
   while i < 4:
      b = b + b*0.1
      i = i + 1      # Increment counter
   print(f"b = {b}")
   ```

   </details>

2. Write an equivalent program without a `while` loop.

   ```python
   i = 0
   P = 100
   while (P < 2):
     P = 1.1*P
     i = i+1
   print("Final value of P =", P)
   print("Final value of i =", i)
   ```

3. Rewrite the following using a `while` loop.

   ```python-run
   A = []
   for i in [2,3,4,5]:
     A.append(i)
   print(A)
   ```

   <details><summary>Answer</summary>

   ```python-run
   A = []
   i = 2
   while i <= 5:
     A.append(i)
     i = i + 1
   print(A)
   ```

   </details>

4. Rewrite the following using a `while` loop.

   ```python-run
   for i in range(3, 9, 2):
     print(f"i = {i}")
   ```

   <details><summary>Answer</summary>

   ```python-run
   i = 3
   while i < 9:
     print(f"i = {i}")
     i = i + 2
   ```

   </details>

## Problems

1. Rewrite the following using a `while` loop.

   ```python-run
   b = 1.0
   b = b + b*0.1
   b = b + b*0.1
   b = b + b*0.1
   b = b + b*0.1
   print(f"b = {b}")
   ```

2. Rewrite the following using a `while` loop.

   ```python-run
   A = []
   for i in [0, 1, 2, 3, 4]:
     A.append(i**2)
   print(A)
   ```

3. Rewrite the following using a `while` loop.

   ```python-run
   for i in range(5):
     print(f"i = {i}")
   ```

   <details><summary>Answer</summary>

   ```python-run
   i = 0
   while i < 5:
     print(f"i = {i}")
     i = i + 1
   ```

   </details>

# `break`

The `break` command can be used to terminate the execution of a `while` or `for` loop. In the following program, the value of `i` is checked before it is printed. When `i > 4`, the loop ends. The program prints the numbers 0 through 4, then prints `Done with loop`.

```python
for i in range(100):
  if i > 4:
    break
  print(i)
print("Done with loop")
```

The result is that the following is displayed.

```python
0
1
2
3
4
Done with loop
```

## Problems

# `continue`

The continue statement can be used to block the execution of code that follows it in the body of a `for` or `while` loop. For example

```python
for i in range(10):
  if i < 5:
    continue # Don't execute following lines if i < 5
  print(i)
```

The result is that the following is displayed.

```python
5
6
7
8
9
```
