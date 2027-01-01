# DSA Theory & Coding Reference

A complete, growing reference of every Data Structure & Algorithm topic covered in mentorship — concepts, time/space complexity tables, when to use them, common mistakes, and Python & JavaScript coding examples.

## Index
1. [Big-O Complexity](#1-big-o-complexity)
2. [Arrays](#2-arrays)
3. [Strings](#3-strings)
4. [HashMap](#4-hashmap)
5. [HashSet](#5-hashset)
6. [Two Pointers](#6-two-pointers)
7. [Sliding Window](#7-sliding-window)
8. [Prefix Sum](#8-prefix-sum)
9. [Sorting](#9-sorting)
10. [Binary Search](#10-binary-search)
11. [Linked List](#11-linked-list)
12. [Stack](#12-stack)
13. [Queue & Deque](#13-queue--deque)
14. [Basic Recursion](#14-basic-recursion)

---

## 1. Big-O Complexity

### What & Why
**Big-O notation** measures **how the number of operations (time) or extra memory (space) grows as input size `n` grows** — independent of hardware speed. In interviews and LeetCode, a brute-force solution may pass small inputs (`n = 10`) yet hit **Time Limit Exceeded (TLE)** at `n = 10^5`. Big-O lets you predict that before coding.

### The 3 Simplification Rules
1. **Drop constants:** `O(2n) → O(n)` (two sequential loops are still linear).
2. **Keep the dominant term:** `O(n² + n) → O(n²)`.
3. **Different inputs get different variables:** Iterating over `m` rows and `n` columns is `O(m * n)`, **not** `O(n²)`.

### Common Complexities (Fastest → Slowest)

| Big-O | Name | Intuition / Example | Safe `n` in Interviews |
| :--- | :--- | :--- | :--- |
| `O(1)` | Constant | `arr[0]`, math formula, hash lookup | Any `n` |
| `O(log n)` | Logarithmic | Halving search space each step (Binary Search) | `10^9+` |
| `O(n)` | Linear | Single pass through an array of size `n` | `~10^6–10^7` |
| `O(n log n)` | Linearithmic | Efficient sorting (`sorted()`, `.sort()`) | `~10^5–10^6` |
| `O(n²)` | Quadratic | Nested loops checking every pair `(i, j)` | `~10^3` |

### Time vs. Auxiliary Space
- **Time Complexity:** Operations performed relative to `n`.
- **Space Complexity (Auxiliary):** Extra memory allocated by your algorithm (new arrays, hash maps, recursion stack), usually excluding the input itself.

### When to Use Constraints as Clues
- `n <= 100` or `1,000` → Even `O(n²)` passes.
- `n <= 10^5` → `O(n²)` will TLE (`10^10` ops); aim for `O(n)` or `O(n log n)`.

### Common Mistakes
1. Calling every nested loop `O(n²)` (`m × n` is `O(m * n)`; inner loop of constant `10` is `O(n)`).
2. Thinking `for i` + `for j in range(i + 1, n)` is `O(n log n)` — it sums to `n(n - 1)/2`, which is **`O(n²)`**.
3. Forgetting hidden `O(n)` operations (`x in list`, `arr.includes(x)`, `pop(0)`, string `+=` in a loop).

### Coding Examples
**Python (`O(n)` Sequential Loops vs `O(n²)` Pairs)**
```python
def sum_and_max(nums):
    total = 0                  # O(1) space
    for num in nums:           # O(n)
        total += num
    max_val = nums[0]
    for num in nums:           # O(n)
        if num > max_val:
            max_val = num
    return total, max_val      # O(n + n) = O(n) time

def has_duplicate_brute(nums):
    n = len(nums)
    for i in range(n):
        for j in range(i + 1, n):   # n*(n-1)/2 -> O(n²)
            if nums[i] == nums[j]:
                return True
    return False
```

**JavaScript**
```javascript
function sumAndMax(nums) {
  let total = 0;
  for (const num of nums) total += num;
  let maxVal = nums[0];
  for (const num of nums) {
    if (num > maxVal) maxVal = num;
  }
  return [total, maxVal]; // O(n) time, O(1) space
}
```

---

## 2. Arrays

### What & Why
An array stores elements **contiguously** in memory, giving instant **`O(1)`** index access (`start + i * size`). Both Python `list` and JavaScript `Array` are dynamic arrays that resize automatically. The trade-off: inserting or deleting at the front/middle shifts all following elements (`O(n)`).

### Operation Complexities

| Operation | Python | JavaScript | Time |
| :--- | :--- | :--- | :--- |
| Read / write by index | `arr[i]` | `arr[i]` | `O(1)` |
| Append / pop at end | `arr.append(x)` / `arr.pop()` | `arr.push(x)` / `arr.pop()` | `O(1)` amortized |
| Insert / delete at front/middle | `insert(0, x)` / `pop(0)` / `remove(x)` | `unshift(x)` / `shift()` / `splice(i, 1)` | **`O(n)`** |
| Search (unsorted) | `x in arr` | `arr.includes(x)` | **`O(n)`** |
| Slice of length `k` | `arr[l:r]` | `arr.slice(l, r)` | **`O(k)`** *(time & space)* |

### When to Use & Common Patterns
- **In-Place Read/Write Pointer:** Overwrite valid items at `write` (`write <= read`) to modify in `O(1)` extra space.
- **One-Pass Running State:** Track `min_so_far`, `max_so_far`, or running sum in one scan (`O(n)` time, `O(1)` space).
- **Working Backwards:** Fill from `len - 1` down to `0` when writing from the front would overwrite unread data.

### Common Mistakes
1. Calling `pop(0)`, `remove(x)`, or `shift()` inside a loop → **`O(n²)`** shifting!
2. Mutating an array while iterating over it (skips elements).
3. Slicing `nums[1:]` inside a loop → allocates `O(n)` memory per step.
4. Initializing `max_val = 0` when negatives exist → use `float("-inf")` or `nums[0]`.

### Coding Examples
**Python**
```python
def remove_element(nums, target):
    write = 0
    for read in range(len(nums)):
        if nums[read] != target:
            nums[write] = nums[read]
            write += 1
    return write

# Useful Python array idioms:
# nums[-1]           -> last element
# nums[:]            -> shallow copy O(n)
# a, b = b, a        -> swap without temp var
# for i, v in enumerate(nums)
```

**JavaScript**
```javascript
function removeElement(nums, target) {
  let write = 0;
  for (let read = 0; read < nums.length; read++) {
    if (nums[read] !== target) {
      nums[write] = nums[read];
      write++;
    }
  }
  return write;
}
```

---

## 3. Strings

### What & Why
Think of a string as an **immutable** array of characters. In both Python and JavaScript, you can read `s[i]` in **`O(1)`**, but you **cannot** modify `s[0] = 'x'`. Any operation that builds or modifies a string allocates a new string in memory.

### Operation Complexities

| Operation | Python | JavaScript | Time | Extra Space |
| :--- | :--- | :--- | :--- | :--- |
| Index read / length | `s[i]` / `len(s)` | `s[i]` / `s.length` | `O(1)` | `O(1)` |
| Slice of length `k` | `s[l:r]` | `s.slice(l, r)` | `O(k)` | `O(k)` |
| Concatenate in loop (`+=`) | `s += ch` | `s += ch` | **`O(n²)` total** | `O(n)` |
| Build via list + join | `"".join(chars)` | `chars.join("")` | **`O(n)` total** | `O(n)` |
| ASCII code | `ord(ch)` | `ch.charCodeAt(0)` | `O(1)` | `O(1)` |

### When to Use & Common Patterns
- **List + `"".join(chars)`:** Build strings in `O(n)` instead of repeated `+=`.
- **`list(s)` for in-place swaps:** Convert to mutable list (`O(n)` space), edit, and join back. (Never use `list(s)` or `s[::-1]` when only *reading* — use `s[i]` or `reversed(s)` for `O(1)` space!)
- **Fixed 26-letter array:** `[0] * 26` with `ord(ch) - ord("a")` uses `O(1)` space for `'a'`–`'z'`.
- **Reverse / Opposite-End Scan:** Read directly via indices or `reversed(s)` (`O(1)` space) and normalize per char (`s[i].lower()`).

### Common Mistakes
1. String concatenation `res += ch` inside a loop (`O(n²)`).
2. Calling `list(s)` or `s.lower()` on the whole string when `O(1)` space is wanted (use `s[i].lower()` per character).
3. Forgetting non-alphanumeric chars (`isalnum()` vs `isalpha()`), empty strings `""`, or trailing spaces.

### Coding Examples
**Python**
```python
def keep_alnum_lower(s):
    chars = []
    for ch in s:
        if ch.isalnum():
            chars.append(ch.lower())
    return "".join(chars)              # O(n) time & space

def count_lowercase_letters(s):
    counts = [0] * 26                  # O(1) space
    base = ord("a")
    for ch in s:
        counts[ord(ch) - base] += 1
    return counts
```

**JavaScript**
```javascript
function keepAlnumLower(s) {
  const chars = [];
  for (const ch of s) {
    if (/[a-zA-Z0-9]/.test(ch)) chars.push(ch.toLowerCase());
  }
  return chars.join("");
}
```

---

## 4. HashMap

### What & Why
A HashMap (`dict` in Python, `Map` in JS) maps **keys → values** via a hash function so lookup, insert, and delete take **`O(1)` average time**. It trades `O(n)` extra space to eliminate `O(n²)` nested searches.

### Operation Complexities

| Operation | Python (`dict`) | JavaScript (`Map`) | Average Time | Worst Case |
| :--- | :--- | :--- | :--- | :--- |
| Insert / Update | `d[k] = v` | `m.set(k, v)` | `O(1)` | `O(n)` |
| Lookup by key | `k in d`, `d.get(k)` | `m.has(k)`, `m.get(k)` | `O(1)` | `O(n)` |
| Delete by key | `del d[k]` / `d.pop(k)` | `m.delete(k)` | `O(1)` | `O(n)` |
| Search by **value** | `v in d.values()` | iterate `.values()` | **`O(n)`** | `O(n)` |

- **Space Complexity:** **`O(n)`** for `n` distinct keys.

### When to Use (`dict` vs `[0] * 26`) & Common Patterns
- Use `[0] * 26` only for small, fixed, contiguous ranges (`'a'`–`'z'`). Use `dict` for arbitrary ints, negatives, Unicode, or `tuple` keys.
- **Frequency Counter:** `freq[x] = freq.get(x, 0) + 1`.
- **Complement / Seen-Index Lookup:** Check `if need in seen:` **before** inserting `seen[x] = i`.
- **Canonical Key Grouping:** Group equivalent items under a hashable key (`tuple(counts)` for `O(n * m)`, or `"".join(sorted(s))` for `O(n * m log m)`).

### Common Mistakes
1. `KeyError` from `counts[x] += 1` without initializing → use `.get(x, 0)`.
2. Using mutable `list` as a dict key (`TypeError: unhashable type: 'list'`) → convert to **`tuple`**.
3. Checking `need in seen` *after* inserting `seen[x] = i` (causes self-pairing when `need == x`).
4. Returning `d.values()` directly in Python 3 (returns `dict_values`, wrap in `list(d.values())`).
5. Assuming `v in d.values()` is `O(1)` (it is `O(n)`!).

### Coding Examples
**Python**
```python
def char_frequencies(s):
    freq = {}
    for ch in s:
        freq[ch] = freq.get(ch, 0) + 1
    return freq

def contains_nearby_duplicate(nums, k):
    last_seen = {}
    for i, num in enumerate(nums):
        if num in last_seen and i - last_seen[num] <= k:
            return True
        last_seen[num] = i
    return False
```

**JavaScript**
```javascript
function charFrequencies(s) {
  const freq = new Map();
  for (const ch of s) {
    freq.set(ch, (freq.get(ch) ?? 0) + 1);
  }
  return freq;
}
```

---

## 5. HashSet

### What & Why
A HashSet (`set` in Python, `Set` in JS) is like a HashMap with **keys only and no values**. It stores **unique** hashable items and supports **`O(1)` average** membership checks (`x in s`), additions, and deletions.

### Operation Complexities

| Operation | Python (`set`) | JavaScript (`Set`) | Average Time | Worst Case |
| :--- | :--- | :--- | :--- | :--- |
| Add | `s.add(x)` | `s.add(x)` | `O(1)` | `O(n)` |
| Membership check | `x in s` | `s.has(x)` | `O(1)` | `O(n)` |
| Safe / strict delete | `s.discard(x)` / `s.remove(x)` | `s.delete(x)` | `O(1)` | `O(n)` |
| Build from array (`n`) | `set(nums)` | `new Set(nums)` | `O(n)` | `O(n)` |
| Intersection / Diff / Union | `a & b`, `a - b`, `a \| b` | loop + `.has()` | `O(min(m,n))` / `O(m+n)` | — |

- **Space Complexity:** **`O(n)`** worst case.

### When to Use (`set` vs `dict`) & Common Patterns
- Choose **`set`** when you only ask *"Have I seen `X`?"*, *"Are there duplicates?"*, or *"What are the unique items?"* (no counts/indices needed).
- **Seen-So-Far Duplicate Check:** Early exit on `if x in seen: return True`.
- **Fast Membership / Intersection:** Convert the smaller collection to a `set` (`O(min(m, n))` space) to avoid `O(n * m)` nested list checks.
- **Sequence-Start Detection:** Store all items in `num_set` and only expand streaks from `num` when `num - 1 not in num_set` (`O(n)` amortized).

### Common Mistakes
1. Writing `seen = {}` for an empty set — `{}` is an empty **`dict`**! Always use **`set()`**.
2. Calling `s.remove(x)` when `x` may be absent (`KeyError`) — use `s.discard(x)` when safe ignore is desired.
3. Indexing `s[0]` (sets are unordered → `TypeError`).
4. Mutating a `for`-loop variable inside an inner `while` loop (`curr = num` is cleaner).

### Coding Examples
**Python**
```python
seen = set()                  # Empty set (NOT {})
seen.add(10)
seen.discard(99)              # Safe if 99 is missing

def count_allowed(items, allowed):
    allowed_set = set(allowed)        # O(m)
    return sum(1 for x in items if x in allowed_set)  # O(n + m)
```

**JavaScript**
```javascript
function countAllowed(items, allowed) {
  const allowedSet = new Set(allowed);
  let count = 0;
  for (const x of items) {
    if (allowedSet.has(x)) count++;
  }
  return count;
}
```

---

## 6. Two Pointers

### What & Why
Two Pointers places two indices (`left`/`right` or `slow`/`fast`) to traverse an array in **one pass** instead of `O(n²)` nested loops, achieving **`O(n)` time** and **`O(1)` extra space**.
- **Opposite-Direction (Converging):** Start at `left = 0, right = n - 1` and move inward. On sorted arrays or monotonic geometry, every step safely eliminates an entire set of pairs in `O(1)`.
- **Same-Direction (Slow / Fast):** `fast` scans ahead while `slow` marks the write/partition boundary.

### Time & Space Complexity
- **Time Complexity:** **`O(n)`** (pointers cover at most `n` total steps before meeting). If sorting is required first: `O(n log n)`.
- **Space Complexity:** **`O(1)`** extra space.

### When to Use
- **Sorted array** + target pair/triplet (`Two Sum II`, `3Sum`) — saves `O(n)` HashMap space!
- **Symmetry / both-ends comparisons** (`Valid Palindrome`, `Squares of a Sorted Array`).
- **Maximizing/minimizing area or span** between two boundaries (`Container With Most Water`) — works even on an **unsorted** array because the **x-axis indices `(right - left)` are sorted**, and eliminating the shorter/bottleneck wall guarantees you never miss a better pair!
- **In-place partitioning / compaction** (`Move Zeroes`, `Remove Duplicates`).

### Common Mistakes
1. Using `while left <= right:` when two **distinct** indices are required (`left == right` would pair an element with itself!).
2. Applying converging sum pointers to an **unsorted** array without sorting first.
3. Moving both pointers when only one side can be safely eliminated.

### Coding Examples
**Python**
```python
def has_pair_sum(nums, target):       # nums MUST be sorted
    left, right = 0, len(nums) - 1
    while left < right:
        curr = nums[left] + nums[right]
        if curr == target:
            return True
        elif curr < target:
            left += 1
        else:
            right -= 1
    return False

def partition_evens(nums):
    slow = 0
    for fast in range(len(nums)):
        if nums[fast] % 2 == 0:
            nums[slow], nums[fast] = nums[fast], nums[slow]
            slow += 1
    return nums
```

**JavaScript**
```javascript
function hasPairSum(nums, target) {
  let left = 0, right = nums.length - 1;
  while (left < right) {
    const curr = nums[left] + nums[right];
    if (curr === target) return true;
    if (curr < target) left++;
    else right--;
  }
  return false;
}
```

---

## 7. Sliding Window

### What & Why
A **Sliding Window** maintains a **contiguous** range `[left .. right]` across an array or string instead of recalculating from scratch for every subarray/substring (`O(n * k)` or `O(n²)`). When the window shifts right by 1, you **add the new incoming element** at `right` and **remove the old outgoing element** leaving from `left` in `O(1)`!

### Two Main Types
1. **Fixed-Size Window (length `k`):** Window size never changes (`right - left + 1 == k`). Slide 1 step: `+ nums[right]`, `- nums[right - k]`.
2. **Variable-Size (Dynamic) Window:** Expand `right` to grow the window; whenever the window becomes **invalid** (or satisfies a target condition), shrink `left` in a `while` loop until valid again.

### Time & Space Complexity
- **Time Complexity:** **`O(n)`** — even with a `while` loop inside the `for` loop! `right` moves forward `n` times and `left` moves forward at most `n` times total (neither pointer ever moves backward) → `O(2n) = O(n)`.
- **Space Complexity:** **`O(1)`** for numeric sum/count windows, or **`O(k)` / `O(charset)`** when tracking window contents with a `set` or `dict`.

### When to Use (Interview Signals)
- **"Contiguous subarray"** or **"substring"** (must be consecutive, not subsequence!).
- Fixed size `k` (max/min sum/average of length `k`, anagram of length `k`).
- Longest / shortest / count of subarrays satisfying a condition (e.g. *"at most `k` distinct"*, *"no repeating characters"*, *"sum `>= target`"* on positive numbers).

### Common Mistakes
1. Recomputing the whole window sum/map inside the loop (`sum(nums[left:right+1])` → back to `O(n * k)`!).
2. Confusing **window length** formula: `right - left + 1` (off-by-one forgetting `+ 1`).
3. Using `if` instead of `while` when shrinking a variable window (if one step isn't enough to restore validity).
4. Updating `best` **before** shrinking an invalid window (for "longest valid") or **after** over-shrinking (for "shortest valid").

### Coding Examples
**Python**
```python
# 1. Fixed-size window of length k (max sum of k consecutive elements)
def max_sum_subarray(nums, k):
    window_sum = sum(nums[:k])
    best = window_sum
    for right in range(k, len(nums)):
        window_sum += nums[right] - nums[right - k]   # Add incoming, drop outgoing
        best = max(best, window_sum)
    return best

# 2. Variable-size window (longest subarray with sum <= target, positive nums)
def longest_subarray_at_most(nums, target):
    left = 0
    curr_sum = 0
    best = 0
    for right in range(len(nums)):
        curr_sum += nums[right]
        while curr_sum > target:          # Shrink until valid again
            curr_sum -= nums[left]
            left += 1
        best = max(best, right - left + 1)
    return best
```

**JavaScript**
```javascript
function longestSubarrayAtMost(nums, target) {
  let left = 0, currSum = 0, best = 0;
  for (let right = 0; right < nums.length; right++) {
    currSum += nums[right];
    while (currSum > target) {
      currSum -= nums[left];
      left++;
    }
    best = Math.max(best, right - left + 1);
  }
  return best;
}
```

---

## 8. Prefix Sum

### What & Why
A **Prefix Sum** array precomputes running totals from index `0` up to every index `i` so that the sum of **any** contiguous subarray `[left .. right]` can be answered in **`O(1)`** time instead of looping `O(n)` every time!

Think of mile markers on a highway: if mile marker `2` is at 10 km and mile marker `5` is at 35 km, the distance from `2` to `5` is simply `35 - 10 = 25` km — no re-measuring needed!

### How It Works (`n + 1` Padding Trick)
Build `prefix` of length **`n + 1`** with `prefix[0] = 0`:
- `prefix[i + 1] = prefix[i] + nums[i]` (sum of the first `i + 1` elements: `nums[0 .. i]`).
- Then the sum of `nums[left .. right]` (inclusive) is ALWAYS:
  `prefix[right + 1] - prefix[left]`
- Notice why `prefix[0] = 0` is magic: when `left == 0`, `prefix[right + 1] - prefix[0]` works with **zero `if left == 0:` edge-case code**!

### Time & Space Complexity
- **Precompute `prefix`:** `O(n)` time, `O(n)` space.
- **Each range sum query:** **`O(1)`** time!
- *(When only scanning once left-to-right, e.g., tracking running sum + total sum or HashMap of prefix sums, `O(n)` time and `O(1)` or `O(n)` space.)*

### When to Use (Prefix Sum vs Sliding Window!)
1. **Repeated range sum queries** (`Q` queries asking for sum from `left` to `right` → `O(n + Q)` instead of `O(n * Q)`).
2. **"Subarray sum equals `k`" with NEGATIVE numbers:** Sliding Window **breaks** when negatives exist (expanding `right` can shrink the sum, shrinking `left` can grow it!). **Prefix Sum + HashMap** handles negatives cleanly in `O(n)`.
3. **Left sum vs Right sum** at an index `i` (`right_sum = total_sum - left_sum - nums[i]`).

### Common Mistakes
1. Off-by-one errors without `prefix[0] = 0` (forgetting `if left == 0:` or mixing `prefix[right]` vs `prefix[right + 1]`).
2. Trying to use **Sliding Window** for subarray sum when **negative numbers or zeroes** are allowed!
3. Forgetting `{0: 1}` (an empty prefix sum of `0` seen once) when counting subarrays summing to `k` starting from index `0`.

### Coding Examples
**Python**
```python
def build_prefix_sums(nums):
    prefix = [0] * (len(nums) + 1)             # prefix[0] = 0 avoids left==0 edge case
    for i, num in enumerate(nums):
        prefix[i + 1] = prefix[i] + num
    return prefix

def range_sum(prefix, left, right):            # Sum of nums[left .. right] in O(1)
    return prefix[right + 1] - prefix[left]
```

**JavaScript**
```javascript
function buildPrefixSums(nums) {
  const prefix = new Array(nums.length + 1).fill(0);
  for (let i = 0; i < nums.length; i++) {
    prefix[i + 1] = prefix[i] + nums[i];
  }
  return prefix;
}

function rangeSum(prefix, left, right) {
  return prefix[right + 1] - prefix[left];
}
```

---

## 9. Sorting

### What & Why
**Sorting** arranges elements in order so hidden structure pops out immediately:
- Equal items become **adjacent** (duplicate/anagram checks).
- Intervals line up by start time (**Merge Intervals**).
- **Two Pointers** and **Binary Search** become unlocked!

### Sorting Algorithms & Complexities

| Algorithm / Built-in | Avg Time | Worst Time | Extra Space | Stable? | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Python Timsort (`sort` / `sorted`) | `O(n log n)` | `O(n log n)` | `O(n)` | Yes | Hybrid Merge + Insertion sort |
| Merge Sort | `O(n log n)` | `O(n log n)` | `O(n)` | Yes | Divide & conquer, predictable |
| Quick Sort | `O(n log n)` | `O(n²)` | `O(log n)` | No | Fast in-place average; bad pivot = `O(n²)` |
| Counting / Bucket Sort | `O(n + k)` | `O(n + k)` | `O(k)` | Yes | Only when value range `k` is small (`0..2`, `a..z`) |

- **Stability:** A **stable** sort preserves the original relative order of elements that have equal keys (crucial when sorting by a secondary key, then a primary key).

### Python vs. JavaScript Traps
1. **`nums.sort()` vs `sorted(nums)` (Python):**
   - `nums.sort()` modifies `nums` **in-place** and returns **`None`**.
   - `sorted(nums)` leaves `nums` untouched and returns a **new list**.
2. **JavaScript `.sort()` Default Trap:**
   - `[10, 2, 1].sort()` converts elements to **strings** → `[1, 10, 2]`! Always pass a comparator: `nums.sort((a, b) => a - b)`.

### Common Interview Patterns
- **Sort + Greedy / Two Pointers:** Sort inputs so smallest/largest pairs match cleanly.
- **Interval Sorting:** Sort by `start` (`intervals.sort(key=lambda x: x[0])`), then check `curr_start <= prev_end` and update `prev_end = max(prev_end, curr_end)`.
- **3-Way Partition (Dutch National Flag):** Sort 3 distinct categories (`0, 1, 2`) in **`O(n)` time, `O(1)` space** in one pass.

### Common Mistakes
1. Writing `res = nums.sort()` in Python (sets `res = None`!).
2. Forgetting `max(prev_end, curr_end)` when merging overlapping intervals (e.g., `[1, 10]` followed by `[2, 5]` must stay `[1, 10]`, not shrink to `[1, 5]`!).
3. Sorting when `O(n)` is required (e.g., *Two Sum* or *Longest Consecutive Sequence*).

### Coding Examples
**Python**
```python
pairs = [(2, 5), (1, 9), (2, 1)]
pairs.sort(key=lambda x: (x[0], -x[1]))   # Sort by x[0] asc, tie-break x[1] desc
# Result: [(1, 9), (2, 5), (2, 1)]

# Safe sorting without mutating original:
sorted_copy = sorted(pairs, key=lambda x: x[1])
```

**JavaScript**
```javascript
const nums = [10, 2, 1];
nums.sort((a, b) => a - b);                // [1, 2, 10] (numeric, NOT string sort!)

const pairs = [[2, 5], [1, 9], [2, 1]];
pairs.sort((a, b) => a[0] - b[0] || b[1] - a[1]);
```

---

## 10. Binary Search

### What & Why
**Binary Search** cuts the remaining search space **in half** every single step instead of checking items one by one (`O(n)`). On 1,000,000 sorted elements, linear search can take 1,000,000 steps — Binary Search takes **at most 20 steps (`log₂(1,000,000) ≈ 20`)**!

### How It Works
Keep a search interval `[left .. right]` (inclusive). Check `mid = left + (right - left) // 2`:
- If `nums[mid] == target` → found!
- If `nums[mid] < target` → `target` cannot be in `[left .. mid]`, so `left = mid + 1`.
- If `nums[mid] > target` → `target` cannot be in `[mid .. right]`, so `right = mid - 1`.

### Time & Space Complexity
- **Time Complexity:** **`O(log n)`** (halves the remaining range each step).
- **Space Complexity:** **`O(1)`** iterative (`O(log n)` call stack if recursive — prefer iterative!).

### When to Use (The Monotonicity Signal!)
1. **"Sorted array"** + **`O(log n)` time** required.
2. **Boundary / First-True search:** Any condition that flips once from `False → True` (e.g., first bad version, lower bound `>= target`).
3. **Rotated sorted array:** At least **one half** (`[left..mid]` or `[mid..right]`) is always normally sorted!
4. **Search on Answer:** Finding minimum/maximum feasible capacity/speed (`Koko Eating Bananas`).

### Common Mistakes
1. **Infinite loop** when setting `left = mid` (since `mid` rounds down, `left = mid` can stall when `right == left + 1`!).
2. Using `while left < right:` for exact match — misses checking the final 1-element range (`left == right`)!
3. `(left + right) // 2` overflowing 32-bit ints in Go/Java/C++ — always write `left + (right - left) // 2`.
4. Using `nums[left] < nums[mid]` instead of `<=` when checking if the left half is sorted in a rotated array (fails when `left == mid` in 2-element ranges!).

### Coding Examples
**Python**
```python
def binary_search(nums, target):
    left, right = 0, len(nums) - 1
    while left <= right:                       # <= checks single-element range too
        mid = left + (right - left) // 2       # Overflow-safe midpoint
        if nums[mid] == target:
            return mid
        elif nums[mid] < target:
            left = mid + 1
        else:
            right = mid - 1
    return -1

def first_at_least(nums, target):              # Lower bound: first index >= target
    left, right = 0, len(nums)                 # Note right = len(nums) if target > all
    while left < right:
        mid = left + (right - left) // 2
        if nums[mid] >= target:
            right = mid                        # mid might be the answer, keep it
        else:
            left = mid + 1                     # mid is too small, discard it
    return left
```

**JavaScript**
```javascript
function binarySearch(nums, target) {
  let left = 0, right = nums.length - 1;
  while (left <= right) {
    const mid = left + Math.floor((right - left) / 2);
    if (nums[mid] === target) return mid;
    if (nums[mid] < target) left = mid + 1;
    else right = mid - 1;
  }
  return -1;
}
```

### Boundary Binary Search Examples (`False → True` Template)

1. **Lower Bound (`first >= target`)** — `nums = [2, 5, 5, 5, 9]`, `target = 5`
   - Condition `nums[i] >= 5`: `[False, True, True, True, True]` → first `True` is index **`1`**.
   - If `target = 6`: `[False, False, False, False, True]` → index **`4`** (where `9` sits).
   - If `target = 10`: `[False, False, False, False, False]` → index **`5` (`len(nums)`)** (why `r = len(nums)` is used!).
2. **Upper Bound (`first > target`)** — `nums = [2, 5, 5, 5, 9]`, `target = 5`
   - Condition `nums[i] > 5`: `[False, False, False, False, True]` → first `True` is index **`4`** (`9`).
   - **Last occurrence of `5`** = `upper_bound - 1 = 4 - 1 = 3`!
   - If `target = 9`: `[False, False, False, False, False]` → index **`5`**, so last `9` is `5 - 1 = 4`!
3. **Rotated Pivot / Min (`first <= nums[-1]`)** — `nums = [4, 5, 6, 7, 0, 1, 2]` (`nums[-1] = 2`)
   - Condition `nums[i] <= 2`: `[False, False, False, False, True, True, True]` → first `True` is index **`4`** (`0`).
   - Note: Here the minimum *must* exist inside the array (`0 .. len(nums) - 1`), so `r = len(nums) - 1` works cleanly!

---

## 11. Linked List

### What & Why
Think of a **Singly Linked List** like a **scavenger hunt**:
- Unlike an array (consecutive lockers in memory), each node lives anywhere in memory and holds just two things: a **value (`val`)** and a **pointer (`next`)** to the next node (ending at `None` / `null`).
- You cannot jump to `node[500]` directly — you must follow `.next` links one by one from `head`.

### Array vs. Singly Linked List Complexities

| Operation | Dynamic Array | Singly Linked List | Why? |
| :--- | :--- | :--- | :--- |
| Access `i`-th element | `O(1)` | **`O(n)`** | Must walk `i` `.next` pointers from `head` |
| Insert / delete at **head** | `O(n)` | **`O(1)`** | Just re-point `new_node.next = head` |
| Insert / delete given **prev node** | `O(n)` | **`O(1)`** | Re-wire `.next` pointers (no shifting!) |
| Search by value | `O(n)` | `O(n)` | Linear scan |

- **Space Complexity:** **`O(1)`** extra space when re-wiring existing nodes in-place!

### Core Linked List Patterns
1. **Iterative Reversal (`prev, curr, nxt`):** Flip `curr.next = prev` after saving `nxt = curr.next`.
2. **Dummy Head Node (`dummy = ListNode(0, head)`):** Gives a permanent node *before* `head` so deleting, inserting, or building a new head never needs special `if head is None:` edge cases. Return `dummy.next`!
3. **Fast & Slow Pointers (Tortoise & Hare):** Move `slow` by 1 step and `fast` by 2 steps (`while fast and fast.next:`) to find the middle, detect cycles (`O(1)` space), or keep a fixed `k`-step gap (`Remove Nth From End`).

### Common Mistakes
1. **Losing the rest of the list:** Setting `curr.next = prev` *before* saving `nxt = curr.next`.
2. **Null-pointer crash (`NoneType` has no `.next`):** Writing `while fast.next:` when `fast` itself can become `None` (even-length lists!). Always check **`while fast and fast.next:`**.
3. **Returning `dummy` instead of `dummy.next`** (leaks the fake `0` node into the answer!).
4. **Creating an accidental cycle** when merging/reordering if the tail node's `.next` isn't cleared or connected cleanly.

### Coding Examples
**Python**
```python
class ListNode:
    def __init__(self, val=0, next=None):
        self.val = val
        self.next = next

# 1. Dummy Node pattern: remove all nodes with value == target
def remove_elements(head, target):
    dummy = ListNode(0, head)        # Fake node before head
    curr = dummy
    while curr.next:
        if curr.next.val == target:
            curr.next = curr.next.next  # Skip matching node
        else:
            curr = curr.next
    return dummy.next                # Real head!

# 2. Fast & Slow Pointers: find middle node
def middle_node(head):
    slow = fast = head
    while fast and fast.next:        # Always check fast before fast.next
        slow = slow.next
        fast = fast.next.next
    return slow
```

**JavaScript**
```javascript
class ListNode {
  constructor(val = 0, next = null) {
    this.val = val;
    this.next = next;
  }
}

function middleNode(head) {
  let slow = head, fast = head;
  while (fast !== null && fast.next !== null) {
    slow = slow.next;
    fast = fast.next.next;
  }
  return slow;
}
```

---

## 12. Stack

### What & Why
Think of a **stack of plates**: you only place a plate on **top** and take the top plate off — **LIFO (Last-In, First-Out)**.
In Python (`list`) and JavaScript (`Array`), adding/removing from the **end** (`append`/`pop` in Python, `push`/`pop` in JS) takes **`O(1)`**, giving you an instant, zero-import Stack!

### Operation Complexities

| Operation | Python (`list`) | JavaScript (`Array`) | Time |
| :--- | :--- | :--- | :--- |
| Push | `stack.append(x)` | `stack.push(x)` | `O(1)` amortized |
| Pop | `stack.pop()` | `stack.pop()` | `O(1)` |
| Peek (Top) | `stack[-1]` | `stack[stack.length - 1]` | `O(1)` |
| Is Empty | `not stack` | `stack.length === 0` | `O(1)` |

- **Space Complexity:** **`O(n)`** in the worst case.

### Common Interview Patterns (With Examples)
1. **Matching / Nesting & Adjacent Cancellation:**
   - Think of nested parentheses `([{}])` like nested folders: you must close `{` before `[` before `(`.
   - Push openers onto the stack ("waiting to be closed"). When a closer arrives, the **top** of the stack (`stack[-1]`) must be its matching opener; otherwise return `False`.
2. **Auxiliary State per Stack Frame (Snapshot History):**
   - Suppose you track `min_val` with one variable: push `5`, push `2` (`min = 2`), then **`pop()`** removes `2` — one variable forgets `5` was the previous min!
   - Saving a snapshot `(val, min_so_far)` on each push (`[(5, 5), (2, 2), (7, 2)]`) lets `pop()` automatically restore the older minimum in **`O(1)`**.
3. **Monotonic Stack (Next Greater / Smaller):**
   - Imagine `[73, 74, 71, 75]` asking *"how many steps until a warmer number?"*
   - Keep **indices** of unresolved items in a stack whose values stay decreasing: `0 (73)` waits → `1 (74)` pops `0` (distance `1 - 0 = 1`) → `2 (71)` waits behind `74` (`[1, 2]`) → `3 (75)` pops `2` (`3 - 2 = 1`) AND pops `1` (`3 - 1 = 2`). Each index is pushed/popped at most once → **`O(n)`**!

### Common Mistakes (Why They Happen)
1. **Empty-stack crash (`IndexError`):** If an input starts with `")"` or `"]"`, `stack` is `[]`, so `stack.pop()` or `stack[-1]` crashes. Always check `if not stack:` first.
2. **Returning `True` instead of `return not stack`:** On input `"((("`, every char is an opener, so the loop finishes without failing — yet unclosed openers are still sitting on the stack!
3. **Pushing values instead of indices in a Monotonic Stack:** If you push `74` instead of index `1`, when `75` arrives at index `3` you won't know the distance (`3 - 1 = 2`). Pushing **indices** gives you both `i` and `nums[i]`.

### Coding Examples
**Python 3**
```python
# 1. Adjacent duplicate removal ("abbaca" -> "ca")
def remove_duplicates(s: str) -> str:
    stack = []
    for ch in s:
        if stack and stack[-1] == ch:    # Guard non-empty before peeking stack[-1]!
            stack.pop()
        else:
            stack.append(ch)
    return "".join(stack)

# 2. Monotonic Decreasing Stack: next greater value for each index
def next_greater(nums: list[int]) -> list[int]:
    res = [-1] * len(nums)
    stack = []                           # Stores indices waiting for a larger value
    for i, num in enumerate(nums):
        while stack and nums[stack[-1]] < num:
            prev_i = stack.pop()
            res[prev_i] = num
        stack.append(i)
    return res
```

**JavaScript**
```javascript
function removeDuplicates(s) {
  const stack = [];
  for (const ch of s) {
    if (stack.length > 0 && stack[stack.length - 1] === ch) {
      stack.pop();
    } else {
      stack.push(ch);
    }
  }
  return stack.join("");
}
```

---

## 13. Queue & Deque

### What & Why
- A **Queue** is a line at a coffee shop — **FIFO (First-In, First-Out)**: new items join at the back, and items leave from the front.
- A **Deque (Double-Ended Queue)** lets you push AND pop from **both** the front and the back in **`O(1)`**.

### Why Python `list` Fails as a Queue
In Python `list`, `q.pop(0)` shifts every remaining element left → **`O(n)`** per dequeue (turning an `O(n)` BFS into `O(n²)`!).
Python's **`collections.deque`** uses a doubly-linked block structure so both ends run in **`O(1)`**!

### Operation Complexities (`collections.deque`)

| Operation | Python (`deque`) | JavaScript | Time |
| :--- | :--- | :--- | :--- |
| Enqueue / Push back | `dq.append(x)` | `arr.push(x)` | `O(1)` |
| Dequeue / Pop front | `dq.popleft()` | `head++` index pointer *(avoid `shift()`!)* | `O(1)` |
| Push front | `dq.appendleft(x)` | — *(circular buffer / doubly-linked list)* | `O(1)` |
| Pop back | `dq.pop()` | `arr.pop()` | `O(1)` |
| Peek front / back | `dq[0]` / `dq[-1]` | `arr[head]` / `arr[arr.length - 1]` | `O(1)` |
| Middle index `dq[i]` | `dq[i]` | `arr[i]` *(array only)* | **`O(n)`** on `deque` |

- **Space Complexity:** **`O(n)`** worst case.

### Common Interview Patterns
1. **FIFO Stream / Time-Window Queue:** Keep arriving events and `popleft()` expired events older than `t - window`.
2. **BFS (Breadth-First Search):** Process Trees/Graphs level-by-level (shortest unweighted path — coming in Phase 5 & 7!).
3. **Two-Stack Queue / Circular Ring Buffer:** Simulate FIFO using two LIFO stacks (amortized `O(1)`), or fixed-size array with `(head + size) % capacity` modulo indexing.
4. **Monotonic Deque:** Keep decreasing indices in a `deque` while popping expired front indices (`dq[0] <= i - k`) to get sliding-window max/min in `O(n)`.

### Common Mistakes
1. Using `list.pop(0)` or JS `arr.shift()` inside a loop (`O(n²)`!).
2. Calling `dq.popleft()` or `dq[0]` on an empty deque (`IndexError`!).
3. Forgetting `% capacity` wrap-around in circular ring buffers.

### Coding Examples
**Python 3**
```python
from collections import deque

dq = deque()
dq.append(10)          # [10]
dq.append(20)          # [10, 20]
dq.appendleft(5)       # [5, 10, 20]
front = dq.popleft()   # 5 -> deque([10, 20]), O(1)!
back = dq.pop()        # 20 -> deque([10]), O(1)!
```

**JavaScript (Fast `O(1)` Queue without `shift()`)**
```javascript
class FastQueue {
  constructor() {
    this.items = [];
    this.head = 0;     // Move head forward instead of O(n) arr.shift()
  }
  enqueue(x) { this.items.push(x); }
  dequeue() { return this.head < this.items.length ? this.items[this.head++] : undefined; }
  size() { return this.items.length - this.head; }
}
```

---

## 14. Basic Recursion

### What & Why
**Recursion** is a function solving a problem by calling itself on a **smaller** input until it reaches a tiny case it already knows the answer to (**Base Case**).
Think of opening Russian nesting dolls: you open each doll until you reach the smallest solid doll (base case), then pass the answer back up as you close them!

### The 3 Golden Rules of Recursion
1. **Base Case First:** What is the smallest/simplest input whose answer is known immediately (`n == 0`, `n <= 1`, `left >= right`, `head is None`)?
2. **Progress Toward Base Case:** Every recursive call **must** shrink the input (`n - 1`, `n // 2`, `left + 1`, `head.next`).
3. **Leap of Faith:** Trust that calling `fn(smaller)` already returns the correct answer for the subproblem; focus only on combining it with the current step!

### Time & Space Complexity
- **Time:** `(number of recursive calls) × (work per call)`.
- **Space (Call Stack!):** Every active recursive call stays paused on the **call stack** until it returns → **`O(max_recursion_depth)`** extra space!
  - Shrinking `n → n - 1`: `O(n)` stack space.
  - Halving `n → n // 2`: `O(log n)` stack space.

### When to Use
- Problems naturally defined in terms of smaller copies of themselves: math/powers, divide-and-conquer, Linked Lists/Trees, Backtracking, and Top-Down DP.

### Common Mistakes
1. **Missing or unreachable Base Case:** Infinite recursion → `RecursionError: maximum recursion depth exceeded` (Python defaults to ~1,000 stack frames!).
2. **Forgetting `return` before a recursive call:** Writing `fn(n - 1)` instead of `return fn(n - 1)` silently returns `None`!
3. **Calling recursion `O(1)` space:** Always count the `O(depth)` call stack.
4. **Calling the same recursive subproblem twice** (`fn(n // 2) * fn(n // 2)` instead of `half = fn(n // 2); half * half`) → explodes `O(log n)` into `O(n)`!

### Coding Examples
**Python 3**
```python
# 1. Linear Recursion (O(n) time, O(n) call-stack space)
def sum_from(nums: list[int], i: int) -> int:
    if i == len(nums):                 # Base case
        return 0
    return nums[i] + sum_from(nums, i + 1)

# 2. Index-Based Palindrome Check (O(n) time, O(n) stack; avoids O(n²) s[1:-1] slicing!)
def is_pal(s: str, l: int, r: int) -> bool:
    if l >= r:                         # Base case: 0 or 1 char left
        return True
    if s[l] != s[r]:
        return False
    return is_pal(s, l + 1, r - 1)     # Must include `return`!
```

**JavaScript**
```javascript
function sumFrom(nums, i = 0) {
  if (i === nums.length) return 0;
  return nums[i] + sumFrom(nums, i + 1);
}

function isPal(s, l = 0, r = s.length - 1) {
  if (l >= r) return true;
  if (s[l] !== s[r]) return false;
  return isPal(s, l + 1, r - 1);
}
```
