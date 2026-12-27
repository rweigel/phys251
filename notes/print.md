```mdextension
Title: The `print()` function
```

The function `print()` takes an argument and displays it on the screen (or "in the console/terminal window" or "to standard out").

In the following code blocks,

* comments about the print statement are shown in parentheses after a `#`
* what is printed to the screen is shown after a `#` at the start of a line

In Python, the `#` is called a "comment character"; everything after a `#` is ignored. (There are exceptions -- for example, when a `#` is in a string.)

On this page, clicking the play button will exceute the code in a Python interpreter and stdandard out will appear below the code. To modify code, click anywhere in the code.

# Basic Usage

## Examples

Printing a number

```python-run
print(1.0)
# 1.0

z = 2.0 # (Assign the value of 2.0 to a variable named z)
print(z)
# 2.0
```

Printing a list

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

1. Write one or more commands that results in the following being displayed:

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
   She said "Hello"
   ```

   \vspace{1in}

5. This program contains a syntax error. Rewrite it so that it displays `Hello, world`.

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

A [f-string](https://docs.python.org/3/tutorial/inputoutput.html) is a formatted string. It allows you to create a string with values stored in variables.

Reference: [Real Python](https://realpython.com/python-f-strings/)

## Examples

Works, but no reason to use:

```python-run
print(f"Here is a value: {1.0}")
# Here is a value: 1.0

print(f'Here is a value: {1.0}') # (Use ' instead of ")
# Here is a value: 1.0
```

More common usage: print the value of a previously assigned variable

```python-run
z = 2.0
print(f"The value of z is {z}")
# The value of z is 2.0
```

f-strings support "format specifiers". In the following, the `:.2f` means print the number associated with `z` rounded to two decimal places.

```python-run
z = 3.1415926
print(f"The value of z is {z:.2f}")
# The value of z is 3.14
```

```python-run
z = [1, 2]
print(f"The value of z is {z}")
# The value of z is [1, 2]
```

## Problems

1. Add a print statement using an f-string that prints `q = 123`.

   ```python-run
   q = 123
   # Add your print statement here
   ```

   \vspace{2em}

   If you modify the first line to be `q = 456` and execute, you should see `q = 456` printed.

2. Add a print statement so that

   `z = 2; z^3 = 2*2*2 = 8`

   is printed. If the line `z = 2` is changed to `z = 3`, it should print

   `z = 3; z^3 = 3*3*3 = 27`

   without needing to modify your print statement.

   ```python-run
   z = 2
   # Add print statement here
   ```

3. Syntax error: Fix this program so that it prints `The value of z is [1, 2]`

   ```python-run
   z = [1, 2]
   print(f"The value of z is z")
   ```

4. Syntax error: Fix this program so that it prints `The value of z is [1, 2]`

   ```python-run
   z = [1, 2]
   print("The value of z is {z}")
   ```

5. Write exactly what is displayed when this program is executed.

   ```python-run
   q = 12
   print(f"q = {q}")
   print("q = {q}")
   q = 7
   print(f"q = {q}")
   ```

   \vspace{1in}

6. Add one print statement using an f-string so that the program displays `The measurements are [3, 6]`. Your statement must use `measurements`.

   ```python-run
   measurements = [3, 6]
   # Add your print statement here
   ```

   \vspace{1in}

7. This program runs, but it does not display the desired output of `The value of z is 8.0`. Correct only the print statement, using an f-string that includes the value stored in `z`.

   ```python-run
   z = 8.0
   print("The value of z is z")
   ```

   \vspace{1in}

8. In the following program, identify the function name, the function argument, the variable receiving an assignment, and the comment.

   ```python-run
   message = "Ready"
   print(message) # Display the message
   ```

   \vspace{1in}
