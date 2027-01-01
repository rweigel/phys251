```mdextension
Title: Advanced `list` Operations
```

# Mutli-Dimensional Lists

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

# Syntactic Sugar

Syntactic sugar is a term used for shorthand notation for common operations. Like sugar, use sparingly (code that is too terse or clever can be difficult to read).

As a general rule, it is better to be explicit.

The defaults below apply to positive steps. With a negative step, an omitted start begins at the last element, and an omitted stop lets the slice continue through index 0. If the step is omitted, it defaults to 1.

```python
# No start given; start = 0 assumed
listvar[:stop:step]

# No stop given; stop = len(listvar) assumed
listvar[start::step]

# start = 0, stop = len(listvar) assumed
listvar[::step]

# start = 0, stop = len(listvar), step = 1 assumed
listvar[::]
```

## Examples

1. 

   ```python
   a = [11, 12, 13, 14]
   a[:2:1] # [11, 12]
   a[2::1] # [13, 14]
   a[::2]  # [11, 13]
   ```

## Problems

Both of the following statements produce the same list on the right-hand side of the equal sign. Which is more explicit, A. or B.

1. 

   ```python-run
   a = [99, 98, 97, 96]

   # A.
   print(f"a[0:2:] = {a[0:2:]}")

   # B.
   print(f"a[0:2] = {a[0:2]}")
   ```

2. 
   ```python-run
   a = [99, 98, 97, 96]

   # A.
   print(f"a[::] = {a[::]}")

   # B.
   print(f"a = {a}")
   ```

3. Create a very confusing statement that uses syntactic sugar.

## Concatenation

```python
a = [0, 11]
b = [22, 33]
c = a + b  # c = [0, 11, 22, 33]
```

## `copy`

`b = a.copy()` and `b = a[:]` make a new list but share its elements. This is called a **shallow copy**. For a list of numbers, replacing an entry in `b` leaves `a` unchanged:

```python-run
a = [0, 11, 22]
b = a.copy()
b[0] = 99
print(a)  # [0, 11, 22]
print(b)  # [99, 11, 22]
```

A less common case is a list containing something that can change in place (a *mutable* object), such as another list or a dictionary. Here `a[0]` and `b[0]` refer to the same inner list:

```python-run
a = [[0, 11], 22]
b = a.copy()
b[0][1] = 99  # Change the shared inner list
b[1] = 33     # Replace an element only in b
print(a)  # [[0, 99], 22]
print(b)  # [[0, 99], 33]
```

With `b = copy.deepcopy(a)` instead, the inner list would also be copied, so `a` would stay `[[0, 11], 22]`.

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

`a.insert(99, -7)` means insert `-7` before the 99th element in `a`. This does not make sense because `a` has only four elements, but Python allows it.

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

