# Python Slicing — Detailed Notes

## Table of Contents

1. [What is Slicing?](#what-is-slicing)
2. [Basic Syntax — `[start:stop]`](#basic-syntax---startstop)
3. [Extended Syntax — `[start:stop:step]`](#extended-syntax---startstopstep)
4. [`:` vs `::` — Key Differences](#-vs---key-differences)
5. [Negative Indexing](#negative-indexing)
6. [Negative Step (Reversing)](#negative-step-reversing)
7. [Omitting Values](#omitting-values)
8. [Slicing Different Data Types](#slicing-different-data-types)
   - [Lists](#lists)
   - [Tuples](#tuples)
   - [Strings](#strings)
9. [Common Use Cases &amp; Patterns](#common-use-cases--patterns)
10. [Edge Cases &amp; Pitfalls](#edge-cases--pitfalls)
11. [Practice Exercises](#practice-exercises)

---

## What is Slicing?

Slicing is a Python feature that lets you extract a **portion** (sub-sequence) of a sequence type such as a **list**, **tuple**, **string**, or **range**.

Instead of looping through indices manually, you write a compact expression like:

```python
my_list[1:5]    # elements at index 1, 2, 3, 4
my_list[::2]    # every second element
my_list[::-1]   # reversed copy
```

Internally, Python converts slice notation into a **slice object**: `slice(start, stop, step)`.

```python
s = slice(1, 5, 2)
my_list[s]   # same as my_list[1:5:2]
```

---

## Basic Syntax — `[start:stop]`

The simplest form uses **one colon**:

```
sequence[start:stop]
```

- `start` — the index at which to begin (inclusive). Defaults to `0`.
- `stop` — the index at which to end (**exclusive**). Defaults to `len(sequence)`.

### Examples

```python
nums = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]

nums[2:6]   # → [2, 3, 4, 5]    (indices 2, 3, 4, 5)
nums[:4]    # → [0, 1, 2, 3]    (start defaults to 0)
nums[6:]    # → [6, 7, 8, 9]    (stop defaults to end)
nums[:]     # → [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]  (full shallow copy)
```

---

## Extended Syntax — `[start:stop:step]`

The extended form uses **two colons** to include a **step** value:

```
sequence[start:stop:step]
```

- `step` — the increment between each index in the slice. Defaults to `1`.

### Examples

```python
nums[::2]      # → [0, 2, 4, 6, 8]     every 2nd element
nums[1::2]     # → [1, 3, 5, 7, 9]     every 2nd, starting at 1
nums[2:8:3]    # → [2, 5]              start=2, stop=8, step=3
nums[::3]      # → [0, 3, 6, 9]        every 3rd element
```

---

## `:` vs `::` — Key Differences

| Aspect                 | `:` (one colon)           | `::` (two colons)                    |
| ---------------------- | --------------------------- | -------------------------------------- |
| **Components**   | `[start:stop]`            | `[start:stop:step]`                  |
| **Controls**     | Start and stop indices only | Start, stop, **and** step        |
| **Default step** | Always `1`                | Explicitly set (or `1` if omitted)   |
| **Use case**     | Basic range selection       | Skipping, reversing, advanced patterns |

### Visual Comparison

```python
data = ['a', 'b', 'c', 'd', 'e', 'f', 'g', 'h']

# One colon — just a range
data[2:6]      # → ['c', 'd', 'e', 'f']

# Two colons — range with step
data[2:6:2]    # → ['c', 'e']           (every 2nd in range)
data[::2]      # → ['a', 'c', 'e', 'g'] (every 2nd in whole list)
data[::-1]     # → ['h', 'g', 'f', 'e', 'd', 'c', 'b', 'a'] (reverse)
```

---

## Negative Indexing

Python allows **negative indices**, which count from the end of the sequence.

| Index | -10 | -9 | -8 | -7 | -6 | -5 | -4 | -3 | -2 | -1 |
| ----- | --- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| Value | 0   | 1  | 2  | 3  | 4  | 5  | 6  | 7  | 8  | 9  |

### Examples

```python
nums[-1]       # → 9           last element
nums[-3:-1]    # → [7, 8]      from 3rd-last to 2nd-last (exclusive)
nums[-5:]      # → [5, 6, 7, 8, 9]   last five elements
nums[:-2]      # → [0, 1, 2, 3, 4, 5, 6, 7]   all except last two
nums[-7:-2:2]  # → [3, 5, 7]   start=-7, stop=-2, step=2
```

---

## Negative Step (Reversing)

When `step` is **negative**, slicing moves **backward** through the sequence.

### Rules for negative step

- `start` should be greater than `stop` (because you're moving backward).
- If omitted, `start` defaults to `-1` (the last element).
- If omitted, `stop` defaults to the beginning (`-len-1` conceptually).

### Deep Dive: How `[::-1]` Works

The expression `nums[::-1]` is the most common way to reverse a sequence. Let's trace exactly what happens:

```
nums[ start : stop  : step ]
```

| Component | What you write | What Python uses when step is **negative** |
|-----------|---------------|-------------------------------------------|
| `start` | omitted | defaults to `-1` (the last element) |
| `stop` | omitted | defaults to `-len(nums)-1` (before the first element) |
| `step` | `-1` | move **backward** one index at a time |

#### Step-by-step walkthrough

```python
nums = [10, 20, 30, 40, 50]
```

With `step = -1`, slicing proceeds **backward**:

| Step | Current index | Value accessed | Next index |
|------|--------------|----------------|------------|
| 1 | `-1` (default start) | `50` | `-1 - 1 = -2` |
| 2 | `-2` | `40` | `-2 - 1 = -3` |
| 3 | `-3` | `30` | `-3 - 1 = -4` |
| 4 | `-4` | `20` | `-4 - 1 = -5` |
| 5 | `-5` | `10` | `-5 - 1 = -6` |
| 6 | `-6` | — stop — `-6` is before `-5` (the first element), so slicing ends |

**Result**: `[50, 40, 30, 20, 10]`

#### Visualizing the movement

```mermaid
graph LR
    subgraph nums
        direction LR
        I0["0: 10"] --> I1["1: 20"]
        I1 --> I2["2: 30"]
        I2 --> I3["3: 40"]
        I3 --> I4["4: 50"]
    end
    subgraph "nums[::-1]"
        direction LR
        R4["4: 50"] --> R3["3: 40"]
        R3 --> R2["2: 30"]
        R2 --> R1["1: 20"]
        R1 --> R0["0: 10"]
    end
```

A **positive step** walks left→right (forward). A **negative step** walks right→left (backward).

#### Key rules for negative step

| Rule | Explanation |
|------|-------------|
| **Default `start`** | Becomes `-1` (the last element) |
| **Default `stop`** | Becomes `-len-1` (before the first element) |
| **Direction** | Moves from higher indices toward lower indices |
| **Stop is exclusive** | Stops *before* reaching the `stop` index |

```python
nums[::-1]      # → [50, 40, 30, 20, 10]    full reverse
nums[::-2]      # → [50, 30, 10]            reverse, every 2nd
nums[3::-1]     # → [40, 30, 20, 10]        reverse from index 3 to beginning
nums[3:0:-1]    # → [40, 30, 20]            reverse from 3 down to (not incl) 0
```

### More Examples

```python
nums = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]

nums[::-1]      # → [9, 8, 7, 6, 5, 4, 3, 2, 1, 0]   full reverse
nums[::-2]      # → [9, 7, 5, 3, 1]                   reverse, every 2nd
nums[7:2:-1]    # → [7, 6, 5, 4, 3]                   from 7 down to (not incl) 2
nums[7:2:-2]    # → [7, 5, 3]                         same, every 2nd
nums[-2:-8:-1]  # → [8, 7, 6, 5, 4, 3]               negative indices, reversed
```

### Common Mistake

```python
nums[2:7:-1]    # → []   WRONG! start < stop with negative step = empty
```

When `step` is negative, `start` **must** be greater than `stop`, or the result is empty.

---

## Omitting Values

| Expression      | Meaning        | Default for `start` | Default for `stop` | Default for `step` |
| --------------- | -------------- | --------------------- | -------------------- | -------------------- |
| `seq[:]`      | Full copy      | `0`                 | `len(seq)`         | `1`                |
| `seq[::]`     | Full copy      | `0`                 | `len(seq)`         | `1`                |
| `seq[:stop]`  | From beginning | `0`                 | —                   | `1`                |
| `seq[start:]` | To the end     | —                    | `len(seq)`         | `1`                |
| `seq[::step]` | Every step-th  | `0`                 | `len(seq)`         | —                   |
| `seq[::-1]`   | Reverse        | `-1`                | `-len-1`           | `-1`               |

### Key Insight

When `step` is **positive**:

- Omitted `start` → `0`
- Omitted `stop` → `len(seq)`

When `step` is **negative**:

- Omitted `start` → `-1` (last element)
- Omitted `stop` → `-len(seq)-1` (before the first element)

---

## Slicing Different Data Types

### Lists

Returns a **new list** (shallow copy of the sliced portion).

```python
nums = [0, 1, 2, 3, 4]
sliced = nums[1:4]   # → [1, 2, 3]
```

### Tuples

Returns a **new tuple**.

```python
t = (10, 20, 30, 40, 50)
t[1:4]      # → (20, 30, 40)
t[::-1]     # → (50, 40, 30, 20, 10)
```

### Strings

Returns a **new string**.

```python
text = "Python"
text[0:4]    # → "Pyth"
text[::-1]   # → "nohtyP"
text[::2]    # → "Pto"
```

---

## Common Use Cases & Patterns

### 1. Getting a copy of a list

```python
copy = original[:]      # shallow copy (preferred over .copy())
```

### 2. Reversing a sequence

```python
reversed_list = my_list[::-1]
reversed_str = "hello"[::-1]   # → "olleh"
```

### 3. Every nth element

```python
every_third = nums[::3]       # → [0, 3, 6, 9]
```

### 4. Removing first / last n elements

```python
without_first = nums[1:]      # → [1, 2, 3, ..., 9]
without_last  = nums[:-1]     # → [0, 1, 2, ..., 8]
without_both  = nums[1:-1]    # → [1, 2, 3, ..., 8]
```

### 5. Palindrome check

```python
def is_palindrome(s):
    return s == s[::-1]

is_palindrome("racecar")  # → True
is_palindrome("hello")    # → False
```

### 6. Alternating elements

```python
even_positions = nums[::2]    # → [0, 2, 4, 6, 8]
odd_positions  = nums[1::2]   # → [1, 3, 5, 7, 9]
```

### 7. Extracting the middle of a sequence

```python
mid = len(nums) // 2
middle_three = nums[mid-1:mid+2]   # 3 elements around the middle
```

---

## Edge Cases & Pitfalls

### Empty slices

```python
nums[20:30]    # → []     indices out of range → empty list (no error!)
nums[5:2]      # → []     start > stop with positive step → empty
nums[2:5:-1]   # → []     start < stop with negative step → empty
```

### Out-of-range indices

Python slicing **does not raise an error** for out-of-range indices — it silently returns as much as it can.

```python
nums[0:100]    # → [0, 1, 2, ..., 9]    (clamps to len)
nums[-100:5]   # → [0, 1, 2, 3, 4]      (clamps to 0)
```

### Step of zero

```python
nums[::0]      # → ValueError: slice step cannot be zero
```

### Assignment via slice

Slicing on the **left side of an assignment** replaces the sliced portion **in-place** (only works with mutable sequences like lists).

```python
nums = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
nums[2:5] = [20, 30, 40]     # → [0, 1, 20, 30, 40, 5, 6, 7, 8, 9]
nums[::2] = [0, 0, 0, 0, 0]  # replace every 2nd element
```

The assigned iterable must have the **same length** as the slice when using a non-`1` step.

```python
nums[::2] = [99, 99]          # → ValueError: attempt to assign sequence of size 2 to extended slice of size 5
```

### Slicing creates a copy

```python
a = [1, 2, 3]
b = a[:]         # b is a new list
b[0] = 99
print(a)         # → [1, 2, 3]   (a is unchanged)
```

But it's a **shallow copy** — nested objects are shared:

```python
a = [[1, 2], [3, 4]]
b = a[:]
b[0][0] = 99
print(a)         # → [[99, 2], [3, 4]]   (nested list affected)
```

---

## Practice Exercises

Try these to test your understanding:

```python
data = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
```

1. Get the first 4 elements → `data[___]`
2. Get the last 3 elements → `data[___]`
3. Get elements at even indices → `data[___]`
4. Reverse the list → `data[___]`
5. Get `[3, 5, 7]` → `data[___]`
6. Get `[8, 6, 4, 2]` → `data[___]`
7. Get every 3rd element starting from index 1 → `data[___]`
8. Get the whole list except first and last → `data[___]`
9. Get `[9, 7, 5, 3, 1]` → `data[___]`
10. Get `[0, 0, 0, 0, 0]` using slice assignment → `data[___] = [0, 0, 0, 0, 0]`

<details>
<summary>Click for answers</summary>

1. `data[:4]`
2. `data[-3:]`
3. `data[::2]`
4. `data[::-1]`
5. `data[3:8:2]`
6. `data[-2::-2]` or `data[8:1:-2]`
7. `data[1::3]`
8. `data[1:-1]`
9. `data[-1::-2]` or `data[9::-2]`
10. `data[::2] = [0, 0, 0, 0, 0]`

</details>

---

## Quick Reference Card

```
sequence[start : stop : step]
     ↑         ↑       ↑     ↑
     |         |       |     └── step (default: 1)
     |         |       └──────── second colon introduces step
     |         └──────────────── stop (exclusive)
     └────────────────────────── start (inclusive)

Positive step → forward direction (start < stop)
Negative step → backward direction (start > stop)

Omitted positive step:
  start = 0, stop = len(seq)

Omitted negative step:
  start = -1, stop = -len(seq)-1
```
