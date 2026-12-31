```mdextension
Title: lists
```

Sections marked with $^*$ are optional and will not be covered on quizzes.

A fundamental data structure in Python is the **list**. A list can store heterogeneous elements (elements with different [data types](notes/data-types.md)). In this course, we lists will primarily be used for storing numbers.

The syntax is

```python
a = [1, 2, 5]         # Stores all ints
b = [1, 'hello', 2.2] # Stores an int, str, and float
```

Adding a space after a comma is a common convention in Python programs. It is not needed, but you should get in the habit of using this convention. People and code "linters" (grammar and spell checkers for code) will complain otherwise.

To determine how many elements are in a list, use the `len()` function, which returns an integer, e.g.,

```python
a = [1, 2, 5]
print(len(a))
# 3
```

A related data structure is the **tuple**. Think of it as a list that can't be changed. Instead of being specified with square braces, e.g., `a = [1, 2, 3]`, it is specified with parentheses, e.g., `a = (1, 2, 3)`. A notational nuisance of a tuple is that a single-element tuple must include a trailing comma. That is, `a = (1, )` defines a single-element tuple. Without the comma, `a = (1)` is equivalent to `a = 1`.

# Accessing and Modifying Elements

## Accessing a Single Element

To access a single element in a list, use the notation `listvar[i]`, where `listvar` is the name of a list variable and `i` is an integer.

Python indices are **zero-based** - the first element's address is `0`.

```python-run
a = [0, 11, 22]
print(a[0]) # 0  (1st element in a)
print(a[1]) # 11 (2nd element in a)
print(a[2]) # 22 (3rd element in a)
print(a[3]) # Error. You will make this error many times
print(len(a)) # 3
print(a[len(a)-1]) # 22 (same as a[2])
```

Python allows **index-wrapping** (negative indexing) -- the last element has an index of `-1`.  Larger negative numbers correspond to elements near the start of the array.

I don't recommend ever using a negative index other than using `-1` as a way of of accessing the last element. Reading code with negative indexing takes more effort and there is rarely a benefit.

```python
x = [0, 11, 22]
# Python's view of x:
#    [   0    11,    22,    0,    11,  22]
#    x[-3]  x[-2]  x[-1]  x[0]   x[1]  x[2]
```

```python
a = [0, 11, 22]
a[len(a)-1] # 22 (last element in a)
a[-1]       # 22 (more compact reference to last element)

a[len(a)-2] # 11 (second-to-last element in a)
a[-2]       # 11 (more compact reference to second-to-last element)

a[len(a)-4] # Error
a[-4]       # Error
```

### Problems

1. Print the last element of `b` in two different ways.

   ```python-run
   b = [10, 9, 8, 7, 6]
   ```

2. Generalize the print statement so that if an arbitrary number of elements are added to `a`, the print statement does not need to be changed in order to print the correct result. 

   ```python-run
   c = [0, 1, 2]
   print(f"The last element of c is {c[2]}")
   ```

## Modifying a Single Element

A list element can be modified in the way that you expect.

```python-run
a = [0, 11, 22]

a[0] = 99
print(a)
# [99, 11, 22]

a[1] = 88
print(a)
# [99, 88, 22]

a[5] = 1  # Error b/c a does not have a 6th element.
```

In contrast, if `a` was defined as a tuple, an error would result when we tried to modify one of its elements:

```python-run
a = (0, 11, 22)
a[0] = 99 # Error. Tuples are 'read only' (can be accessed by not modified)
```

### Problems

1. Without modifying the first line, change the last element of `b` to `99` in two different ways.

   ```python-run
   b = [10, 9, 8, 7, 6] # Do not change
   ```

2. Generalize the lines marked `Change` so that if an arbitrary number of elements are added to `a`, print statement will be correct. 

   ```python-run
   c = [0, 1, 2] # Do not change
   c[2] = 99     # Change
   print(f"The last element of c is {c[2]}") # Changed
   ```

## Accessing Multiple Contiguous Elements (slicing)

To access multiple elements in a list, the **colon** notation can be used. In Python, use of the colon operator on a list is referred to as "slicing a list".

The main way of extracting a slice from an array is with the syntax

```python
listvar[start:stop]
```

`start` is inclusive; `stop` is exclusive. Also, `stop` can be larger than `len(listvar)`.

`listvar[start:stop]` returns elements

`start`, `start + 1`, ..., `stop - 1`.

If `stop` is larger than `len(listvar)`

`start`, `start + 1`, ..., `len(listvar) - 1`.


## Examples
1. 

   ```python-run
   a = [0, 11, 22, 33, 44]

   print(f"a[0:1] = {a[0:1]}")
   # stop is exclusive, so 0:1 means from index 0 up to but not including index 1.
   # a[0:1] = [0]

   print(f"a[0:2] = {a[0:2]}")
   # a[0:2] = [0, 11]

   print(f"a[0:10] = {a[0:10]}")
   # a[0:10] = [0, 11, 22, 33, 44]
   # Perhaps unexpected b/c a[10] is an error!
   ```

2. 

   ```python-run
   a = [0, 11, 22, 33, 44]

   print(f"a[1:3] = {a[1:3]}")
   # [11, 22]

   print(f"a[3:5] = {a[3:5]}")
   # [33, 44]
   ```

3. 
   ```python-run
   a = [0, 11, 22, 33, 44]

   print(f"a[3:len(a)] = {a[3:len(a)]}")
   # [33, 44]

   print(f"a[1:1] = {a[1:1]}")
   # []

   print(f"a[0:-1] = {a[0:-1]}")
   # [0, 11, 22, 33]
   ```

4. Print the 1st and 2nd elements of `a` using slicing.

   ```python-run
   a = [0, 11, 22, 33, 44]
   ```

   <details closed>
   <summary>Solution</summary>

   ```python-run
   print(f"a[0:2] = {a[0:2]}")
   # [0, 11]
   ```

   </details>

### Problems

1. Print the 4th and 5th elements of `b` using slicing.

   ```python-run
   b = [1, 2, 3, 4, 5]
   ```

2. All but the last element of `b` using index slicing.

   ```python-run
   b = [1, 2, 3, 4, 5]
   ```


## Modifying Multiple Contiguous Elements

There is not a simple syntax for doing an operation using native Python. That is, setting

```python
# Does not work for lists
a = [0, 11, 22, 33, 44]
a[0:2] = -99 # Set first and second elements to -99
```

The NumPy library allows these types of operations. This will be covered in a later section.

### Problems

State what will be printed. If an error message will be printed, write "error".

1. 

   ```python-run
   b = [10, 9, 8, 7, 6]
   b[0:1] = 99
   print(b)
   ```

2. 

   ```python-run
   b = [10, 9, 8, 7, 6]
   b[4:-1] = 99
   print(b)
   ```

3. 

   ```python-run
   b = [10, 9, 8, 7, 6]
   b[3:-1] = 99
   print(b)
   ```

## Accessing Multiple Non-Contiguous Elements

A list can be subsetted with gaps between selected elements using two colons:

```python
# Extract every step element from start through stop-1
listvar[start:stop:step]
```

```python-run
a = [0, 11, 22, 33, 44]
b = a[0:5:2] # b = [0, 22, 44]
b = a[1:5:1] # same as b = a[1:5]
b = a[1:2:2] # b = [1]
```

If `step` is negative, slicing is done in reverse, e.g.,

```python
a = [0, 11, 22, 33]
b = a[0:4:-1] # b = [33, 22, 11, 0]
b = a[0:4:-2] # b = [33, 11]
```

### Problems

What is printed? Write "error" if an error message will be printed.

1. 

   ```python-run
   a = [0, 10, 100, 1000]

   print(f"a[0:4:1] = {a[0:4:1]}")
   print(f"a[0:4:2] = {a[0:4:2]}")
   print(f"a[0:4:3] = {a[0:4:3]}")
   print(f"a[0:4:4] = {a[0:4:4]}")

   print(f"a[1:1:2] = {a[1:1:2]}")
   print(f"a[1:2:1] = {a[1:2:1]}")

   print(f"a[0:5:1] = {a[0:5:1]}")
   ```

## Syntactic Sugar for Accessing Elements$^*$

Syntactic sugar is a term used for shorthand notation for common operations. Like sugar, use sparingly (code that is too terse and clever can be difficult to read).

```python
listvar[:stop:step]  # No start given; start = 0 assumed
listvar[start::step] # No stop given; stop = len(listvar) assumed
listvar[::step]      # start = 0, stop = len(listvar) assumed
```

```python
a = [11, 12, 13, 14]
a[:2:1] # [11, 12]
a[2::1] # [13, 14]
a[::2]  # [11, 13]
```

# Copy by Value vs. Reference

When a new list variable is defined based on an existing list, changes to the existing list variable will result in changes to the new list. For example,

```python
a = [0, 11, 22, 33, 44]
b = a       # b is a copy-by-reference of a
b[0] = 88
print(b[0]) # b[0] is 88, as expected
a[0] = 99
print(b[0]) # b[0] is 99!
```

Internally, Python stored `b` as a statement "b is the same as a". For very large arrays, this can save memory. For example, if `a` has 10,000 elements and `b=a`, then internally Python only needs to allocate memory for the statement "b is the same as a" instead of actually storing 10,000 new values in memory.

If you don't want a variable to be copied by reference, one can use the notation `b = a.copy()` or more compactly, `b = a[:]` to copy by value:

```python
a = [0, 11, 22, 33, 44]
b = a.copy() # b is a copy-by-value of a
b[0] = 88
print(b[0])  # b[0] is 88
a[0] = 99
print(b[0])  # b[0] is 88
```

# Appending

The `append()` method adds an element to the end of a list "in place" (meaning it modifies the existing list).

```python
a = [1, 2, 3]
a.append(99)
print(a) # [1, 2, 3, 99]
```

A common error is assign a variable to the return value

```python
a = [1, 2, 3]
b = a.append(99) 
print(b) # None
print(a) # [1, 2, 3, 99]
```

and expect `b = [1, 2, 3, 99]`.

`append` can be used to create multi-dimensional lists

```python
a = []             # Create an empty list
a.append([11, 22]) # a = [[11, 22]]
a.append([33, 44]) # a = [[11, 22], [33, 44]]
a[0][0] # 11
a[0][1] # 22
a[1][0] # 33
a[1][1] # 44
```

# Other List Methods$^*$

## `insert`

The `insert` method inserts a value at a specified position in a list. `listvar.insert(i, val)` inserts value `val` before element `i` in `listvar`.

```python
a = [0, 11, 22, 33]
a.insert(1,55) # a = [0, 55, 11, 22, 33]
```

Caution: if the value of `i` is larger than `len(listvar)`, Python assumes you meant `i = len(listvar)`. This can lead to code that runs without error that produces unexpected results.

In the following,

```python
a = [0, 11, 22, 33]
a.insert(99, -7) # a = [0, 11, 22, 33, -7]
```

`a.insert(99,3)` means insert `-7` before the 99th element in `a`. This does not make sense because `a` has only four elements, but Python allows it.

## `reverse`

The `reverse` method reverses the order of elements in a list.

```python
a = [0, 11, 22, 33]
a.reverse() # a = [33, 22, 11 ,0]
```

## ```index```

The `index` method returns the index of the first occurrence of a value in a list.

```python
a = [0, 11, 22, 33]
a.index(22) # 2
```

## ```count```

The `count` method returns the number of occurrences of a value in a list.

```python
a = [0, 11, 22, 33]
a.count(22) # 1
```

## ```sort```

The `sort` method sorts the elements of a list in ascending order.

```python
x = [0, 11, 22, 33]
x.sort() # x = [0, 11, 22, 33]
# Alternative (does not modify x):
#   y = sorted(x)
```

## ```reverse```

The `reverse` method reverses the order of elements in a list.

```python
a = [0, 11, 22, 33]
a.reverse() # a = [33, 22, 11, 0]
```

## ```copy```

The `copy` method creates a shallow copy of a list.

```python
a = [0, 11, 22, 33]
b = a # Copy by reference
a[0] = 99
print(b[0])  # b[0] is 99
```

```python
a = [0, 11, 22, 33]
b = a.copy() # Copy by value
a[0] = 99
print(b[0])  # b[0] is 0
```
