```mdextension
Title: lists
```

A fundamental data structure in Python is the **list**. A list can store heterogeneous elements (elements with different [data types](https://github.com/rweigel/phys251/blob/main/notes/data-types.md)). In this course,  lists will primarily be used for storing numbers.

The syntax is

```python-run
a = [1, 2, 5]         # Stores all ints
b = [1, 'hello', 2.2] # Stores an int, str, and float
```

Adding a space after a comma is a common convention in Python programs. It is not needed, but you should get in the habit of using this convention. People and code "linters" (grammar and spell checkers for code) will complain otherwise.

To determine how many elements are in a list, use the `len()` function, which returns an integer, e.g.,

```python-run
a = [1, 2, 5]
print(len(a))
# 3
```

A related data structure is the **tuple**. Think of it as a list that can't be changed. Instead of being specified with square braces, e.g., `a = [1, 2, 3]`, it is specified with parentheses, e.g., `a = (1, 2, 3)`. A notational nuisance of a tuple is that a single-element tuple must include a trailing comma. That is, `a = (1, )` defines a single-element tuple. Without the comma, `a = (1)` is equivalent to `a = 1`. Another notation oddity is that `a = 1, 2, 3` is equivalent to `a = (1, 2, 3)`.

# Accessing

##  Single Element

To access a single element in a list, use the notation `listvar[i]`, where `listvar` is the name of a list variable and `i` is an integer.

Python indices are **zero-based** - the first element's address is `0`.

```python-run
a = [0, 11, 22]
print(a[0]) # 0  (1st element in a)
print(a[1]) # 11 (2nd element in a)
print(a[2]) # 22 (3rd element in a)

print(len(a)) # 3
print(a[len(a)-1]) # 22 (same as a[2])

print(a[3]) # Error. You will make this error many times
```

Python supports **negative indexing**: `-1` refers to the last element, `-2` to the second-to-last, and so on. An index below `-len(a)` is out of range and raises `IndexError`.

I don't recommend ever using a negative index other than using `-1` as a way of accessing the last element. Reading code with negative indexing takes more effort and there is rarely a benefit.

```python
x = [0, 11, 22]
# Python's view of x:
#    [   0    11,    22,    0,    11,  22]
#    x[-3]  x[-2]  x[-1]  x[0]   x[1]  x[2]
```

### Examples

```python
a = [0, 11, 22]
a[len(a)-1] # 22 (last element in a)
a[-1]       # 22 (more compact reference to last element)

a[len(a)-2] # 11 (second-to-last element in a)
a[-2]       # 11 (more compact reference to second-to-last element)

a[len(a)-4] # 22 because len(a)-4 evaluates to -1
a[-4]       # IndexError: a has only three elements
```

### Problems

1. Print the last element of `b` in two different ways.

   ```python-run
   b = [10, 9, 8, 7, 6]
   ```

2. Generalize the print statement so that if an arbitrary number of elements are added to `a`, the print statement does not need to be changed in order to print the correct result. 

   ```python-run
   a = [0, 1, 2]
   print(f"The last element of a is {a[2]}")
   ```

## Contiguous Elements

To access multiple elements in a list, the **colon** notation can be used. In Python, use of the colon operator on a list is referred to as "slicing a list".

The main way of extracting a slice from an array is with the syntax

```python
listvar[start:stop]
```

* `start` is inclusive
* `stop` is exclusive
* `stop > len(listvar)` is interpreted as `stop = len(listvar)`. I am not joking.

Thus,

`listvar[start:stop]` returns elements

`start`, `start + 1`, ..., `stop - 1`.

If `stop` is larger than `len(listvar)`

`start`, `start + 1`, ..., `len(listvar) - 1`.

Negative stop values are interpreted as `len(listvar) + stop`. For example, `a[0:-1]` returns all elements of `a` except the last one.

If the slice expression selects no elements (e.g., the start index is greater than or equal to the stop index for a positive step), `[]` is returned.

### Examples

1. 

   ```python-run
   a = [0, 11, 22, 33, 44]

   print(f"a[0:1] = {a[0:1]}")
   # a[0:1] = [0]
   # (stop is exclusive, so 0:1 means from index 0 up to
   # but not including index 1.)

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
   a = [0, 11, 22, 33, 44]
   print(f"a[0:2] = {a[0:2]}")
   # [0, 11]
   ```

   </details>

### Problems

1. Print the 4th and 5th elements of `b` using slicing.

   ```python-run
   b = [1, 2, 3, 4, 5]
   ```

2. Print all but the last element of `b` using slicing.

   ```python-run
   b = [1, 2, 3, 4, 5]
   ```

## Non-Contiguous Elements

A list can be subsetted with gaps between selected elements using two colons:

```python
# Start at start and advance by step excluding stop
listvar[start:stop:step]
```

Negative steps are allowed.

### Examples

1. 

   ```python-run
   a = [0, 11, 22, 33, 44]
   b = a[0:5:2] # b = [0, 22, 44]
   b = a[1:5:1] # same as b = a[1:5]
   b = a[1:2:2] # b = [11]
   ```

2. 

   ```python-run
   a = [0, 11, 22, 33]

   # Start at index 3 and go to index 1 in steps of -1.
   b = a[3:0:-1]
   print(b) # [33, 22, 11]

   # Start at index 3 and go to index 1 in steps of -2.
   b = a[3:0:-2]
   print(b) # [33, 11]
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

# Modifying

## Single Element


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
a[0] = 99 # Error. Tuples are 'read only' (can be accessed but not modified)
```

### Problems

1. Without modifying the first line, change the last element of `b` to `99` in two different ways.

   ```python-run
   b = [10, 9, 8, 7, 6] # Do not change
   ```

2. Generalize the lines marked `Change` so that if more elements are appended to `c`, the program still changes its last element to `99` and prints that value.

   ```python-run
   c = [0, 1, 2] # Do not change
   c[2] = 99     # Change
   print(f"The last element of c is {c[2]}") # Change
   ```

## Contiguous Elements

Multiple list values can be modified simultaneously using slicing. For example:

```python
a = [0, 11, 22, 33, 44]
a[0:2] = [-99] * 2  # Same as assigning [-99, -99]
```

A slice assignment requires an iterable on the right, such as a list. A single integer is not iterable, so Python does not repeat it to fill the slice.

```python
a = [0, 11, 22, 33, 44]

# Error. Does not set first and second elements to -99
a[0:2] = -99 
```

The NumPy library allows these types of operations and calls this "broadcasting". This will be covered in a later section.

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


# Aliasing and Copying

`b = a` gives the list pointed to by `a` second name, called an *alias*. If you change an element through either name, you'll see the change through both. Thus, `b` is not a copy of `a`.

```python-run
a = [0, 11, 22]
b = a

# Modify the index 0 element of list pointed to by both a and b
b[0] = 99 
print(a)  # [99, 11, 22]
```

> **General rule:** If you want to change `b` without changing `a`, use `b = copy.deepcopy(a)` after `import copy`. This works for the lists in this course, even if a list contains other lists.

```python
import copy
a = [11, 22]
b = copy.deepcopy(a)
b[0] = 99  # Change the first element in b only
print(a)  # [11, 22]
print(b)  # [99, 22]
```

For a list of numbers or strings, `b = a.copy()` or `b = a[:]` is enough. If you're unsure what the list contains, stick with the general rule. See also [the advanced list page](https://github.com/rweigel/phys251/blob/main/notes/lists-advanced.md#copy).

## Examples

## Problems
