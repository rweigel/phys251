```mdextension
Title: The `print` function
```

The `print` function takes one or more arguments and displays them on the screen (or "in the console/terminal window" or "to standard out").

In the following code blocks,

* comments about the print statement are shown in parentheses after a `#`
* what is printed to the screen is shown after a `#` at the start of a line

In Python, `#` is called a "comment character"; everything on the line after a `#` is ignored by the Python interpreter. (There are exceptions -- for example, when a `#` is in a string; see examples.)

# Basic Usage

## Examples

Printing a number

```python-run
print(1.0)
# 1.0

z = 2.0
print(z)
# 2.0
```

Printing a [list](lists.html)

```python-run
print([1, 2]) # (The values 1 and 2 are stored in a list)
# [1, 2]

z = [1, 2] # (Assign the list [1, 2] to a variable named z)
print(z)
# [1, 2]
```

Printing a string using double quotes

```python-run
print("I said 'Hello'") # (Print a string)
# I said 'Hello'

z = "I said 'Hello'"
print(z)
# I said 'Hello'
```

\newpage

Printing a string using single quotes

```python-run
print('I said "Hello"') # (Print a string)
# I said "Hello"

z = 'I said "Hello"'
print(z)
# I said "Hello"
```

Printing multiple variables

```python-run
a = 123
b = 345
c = [6, 7]
print(a, b, c) # print() can take more than one argument
# 123 345 [6, 7]
```

Printing a string with a `#`

```python-run
print("A # in a string")
# A # in a string
```

## Problems

1. Write one or more commands that result in the following being displayed:

   ```text
   123
   Hello, world
   Hello, "world"
   ```

   \vspace{1in}

2. Repeat 1., but do it with a different sequence of commands.

   \vspace{1in}


3. Write exactly what is displayed when this program is executed.

   ```python-run
   print(3.0)
   z = [4, 5]
   print(z)
   print("z")
   # print("Finished")
   ```

   \vspace{1in}

4. Write one or more commands that display the following exactly. Use a variable to store the list before printing it.

   ```text
   [2, 4]
   You say goodbye and I say hello
   ```

   \vspace{1in}

5. This program has a syntax error. Rewrite it so that it displays `Hello, world`.

   ```python-run
   message = "Hello, world
   print(message)
   ```

   \vspace{1in}


6. Write exactly what is displayed when this program is executed.

   ```python-run
   u = 67
   v = "is"
   w = "a"
   x = "meme"
   print(u, v, w, x)
   ```

   \vspace{1in}

%\newpage

# f-strings

An f-string is a formatted string. Python evaluates expressions inside braces and inserts their values into the string.

References:
* [Real Python](https://realpython.com/python-f-strings/)
* [python.org](https://docs.python.org/3/tutorial/inputoutput.html)
## Examples

Print the value of a previously assigned variable

```python-run
z = 2.0
print(f"The value of z is {z}")
# The value of z is 2.0
```

If you change the value of `z` and re-run the program, you will get a different result without needing to change the print statement.

Other data types such as lists can be used:

```python-run
z = [1, 2]
print(f"The value of z is {z}")
# The value of z is [1, 2]
```

f-strings support "format specifiers". In the following, the `:.2f` means print the number associated with `z` rounded to two decimal places.

```python-run
z = 3.1415926
print(f"The value of z is {z:.2f}")
# The value of z is 3.14
```

## Problems

1. Add a print statement using an f-string that prints `q = 123`.

   ```python-run
   q = 123
   # Add your print statement here
   ```

   \vspace{2em}

   If you modify the first line to be `q = 456` and execute, you should see `q = 456` printed without needing to modify your added print statement.

2. This program runs, but the prints the wrong text. Fix it so that it prints `The value of z is [1, 2]`.

   ```python-run
   z = [1, 2]
   print(f"The value of z is z")
   ```

3. This program runs, but it prints the wrong text. Fix it so that it prints `The value of z is [1, 2]`.

   ```python-run
   z = [1, 2]
   print("The value of z is {z}")
   ```

4. Write exactly what is displayed when this program is executed.

   ```python-run
   q = 12
   print(f"q = {q}")
   print("q = {q}")
   q = 7
   print(f"q = {q}")
   ```

   \vspace{1in}

5. Add a print statement using an f-string so that the program displays `The measurements are [3, 6]`. Your statement must use `measurements`.

   ```python-run
   measurements = [3, 6]
   # Add your print statement here
   ```

   \vspace{1in}

6. This program runs, but it does not display the desired output of `The value of z is 8.0`. Correct only the print statement, using an f-string that includes the value stored in `z`.

   ```python-run
   z = 8.0
   print("The value of z is z")
   ```

   \vspace{1in}

7. In the following program, identify the function name, the function argument, the variable receiving an assignment, and the comment.

   ```python
   message = "Ready"
   print(message) # Display the message
   ```

   \vspace{1in}
