# DSA Pattern Recognition Playbook

A living revision sheet of every interview pattern covered in mentorship — **Signal → Mental Model → Solved & Similar Problems**.

## Quick Clue → Pattern Cheat Sheet

| Problem Clue / Signal | Likely Pattern |
| :--- | :--- |
| Compare every element against a global max, min, or total | Two-Pass Linear Scan |
| 2D grid where each row/col is an independent group to summarize | 2D Grid Traversal |
| Count matching pairs `(i, j)` (`i < j`) where only value equality matters | HashMap Frequency + Pair Counting |
| Modify array in-place (`O(1)` space), keep relative order, filter/move elements | In-Place Read/Write Pointer |
| Best `(i, j)` pair with `i < j` maximizing/minimizing a difference | One-Pass Running Min/Max (Prefix State) |
| Merge/fill into an array in-place where front writes would overwrite unread data | Reverse In-Place Fill (Work Backwards) |
| Answer depends on the end of a string/array (e.g. last word, trailing zeros/spaces) | Reverse Scan (`O(1)` Space) |
| Check palindrome / symmetry while skipping invalid characters (`O(1)` space) | Opposite-End Scan (`O(1)` Space) |
| Find shared prefix/alignment across a list of `m` strings | Vertical (Column-by-Column) String Scan |
| Find a pair summing/matching a target (`target - x`) in unsorted data | HashMap Complement / Seen-Index Lookup |
| Compare two strings/arrays for identical multiset of elements (anagrams, permutations) | HashMap Frequency Balance (+1 / -1) |
| Group items that are equivalent under reordering/transformation (e.g. anagrams) | Canonical Key HashMap Grouping |
| Check if any duplicates exist / "have I seen this before?" | HashSet Seen-Element Detection |
| Find unique overlap / difference between two unsorted collections | HashSet Lookup & Set Intersection |
| Find longest consecutive run in `O(n)` from unsorted numbers | HashSet Sequence-Start Detection |
| Sorted array with negatives/symmetry where largest values sit at both ends | Opposite-End Two Pointers + Reverse Fill |
| **Sorted** array asking for pair/triplet summing to target in `O(1)` space | Converging Two Pointers (Sorted Sum) |
| Optimize `width * bottleneck` between two boundaries `(i, j)` in an unsorted array | Greedy Converging Two Pointers |
| Max/min/average over every contiguous subarray/substring of **fixed length `k`** | Fixed-Size Sliding Window |
| Check duplicates / membership within distance `<= k` (`O(k)` space) | Fixed-Size Sliding Window + HashSet |
| Longest/shortest **contiguous** substring/subarray satisfying a dynamic rule | Variable-Size Sliding Window |
| Repeated subarray sum queries `[left .. right]` on a static array | 1D Prefix Sum (`n + 1` Padded) |
| Compare left-side sum vs right-side sum around index `i` in `O(1)` space | Running Prefix vs Total Sum (`O(1)` Space) |
| Count/find **subarrays summing to `k`** when **negative numbers** exist | Prefix Sum + HashMap (`curr - k`) |
| Match elements across two unsorted lists greedily (smallest-to-smallest) | Sort + Greedy Two Pointers |
| Merge or detect overlapping `[start, end]` intervals | Interval Sorting & Merging (`res[-1]`) |
| Partition/sort into 3 groups (`< pivot`, `== pivot`, `> pivot`) in 1 pass (`O(1)` space) | 3-Way In-Place Partition (Dutch National Flag) |
| **Sorted** array asking for exact target index in **`O(log n)`** | Classic Iterative Binary Search |
| Find **first** position `>= target` / insertion point / first `True` in **`O(log n)`** | Lower-Bound Binary Search (`first >= target`) |
| Search in a **rotated sorted array** in **`O(log n)`** | Modified Binary Search (Sorted Half / Pivot) |
| Reverse a singly linked list (or sublist) in-place in `O(1)` space | Iterative Linked List Reversal (`prev, curr, temp`) |
| Build, merge, or delete nodes where the `head` itself might change or be empty | Dummy Head Node (`dummy.next`) |
| Detect a cycle or find the middle node of a linked list in **`O(1)` space** | Fast & Slow Pointers (Tortoise & Hare) |
| Check palindrome or fold/reorder a linked list from both ends (`O(1)` space) | Middle + Reverse Half (Linked List) |
| Remove or locate the `n`-th node from the **end** of a linked list in **1 pass** | Dummy Node + Fixed-Gap Two Pointers |
| Match nested pairs (`()[]{}`), HTML tags, or undo/cancel most recent item (LIFO) | Matching / Nesting Stack + HashMap |
| Support `O(1)` `getMin` / `getMax` alongside LIFO `push` and `pop` | Auxiliary State Stack (`min_stack`) |
| Find the **next greater/smaller** element (or distance `i - prev_i`) for each index | Monotonic Stack (Index Tracking) |
| Maintain active events inside a **rolling time window** (`[t - W, t]`) | FIFO Queue Sliding Time Window |
| Simulate FIFO queue using two LIFO stacks in **amortized `O(1)`** | Two-Stack Amortized `O(1)` Queue |
| Fixed-capacity queue/buffer reusing freed slots without shifting (`O(1)` worst-case) | Fixed-Capacity Ring Buffer (`% k`) |
| Invert a round-robin / card-reveal simulation using both ends of a queue | Reverse Simulation with Deque |
| Simulate turn-based elimination / round-robin rounds (`popleft` + re-enqueue) | Queue Round-Robin Simulation |
| Combine multiple smaller recursive subproblems (`fn(n-1) + fn(n-2)`) | Two-Branch Recursion |
| Halve problem size `n // 2` recursively (`O(log n)` time & stack) | Halving / Divide-and-Conquer Recursion |

---

## Covered Patterns

### 1. Two-Pass Linear Scan (Precompute Global Stat → Evaluate)
- **Topic:** Big-O Complexity / Arrays
- **Signal:** You need to check or transform every element against a global property of the entire array (max, min, total sum, average).
- **Mental Model:** *"Do one `O(n)` pass to learn the global fact I need, and a second `O(n)` pass to compute the answer — `O(2n)` is still `O(n)` and beats complex single-pass logic."*
- **Problems Solved:**
  - *Kids With the Greatest Number of Candies* (LeetCode 1431 — Easy)
- **Similar Problems:**
  - *Running Sum of 1d Array* (LeetCode 1480)
  - *Find Pivot Index* (LeetCode 724)

<details>
<summary>Pattern Skeleton (Click to expand)</summary>

```python
global_stat = compute_stat(arr)   # Pass 1: O(n)
res = []
for x in arr:                     # Pass 2: O(n)
    res.append(evaluate(x, global_stat))
```

</details>

---

### 2. 2D Grid Row / Column Aggregation (Matrix Traversal)
- **Topic:** Big-O Complexity / Arrays
- **Signal:** Input is an `m × n` 2D grid where each row (or column) represents an independent group to sum, count, or maximize.
- **Mental Model:** *"Outer loop picks the group (`m`), inner loop aggregates (`n`) with a reset accumulator, and an outer variable tracks the global best → `O(m * n)` time (not `O(n²)`!), `O(1)` space."*
- **Problems Solved:**
  - *Richest Customer Wealth* (LeetCode 1672 — Easy)
- **Similar Problems:**
  - *Matrix Diagonal Sum* (LeetCode 1572)
  - *Row With Maximum Ones* (LeetCode 2643)

<details>
<summary>Pattern Skeleton (Click to expand)</summary>

```python
best = float("-inf")
for row in grid:                  # m rows
    row_agg = 0
    for val in row:               # n cols -> O(m * n)
        row_agg += val
    best = max(best, row_agg)
```

</details>

---

### 3. HashMap Frequency Counting + Pair Counting
- **Topic:** Big-O Complexity / HashMap
- **Signal:** Counting valid pairs `(i, j)` with `i < j` where `nums[i] == nums[j]` (order/distance doesn't matter, only equality).
- **Mental Model:** *"Checking every `(i, j)` pair is `O(n²)`. Count frequencies in a HashMap in `O(n)` instead, then use `k * (k - 1) // 2` (or add the seen count on the fly in one pass)."*
- **Watch Out:** Use integer division `//` (not `/`) in Python 3 so the result stays an `int`.
- **Problems Solved:**
  - *Number of Good Pairs* (LeetCode 1512 — Easy)
- **Similar Problems:**
  - *Contains Duplicate* (LeetCode 217)
  - *Two Sum* (LeetCode 1)
  - *Number of Pairs of Interchangeable Rectangles* (LeetCode 2001)

<details>
<summary>Pattern Skeleton (Click to expand)</summary>

```python
counts = {}
for x in arr:                     # O(n)
    counts[x] = counts.get(x, 0) + 1

# Pairs from a group of size k: k * (k - 1) // 2
```

</details>

---

### 4. In-Place Read/Write Pointer (Array Compaction)
- **Topic:** Arrays
- **Signal:** *"Modify in-place"*, *"O(1) extra space"*, *"keep relative order while removing, deduplicating, or moving certain elements"*.
- **Mental Model:** *"Keep a `write` pointer for the next clean slot and a `read` pointer scanning forward (`write <= read` so unread items are never overwritten). Avoid `pop(i)`/`remove()` inside loops, which silently causes `O(n²)` shifting."*
- **Problems Solved:**
  - *Move Zeroes* (LeetCode 283 — Easy)
  - *Remove Duplicates from Sorted Array* (LeetCode 26 — Easy)
- **Similar Problems:**
  - *Remove Element* (LeetCode 27)
  - *Remove Duplicates from Sorted Array II* (LeetCode 80)

<details>
<summary>Pattern Skeleton (Click to expand)</summary>

```python
write = 0
for read in range(len(arr)):      # Invariant: write <= read
    if should_keep(arr[read]):
        arr[write] = arr[read]
        write += 1
```

</details>

---

### 5. One-Pass Running Minimum / Maximum (Prefix State)
- **Topic:** Arrays
- **Signal:** Find the best `(i, j)` pair with `i < j` maximizing or minimizing a gap/difference (`arr[j] - arr[i]`).
- **Mental Model:** *"Fix `j` (today) as the right endpoint while scanning left-to-right, and remember only the single best `i < j` state seen so far (`min_so_far` or `max_so_far`). That removes the inner loop (`O(n²)` → `O(n)`)."*
- **Watch Out:** Initialize with `float("inf")` / `float("-inf")` rather than `0` when negative values are possible.
- **Problems Solved:**
  - *Best Time to Buy and Sell Stock* (LeetCode 121 — Easy)
- **Similar Problems:**
  - *Maximum Difference Between Increasing Elements* (LeetCode 2016)
  - *Maximum Subarray* (LeetCode 53)

<details>
<summary>Pattern Skeleton (Click to expand)</summary>

```python
best_prefix = float("inf")        # or float("-inf")
best_ans = 0
for x in arr:
    best_prefix = min(best_prefix, x)
    best_ans = max(best_ans, x - best_prefix)
```

</details>

---

### 6. Reverse In-Place Fill (Working Backwards)
- **Topic:** Arrays
- **Signal:** Modify an array in-place (`O(1)` space) where empty/buffer slots sit at the **end**, or writing from index `0` would overwrite unread elements.
- **Mental Model:** *"If filling left-to-right destroys values I still need to read, fill from the back (`m + n - 1` down to `0`) picking the largest remaining element at each step. Stop early once the second source is exhausted."*
- **Problems Solved:**
  - *Merge Sorted Array* (LeetCode 88 — Easy)
- **Similar Problems:**
  - *Squares of a Sorted Array* (LeetCode 977 — fill largest squares from the back!)
  - *Duplicate Zeros* (LeetCode 1089 — two-pass backwards fill)

<details>
<summary>Pattern Skeleton (Click to expand)</summary>

```python
p1, p2, write = m - 1, n - 1, m + n - 1
while p2 >= 0:
    if p1 >= 0 and arr1[p1] >= arr2[p2]:
        arr1[write] = arr1[p1]
        p1 -= 1
    else:
        arr1[write] = arr2[p2]
        p2 -= 1
    write -= 1
```

</details>

---

### 7. Reverse Scan (`O(1)` Space)
- **Topic:** Strings / Arrays
- **Signal:** The target (last word, trailing pattern, right-side boundary) sits at the **end** of a string or array, or scanning left-to-right would require `.split()` / extra copies.
- **Mental Model:** *"Iterate directly from `len(s) - 1` down to `0` (or `reversed(s)` — lazy iterator, no copy!) and return/break as soon as the end section is processed."*
- **Watch Out:** Avoid `list(s)` or `s[::-1]` when you only need to **read** characters — both allocate `O(n)` extra space!
- **Problems Solved:**
  - *Length of Last Word* (LeetCode 58 — Easy)
  - *Backspace String Compare* (LeetCode 844 — Easy, `O(1)` reverse two-pointer scan)
- **Similar Problems:**
  - *Add Binary* (LeetCode 67 — add digits right-to-left)

<details>
<summary>Pattern Skeleton (Click to expand)</summary>

```python
count = 0
for ch in reversed(s):          # O(1) space iterator (or range(len(s) - 1, -1, -1))
    if should_skip(ch):
        if count > 0:
            break
        continue
    count += 1
```

</details>

---

### 8. Opposite-End Scan (`O(1)` Space)
- **Topic:** Strings / Two Pointers
- **Signal:** Check symmetry / palindrome, or pair elements from both ends without allocating a reversed copy.
- **Mental Model:** *"Place `left = 0` and `right = len(s) - 1`. While `left < right`, skip invalid characters one side at a time, then compare `s[left]` vs `s[right]` and move inward."*
- **Watch Out:** Calling `s.lower()` on the whole string creates an `O(n)` copy; call `.lower()` per character (`s[left].lower()`) to stay `O(1)` space!
- **Problems Solved:**
  - *Valid Palindrome* (LeetCode 125 — Easy)
- **Similar Problems:**
  - *Valid Palindrome II* (LeetCode 680 — allow at most 1 deletion!)
  - *Reverse Only Letters* (LeetCode 917 — skip non-letters, swap letters)

<details>
<summary>Pattern Skeleton (Click to expand)</summary>

```python
left, right = 0, len(s) - 1
while left < right:
    if not is_valid(s[left]):
        left += 1
        continue
    if not is_valid(s[right]):
        right -= 1
        continue
    if normalize(s[left]) != normalize(s[right]):
        return False
    left += 1
    right -= 1
return True
```

</details>

---

### 9. Vertical (Column-by-Column) String Scan
- **Topic:** Strings
- **Signal:** Compare corresponding index `i` across `m` strings simultaneously (e.g., common prefix, column alignment).
- **Mental Model:** *"Iterate column index `i` across the first string `strs[0]`. For every other string `s`, if `i == len(s)` (shorter string ended) or `s[i] != strs[0][i]`, stop immediately and slice `strs[0][:i]`."*
- **Watch Out:** Always guard against strings shorter than `strs[0]` (`i == len(s)` or precompute `min_len`).
- **Problems Solved:**
  - *Longest Common Prefix* (LeetCode 14 — Easy)
- **Similar Problems:**
  - *Longest Common Suffix / Word Pattern matching*
  - *Delete Columns to Make Sorted* (LeetCode 944 — exact same column-by-column scan!)

<details>
<summary>Pattern Skeleton (Click to expand)</summary>

```python
for i in range(len(strs[0])):
    ch = strs[0][i]
    for s in strs[1:]:
        if i == len(s) or s[i] != ch:
            return strs[0][:i]
return strs[0]
```

</details>

---

### 10. HashMap Complement / Seen-Index Lookup
- **Topic:** HashMap
- **Signal:** Unsorted array where you need two elements/indices satisfying a relation like `a + b == target` (`b = target - a`) or `a - b == k`.
- **Mental Model:** *"Scan left-to-right storing `value → index` in `seen`. At each element `x`, compute the exact partner `need` you're looking for and check `if need in seen:` **before** inserting `seen[x] = i`."*
- **Watch Out:** Always check `need in seen` *before* writing `seen[x] = i` so an element never pairs with itself (`target = 6, x = 3`).
- **Problems Solved:**
  - *Two Sum* (LeetCode 1 — Easy)
- **Similar Problems:**
  - *Contains Duplicate II* (LeetCode 219 — store latest index `seen[x] = i`)
  - *Subarray Sum Equals K* (LeetCode 560 — complement lookup on prefix sums!)

<details>
<summary>Pattern Skeleton (Click to expand)</summary>

```python
seen = {}
for i, x in enumerate(nums):
    need = target - x
    if need in seen:                # Check BEFORE inserting
        return [seen[need], i]
    seen[x] = i
```

</details>

---

### 11. HashMap Frequency Balance (`+1 / -1`)
- **Topic:** HashMap
- **Signal:** *"Is B an anagram / permutation / rearrangement of A?"* or *"can A be built from characters in B?"*
- **Mental Model:** *"Check `len(s) == len(t)` first when exact match is required. Use **one** HashMap: `+1` for every item in `s`, `-1` for every item in `t`. Return `False` immediately if any count drops below `0` (or verify all counts end at `0`)."*
- **Watch Out:** For lowercase `'a'`–`'z'` only, `[0] * 26` works too; for general **Unicode**, use a `dict`.
- **Problems Solved:**
  - *Valid Anagram* (LeetCode 242 — Easy)
- **Similar Problems:**
  - *Ransom Note* (LeetCode 383 — subset check: counts can stay `>= 0`)
  - *Find the Difference* (LeetCode 389)

<details>
<summary>Pattern Skeleton (Click to expand)</summary>

```python
if len(s) != len(t):
    return False

counts = {}
for ch in s:
    counts[ch] = counts.get(ch, 0) + 1
for ch in t:
    if counts.get(ch, 0) == 0:
        return False
    counts[ch] -= 1
return True
```

</details>

---

### 12. Canonical Key HashMap Grouping
- **Topic:** HashMap
- **Signal:** *"Group equivalent items together"* (e.g., anagrams, shifted strings, isomorphic structures) where items look different raw but share a normalized signature.
- **Mental Model:** *"Compute a **hashable canonical key** (`tuple` of 26 counts for `O(n * m)`, or `"".join(sorted(s))` for `O(n * m log m)`) for each item, then append the original item to `groups[key]`."*
- **Watch Out:** Convert mutable `list` keys to `tuple` before using as a `dict` key, and use `list(groups.values())` in Python 3!
- **Problems Solved:**
  - *Group Anagrams* (LeetCode 49 — Medium)
- **Similar Problems:**
  - *Sort Characters By Frequency* (LeetCode 451)
  - *Group Shifted Strings* (LeetCode 249)

<details>
<summary>Pattern Skeleton (Click to expand)</summary>

```python
groups = {}
for s in strs:
    counts = [0] * 26
    for ch in s:
        counts[ord(ch) - ord("a")] += 1
    key = tuple(counts)                 # O(m + 26) -> O(m); or "".join(sorted(s))
    if key not in groups:
        groups[key] = []
    groups[key].append(s)
return list(groups.values())
```

</details>

---

### 13. HashSet Seen-Element / Duplicate Detection
- **Topic:** HashSet
- **Signal:** *"Does any value appear twice?"*, *"check if already seen"*, or *"find first duplicate"* (counts/indices not needed).
- **Mental Model:** *"Keep `seen = set()`. For each item, check `if x in seen:` in `O(1)` average time before `seen.add(x)`. Prefer the loop over `len(set(arr)) != len(arr)` when early exit can save time and memory."*
- **Watch Out:** Never initialize with `{}` (that's a `dict`) — always use `set()`.
- **Problems Solved:**
  - *Contains Duplicate* (LeetCode 217 — Easy)
- **Similar Problems:**
  - *Happy Number* (LeetCode 202 — detect cycles using `seen = set()`)
  - *Check if N and Its Double Exist* (LeetCode 1346)

<details>
<summary>Pattern Skeleton (Click to expand)</summary>

```python
seen = set()
for x in arr:
    if x in seen:
        return True
    seen.add(x)
return False
```

</details>

---

### 14. HashSet Lookup & Set Intersection
- **Topic:** HashSet
- **Signal:** Find unique common elements, missing elements, or membership between two unsorted collections.
- **Mental Model:** *"Convert one collection to a `set` (ideally the **smaller** one for `O(min(m, n))` space) so every lookup from the other array is `O(1)` average (`O(m + n)` total instead of `O(m * n)`). Or use `set(a) & set(b)` when both fit in memory."*
- **Problems Solved:**
  - *Intersection of Two Arrays* (LeetCode 349 — Easy)
- **Similar Problems:**
  - *Find the Difference of Two Arrays* (LeetCode 2215 — `set(a) - set(b)`)
  - *Missing Number* (LeetCode 268)

<details>
<summary>Pattern Skeleton (Click to expand)</summary>

```python
# Memory-friendly O(min(m, n)) space version:
if len(nums1) > len(nums2):
    nums1, nums2 = nums2, nums1

lookup = set(nums1)
res = []
for x in nums2:
    if x in lookup:
        res.append(x)
        lookup.remove(x)            # Avoid duplicate results
return res
```

</details>

---

### 15. HashSet Sequence-Start Detection
- **Topic:** HashSet
- **Signal:** Unsorted array asking for the longest consecutive sequence/chain in **`O(n)` time** (so `O(n log n)` sorting is too slow).
- **Mental Model:** *"Put all numbers into `num_set = set(nums)` and iterate over `num_set` (deduplicated!). Only start counting forward when `num - 1 not in num_set` — meaning `num` is the **true start** of a streak. Each element is visited at most twice total → `O(n)` time."*
- **Watch Out:** Don't mutate the `for`-loop variable inside the `while` loop; use `length = 1` or `curr = num` to keep loop state clean.
- **Problems Solved:**
  - *Longest Consecutive Sequence* (LeetCode 128 — Medium)
- **Similar Problems:**
  - *Consecutive Characters* (LeetCode 1446 — linear streak tracking)
  - *Longest Mountain in Array* (LeetCode 845 — peak/start boundary detection)

<details>
<summary>Pattern Skeleton (Click to expand)</summary>

```python
num_set = set(nums)
best = 0
for num in num_set:
    if num - 1 not in num_set:          # Only start at sequence beginnings!
        length = 1
        while num + length in num_set:
            length += 1
        best = max(best, length)
return best
```

</details>

---

### 16. Opposite-End Two Pointers + Reverse Fill
- **Topic:** Two Pointers
- **Signal:** Sorted array (often with negative numbers) transformed by a U-shaped / symmetric function (like squaring) so the **largest** output values are always at `left` or `right`.
- **Mental Model:** *"Use `left = 0`, `right = n - 1`, and fill `res` from `n - 1` down to `0` (`while left <= right:` so the final middle element is written too!). Each step picks whichever outer extreme produces the larger result."*
- **Watch Out:** Use `left <= right` (inclusive) when every single element must be placed into `res`, unlike pair problems where `left < right` prevents self-pairing.
- **Problems Solved:**
  - *Squares of a Sorted Array* (LeetCode 977 — Easy)
- **Similar Problems:**
  - *Sort Transformed Array* (LeetCode 360 — quadratic `ax² + bx + c` on sorted array!)
  - *Merge Sorted Array* (LeetCode 88 — related reverse-fill mechanic)

<details>
<summary>Pattern Skeleton (Click to expand)</summary>

```python
left, right = 0, len(nums) - 1
res = [0] * len(nums)
for write in range(len(nums) - 1, -1, -1):
    if score(nums[left]) >= score(nums[right]):
        res[write] = score(nums[left])
        left += 1
    else:
        res[write] = score(nums[right])
        right -= 1
return res
```

</details>

---

### 17. Converging Two Pointers (Sorted Pair / Triplet Sum)
- **Topic:** Two Pointers
- **Signal:** **Sorted** array (or array you can sort in `O(n log n)`) asking for 2 or 3 elements that sum to a `target` using **`O(1)` extra space**.
- **Mental Model:** *"Place `left = 0` and `right = n - 1`. While `left < right`: if `curr < target`, `left += 1` (need bigger); if `curr > target`, `right -= 1` (need smaller); else match!"*
- **Watch Out:** Use strict `left < right` (avoid pairing an index with itself), check whether output is **1-indexed**, and for `3Sum`, sort first and skip duplicates!
- **Problems Solved:**
  - *Two Sum II — Input Array Is Sorted* (LeetCode 167 — Medium)
- **Similar Problems:**
  - *3Sum* (LeetCode 15 — fix `i`, then run Two Pointers on `i + 1 .. n - 1`)
  - *Valid Triangle Number* (LeetCode 611)

<details>
<summary>Pattern Skeleton (Click to expand)</summary>

```python
left, right = 0, len(nums) - 1
while left < right:
    curr = nums[left] + nums[right]
    if curr == target:
        return [left + 1, right + 1]     # Adjust 0- vs 1-indexed per problem
    elif curr < target:
        left += 1
    else:
        right -= 1
```

</details>

---

### 18. Greedy Converging Two Pointers (Two-Boundary Elimination)
- **Topic:** Two Pointers
- **Signal:** Brute force checks all `(i, j)` pairs (`O(n²)`) to maximize/minimize a value controlled by **width `(j - i)` and a limiting endpoint** (like `min(h[i], h[j])`), even when the array is **unsorted**!
- **Mental Model:** *"Start at maximum width (`left = 0, right = n - 1`). Moving inward always shrinks width, so keeping the shorter/limiting side can never beat the current width with it. Move the limiting pointer inward to safely eliminate all its remaining pairs in `O(1)`."*
- **Watch Out:** Use `best = 0` (when area >= 0) rather than `-inf` if `len < 2` could occur; read carefully whether the problem asks for the **area/value** or the **indices**.
- **Problems Solved:**
  - *Container With Most Water* (LeetCode 11 — Medium)
- **Similar Problems:**
  - *Trapping Rain Water* (LeetCode 42 — two-pointer max-left / max-right invariant)
  - *Boats to Save People* (LeetCode 881 — sort + pair heaviest with lightest)

<details>
<summary>Pattern Skeleton (Click to expand)</summary>

```python
left, right = 0, len(height) - 1
best = 0
while left < right:
    best = max(best, (right - left) * min(height[left], height[right]))
    if height[left] < height[right]:
        left += 1                   # Left is the bottleneck; eliminate it
    else:
        right -= 1                  # Right is the bottleneck; eliminate it
return best
```

</details>

---

### 19. Fixed-Size Sliding Window (Length `k`)
- **Topic:** Sliding Window
- **Signal:** *"Contiguous subarray/substring of **fixed length `k`**"* (max sum, max average, check anagram/duplicate within `k` distance).
- **Mental Model:** *"Build the first window `[0 .. k-1]` once, then slide `right` from `k` to `n - 1`: add incoming `nums[right]` and remove outgoing `nums[right - k]` in `O(1)`. Divide or finalize outside the loop when possible."*
- **Watch Out:** `sum(nums[:k])` allocates an `O(k)` slice copy — use `sum(nums[i] for i in range(k))` (or a `for` loop) for true `O(1)` space!
- **Problems Solved:**
  - *Maximum Average Subarray I* (LeetCode 643 — Easy)
- **Similar Problems:**
  - *Number of Sub-arrays of Size K and Average >= Threshold* (LeetCode 1343)
  - *Maximum Number of Vowels in a Substring of Given Length* (LeetCode 1456)

<details>
<summary>Pattern Skeleton (Click to expand)</summary>

```python
window_sum = sum(nums[i] for i in range(k))  # True O(1) space (avoids slice copy)
best = window_sum
for right in range(k, len(nums)):
    window_sum += nums[right] - nums[right - k]
    best = max(best, window_sum)
return best / float(k)
```

</details>

---

### 20. Fixed-Size Sliding Window + HashSet
- **Topic:** Sliding Window / HashSet
- **Signal:** *"Are there duplicates within `k` indices (`abs(i - j) <= k`)?"* or *"track distinct items inside the last `k` elements"* with bounded **`O(min(n, k))` space**.
- **Mental Model:** *"Keep a `set` containing at most the last `k` elements. Before checking `nums[right] in seen`, if `right > k`, evict `nums[right - k - 1]` so only indices within distance `k` remain."*
- **Watch Out:** Evict *before* checking `num in seen` so `k = 0` works automatically (window empties before each check!).
- **Problems Solved:**
  - *Contains Duplicate II* (LeetCode 219 — Easy)
- **Similar Problems:**
  - *Contains Duplicate III* (LeetCode 220 — fixed window + sorted buckets / BST)
  - *Repeated DNA Sequences* (LeetCode 187 — fixed length-10 window + `set`)

<details>
<summary>Pattern Skeleton (Click to expand)</summary>

```python
seen = set()
for right, val in enumerate(nums):
    if right > k:
        seen.discard(nums[right - k - 1])   # Evict item outside distance k
    if val in seen:
        return True
    seen.add(val)
return False
```

</details>

---

### 21. Variable-Size Sliding Window + HashSet / HashMap
- **Topic:** Sliding Window
- **Signal:** *"Longest / shortest contiguous substring or subarray"* satisfying a validity constraint (unique characters, at most `k` distinct, sum `<= target`).
- **Mental Model:** *"For **longest valid**: expand `right`, shrink `while` invalid, update `max` outside. For **shortest valid** (positive numbers): expand `right`, and `while` valid (`curr_sum >= target`), update `min` inside and shrink `left`."*
- **Watch Out:** Always shrink via `while` (not `if`), initialize `max_len = 0` (`min_len = float("inf")` returning `0` if unchanged), and note Variable Window only works for sums when numbers are **positive**!
- **Problems Solved:**
  - *Longest Substring Without Repeating Characters* (LeetCode 3 — Medium)
  - *Minimum Size Subarray Sum* (LeetCode 209 — Medium)
- **Similar Problems:**
  - *Longest Repeating Character Replacement* (LeetCode 424)
  - *Max Consecutive Ones III* (LeetCode 1004)

<details>
<summary>Pattern Skeleton (Click to expand)</summary>

```python
left = 0
seen = set()
best = 0
for right, ch in enumerate(s):
    while ch in seen:               # Shrink until window is valid again
        seen.discard(s[left])
        left += 1
    seen.add(ch)
    best = max(best, right - left + 1)
return best
```

</details>

---

### 22. 1D Prefix Sum (`n + 1` Padded Range Query)
- **Topic:** Prefix Sum
- **Signal:** Repeated queries asking for the sum (or cumulative count) of `nums[left .. right]` on an unchanging array.
- **Mental Model:** *"Build `prefix` of length `n + 1` with `prefix[0] = 0` so `prefix[i + 1] = prefix[i] + nums[i]`. Every inclusive range `[left .. right]` then answers in `O(1)` via `prefix[right + 1] - prefix[left]` without a `left == 0` special case."*
- **Problems Solved:**
  - *Range Sum Query - Immutable* (LeetCode 303 — Easy)
- **Similar Problems:**
  - *Running Sum of 1d Array* (LeetCode 1480)
  - *Range Sum Query 2D - Immutable* (LeetCode 304 — 2D `(m+1) x (n+1)` prefix grid!)

<details>
<summary>Pattern Skeleton (Click to expand)</summary>

```python
prefix = [0] * (len(nums) + 1)
for i, num in enumerate(nums):
    prefix[i + 1] = prefix[i] + num

# Inclusive sum of nums[left .. right] in O(1):
range_sum = prefix[right + 1] - prefix[left]
```

</details>

---

### 23. Running Prefix vs Total Sum (`O(1)` Space)
- **Topic:** Prefix Sum
- **Signal:** Partitioning or comparing the **left side vs right side** around an index `i` without needing multiple arbitrary `[l .. r]` queries.
- **Mental Model:** *"Precompute `total_sum = sum(nums)` in Pass 1 (`O(n)`). In Pass 2, maintain `left_sum` as you scan — then `right_sum` at `i` is simply `total_sum - left_sum - nums[i]` in `O(1)` time and `O(1)` space without mutating `nums`."*
- **Watch Out:** Never rely on `nums[i - 1]` at `i = 0` in Python — negative indexing wraps around to `nums[-1]` instead of returning `0`!
- **Problems Solved:**
  - *Find Pivot Index* (LeetCode 724 — Easy)
- **Similar Problems:**
  - *Find the Middle Index in Array* (LeetCode 1991 — identical!)
  - *Number of Ways to Split Array* (LeetCode 2270)

<details>
<summary>Pattern Skeleton (Click to expand)</summary>

```python
total_sum = sum(nums)
left_sum = 0
for i, num in enumerate(nums):
    right_sum = total_sum - left_sum - num
    if left_sum == right_sum:
        return i
    left_sum += num
return -1
```

</details>

---

### 24. Prefix Sum + HashMap (`curr_sum - k`)
- **Topic:** Prefix Sum / HashMap
- **Signal:** *"Count subarrays (or find longest subarray) summing to `k`"* when **negative numbers / zeroes** exist (so Sliding Window breaks!).
- **Mental Model:** *"Keep running `curr_sum` and a HashMap `seen = {0: 1}` storing `prefix_sum → frequency`. At each step, any earlier prefix equal to `curr_sum - k` creates a valid subarray ending here. Always check `curr_sum - k in seen` **before** incrementing `seen[curr_sum]`."*
- **Watch Out:** Never omit `{0: 1}` (misses subarrays starting at index `0`), and never update `seen[curr_sum]` before checking (breaks `k = 0` by matching empty subarrays!).
- **Problems Solved:**
  - *Subarray Sum Equals K* (LeetCode 560 — Medium)
- **Similar Problems:**
  - *Continuous Subarray Sum* (LeetCode 523 — store `curr_sum % k → earliest index`)
  - *Contiguous Array* (LeetCode 525 — treat `0` as `-1`, look for `curr_sum` seen earlier)

<details>
<summary>Pattern Skeleton (Click to expand)</summary>

```python
seen = {0: 1}               # Empty prefix sum 0 seen once
curr_sum = 0
count = 0
for num in nums:
    curr_sum += num
    count += seen.get(curr_sum - k, 0)    # Check BEFORE updating seen
    seen[curr_sum] = seen.get(curr_sum, 0) + 1
return count
```

</details>

---

### 25. Sort + Greedy Two Pointers
- **Topic:** Sorting / Two Pointers
- **Signal:** Match items greedily (`s[j] >= g[i]`), or pair **at most 2 items** under a **`<= limit` inequality** (`== target` → HashMap, `<= limit` → Sort + Two Pointers!).
- **Mental Model:** *"Sort first (`O(n log n)`). Either walk two arrays forward together (smallest-to-smallest) or converge `left`/`right` on one array (pair heaviest `right` with lightest `left` if `<= limit`, otherwise `right` goes alone)."*
- **Watch Out:** Total time is **`O(n log n)`** (dominated by sorting, not the `O(n)` scan!). Use `left <= right` when pairing a single array so the final middle item still gets counted.
- **Problems Solved:**
  - *Assign Cookies* (LeetCode 455 — Easy)
  - *Boats to Save People* (LeetCode 881 — Medium)
- **Similar Problems:**
  - *Maximum Matching of Players With Trainers* (LeetCode 2410 — almost identical to Assign Cookies)
  - *Number of Subsequences That Satisfy the Given Sum Condition* (LeetCode 1498 — sort + `left + right <= target`)

<details>
<summary>Pattern Skeleton (Click to expand)</summary>

```python
a_sorted, b_sorted = sorted(a), sorted(b)
i = j = 0
while i < len(a_sorted) and j < len(b_sorted):
    if b_sorted[j] >= a_sorted[i]:
        i += 1
    j += 1
return i
```

</details>

---

### 26. Interval Sorting & Merging (`res[-1]`)
- **Topic:** Sorting
- **Signal:** Input is a list of `[start, end]` intervals (unsorted) asking to merge overlaps, count conflicts, or insert a new interval.
- **Mental Model:** *"Sort by `start` (`key=lambda x: x[0]`). Seed `res = [intervals[0]]`, then compare each `curr` against **`res[-1]`** (NOT `intervals[i+1]` — so 3+ consecutive overlaps merge cleanly!). Overlap iff `curr[0] <= res[-1][1]`, then extend `res[-1][1] = max(res[-1][1], curr[1])`."*
- **Watch Out:** Never forget `max(prev_end, curr_end)` (handles nested intervals like `[1, 4]` + `[2, 3]`), and guard `len < 2`.
- **Problems Solved:**
  - *Merge Intervals* (LeetCode 56 — Medium)
- **Similar Problems:**
  - *Insert Interval* (LeetCode 57)
  - *Non-overlapping Intervals* (LeetCode 435 — sort by `end` time!)

<details>
<summary>Pattern Skeleton (Click to expand)</summary>

```python
if len(intervals) < 2:
    return intervals

intervals_sorted = sorted(intervals, key=lambda x: x[0])
res = [intervals_sorted[0][:]]
for start, end in intervals_sorted[1:]:
    if start <= res[-1][1]:
        res[-1][1] = max(res[-1][1], end)
    else:
        res.append([start, end])
return res
```

</details>

---

### 27. 3-Way In-Place Partition (Dutch National Flag)
- **Topic:** Sorting / Two Pointers
- **Signal:** Sort or partition an array into **3 distinct categories** (`0, 1, 2` or `< pivot, == pivot, > pivot` or `< low, [low..high], > high`) in **one pass** and **`O(1)` extra space**.
- **Mental Model:** *"Keep 4 zones with `low = 0, mid = 0, high = n - 1` (`while mid <= high:`): `0` swaps with `low` (`low += 1, mid += 1`), `1` just advances `mid += 1`, `2` swaps with `high` (`high -= 1` ONLY — don't advance `mid` because the element from `high` is uninspected!)."*
- **Watch Out:** Never advance `mid` after swapping with `high`, and always loop `mid <= high` (not `<`) so index `high` still gets inspected.
- **Problems Solved:**
  - *Sort Colors* (LeetCode 75 — Medium)
- **Similar Problems:**
  - *Partition Array According to Given Pivot* (LeetCode 2161)
  - *Sort Array By Parity* (LeetCode 905 — simpler 2-way partition)
  - *3-Way QuickSort* (handles heavy duplicates without degrading to `O(n²)`)

<details>
<summary>Pattern Skeleton (Click to expand)</summary>

```python
low, mid, high = 0, 0, len(nums) - 1
while mid <= high:
    if nums[mid] == 0:
        nums[low], nums[mid] = nums[mid], nums[low]
        low += 1
        mid += 1
    elif nums[mid] == 1:
        mid += 1
    else:
        nums[mid], nums[high] = nums[high], nums[mid]
        high -= 1
```

</details>

---

### 28. Classic Iterative Binary Search
- **Topic:** Binary Search
- **Signal:** **Sorted** array asking to locate an exact `target` in **`O(log n)` time**.
- **Mental Model:** *"Keep inclusive bounds `l = 0, r = len(nums) - 1` (`while l <= r:`). Check `m = l + (r - l) // 2`: match returns `m`; `nums[m] > target` sets `r = m - 1`; `nums[m] < target` sets `l = m + 1`. When the loop exits without a match, `l` sits at the exact sorted insertion index."*
- **Problems Solved:**
  - *Binary Search* (LeetCode 704 — Easy)
- **Similar Problems:**
  - *Guess Number Higher or Lower* (LeetCode 374)
  - *Sqrt(x)* (LeetCode 69 — binary search over `[0 .. x]`)

<details>
<summary>Pattern Skeleton (Click to expand)</summary>

```python
l, r = 0, len(nums) - 1
while l <= r:
    m = l + (r - l) // 2
    if nums[m] == target:
        return m
    elif nums[m] > target:
        r = m - 1
    else:
        l = m + 1
return -1
```

</details>

---

### 29. Lower-Bound & Upper-Bound Binary Search (`>=` / `>`)
- **Topic:** Binary Search
- **Signal:** *"Find insertion position"*, *"find first/last occurrence"*, or *"find the boundary where condition flips `False → True`"* in **`O(log n)`**.
- **Mental Model:** *"Search `[0 .. len(nums)]` (note `r = len(nums)` so 'after the end' is reachable!) with `while l < r:`. `nums[m] >= target` finds **Lower Bound** (first `>= target`); `nums[m] > target` finds **Upper Bound** (first `> target`), so **last `== target`** is `upper_bound - 1`. Check `l1 == len(nums) or nums[l1] != target` right after Lower Bound to skip the 2nd search when absent."*
- **Watch Out:** Never do `l = m` when `m` rounds down (infinite loop!). Always guard `l1` before indexing `nums[l2 - 1]` so `l2 = 0` never wraps to `nums[-1]` in Python.
- **Problems Solved:**
  - *Search Insert Position* (LeetCode 35 — Easy)
  - *Find First and Last Position of Element in Sorted Array* (LeetCode 34 — Medium)
- **Similar Problems:**
  - *First Bad Version* (LeetCode 278)
  - *Count Negative Numbers in a Sorted Matrix* (LeetCode 1351)

<details>
<summary>Pattern Skeleton (Click to expand)</summary>

```python
l, r = 0, len(nums)          # Include len(nums) if answer can be past the end
while l < r:
    m = l + (r - l) // 2
    if nums[m] >= target:
        r = m                # m might be the first valid spot, keep it
    else:
        l = m + 1            # m is strictly too small, discard it
return l
```

</details>

---

### 30. Modified Binary Search (Rotated Sorted Array)
- **Topic:** Binary Search
- **Signal:** *"Sorted array rotated at an unknown pivot"* asking for `target` or minimum element in **`O(log n)`**.
- **Mental Model:** *"Two ways to think about it: (1) **Find Pivot** via `nums[m] <= nums[-1]` (`False..False..True..True` lower bound!) then search the right or left half; OR (2) **1-Pass Sorted Half** — at any `m`, either `[l..m]` (`nums[l] <= nums[m]`) or `[m..r]` is strictly sorted, so check if `target` lies inside the sorted half's `[min..max]` bounds."*
- **Watch Out:** Always use `<=` in `nums[l] <= nums[m]` (handles 2-element slices where `l == m`), and use `r = len(nums) - 1` whenever indexing `nums[m]`.
- **Problems Solved:**
  - *Search in Rotated Sorted Array* (LeetCode 33 — Medium)
  - *Find Minimum in Rotated Sorted Array* (LeetCode 153 — Medium)
- **Similar Problems:**
  - *Find First and Last Position of Element in Sorted Array* (LeetCode 34 — Lower Bound + Upper Bound)

<details>
<summary>Pattern Skeleton (Click to expand)</summary>

```python
# 1-Pass Sorted-Half Binary Search:
l, r = 0, len(nums) - 1
while l <= r:
    m = l + (r - l) // 2
    if nums[m] == target:
        return m
    if nums[l] <= nums[m]:              # Left half [l..m] is sorted
        if nums[l] <= target < nums[m]:
            r = m - 1
        else:
            l = m + 1
    else:                               # Right half [m..r] is sorted
        if nums[m] < target <= nums[r]:
            l = m + 1
        else:
            r = m - 1
return -1
```

</details>

---

### 31. Iterative Linked List Reversal (`prev, curr, temp`)
- **Topic:** Linked List
- **Signal:** *"Reverse a linked list"* (whole list, second half for palindrome check, or k-group/sublist) in **`O(1)` extra space**.
- **Mental Model:** *"No `dummy` needed — start `prev = None, curr = head` (`while curr:`). Save `temp = curr.next`, flip `curr.next = prev`, slide `prev = curr` and `curr = temp`. When `curr` becomes `None`, `prev` sits on the new head!"*
- **Watch Out:** Never use `dummy` when reversing the whole list (it appends an extra `0`/`None` node to the tail!), never loop `while curr.next:` (skips flipping the last node), and return `prev` (not `curr`, which is `None`).
- **Problems Solved:**
  - *Reverse Linked List* (LeetCode 206 — Easy)
- **Similar Problems:**
  - *Palindrome Linked List* (LeetCode 234 — find middle + reverse second half!)
  - *Reverse Linked List II* (LeetCode 92 — reverse between positions `left` and `right`)

<details>
<summary>Pattern Skeleton (Click to expand)</summary>

```python
prev, curr = None, head
while curr:
    nxt = curr.next
    curr.next = prev
    prev = curr
    curr = nxt
return prev
```

</details>

---

### 32. Dummy Head Node (`dummy.next`) + Two-List Merge
- **Topic:** Linked List
- **Signal:** Merging lists, deleting nodes (potentially the head!), or building a new list whose final `head` isn't known upfront.
- **Mental Model:** *"Create `dummy = ListNode()` and `tail = dummy`. Loop `while l1 and l2:` attaching the smaller node to `tail.next`. When one list finishes, splice the entire remaining list in `O(1)` with `tail.next = l1 or l2`, and return `dummy.next`."*
- **Watch Out:** Never return `dummy` (returns the fake `0` node); always return `dummy.next`.
- **Problems Solved:**
  - *Merge Two Sorted Lists* (LeetCode 21 — Easy)
  - *Add Two Numbers* (LeetCode 2 — Medium) — *use `while l1 or l2 or carry:` with `dummy`!*
- **Similar Problems:**
  - *Remove Nth Node From End of List* (LeetCode 19)
  - *Partition List* (LeetCode 86)

<details>
<summary>Pattern Skeleton (Click to expand)</summary>

```python
dummy = ListNode()
tail = dummy
while l1 and l2:
    if l1.val <= l2.val:
        tail.next = l1
        l1 = l1.next
    else:
        tail.next = l2
        l2 = l2.next
    tail = tail.next
tail.next = l1 or l2            # Attach remaining tail in O(1)
return dummy.next
```

</details>

---

### 33. Fast & Slow Pointers (Floyd's Cycle / Middle Node)
- **Topic:** Linked List
- **Signal:** *"Detect a cycle in `O(1)` space"*, *"find the middle node"*, or *"find a repeated sequence/cycle"* (even on implicit integer functions like *Happy Number*).
- **Mental Model:** *"Start `slow = fast = head`. Move `slow` by 1 and `fast` by 2 (`while fast and fast.next:`). If there is a cycle, `fast` closes the gap by 1 node each step inside the loop and is guaranteed to meet `slow` (`slow == fast`)."*
- **Watch Out:** Always check `fast and fast.next` (not `fast.next` alone!), and check `slow == fast` **after** advancing so they don't match at `head` on step 0.
- **Problems Solved:**
  - *Linked List Cycle* (LeetCode 141 — Easy)
  - *Middle of the Linked List* (LeetCode 876 — Easy)
- **Similar Problems:**
  - *Linked List Cycle II* (LeetCode 142 — reset `slow = head`, move both by 1 to find cycle entry!)
  - *Find the Duplicate Number* (LeetCode 287 — array indices as linked list pointers!)

<details>
<summary>Pattern Skeleton (Click to expand)</summary>

```python
slow = fast = head
while fast and fast.next:
    slow = slow.next
    fast = fast.next.next
    if slow == fast:
        return True
return False
```

</details>

---

### 34. Middle + Reverse Half (Linked List Symmetry)
- **Topic:** Linked List
- **Signal:** *"Is this linked list a palindrome?"* or *"pair/fold nodes from the front and back (`O(1)` space)"* (since singly linked lists can't walk backwards!).
- **Mental Model:** *"Since you can't move a `right` pointer backward in a singly linked list, (1) find the **middle** with `slow`/`fast`, (2) **reverse** the second half in-place (`prev, curr, nxt`), and (3) walk both halves forward together."*
- **Watch Out:** If reversing the *first* half while `slow/fast` advances, always move `fast = fast.next.next` **before** flipping `slow.next = prev`, and skip the center node on odd lengths (`if fast: curr2 = curr2.next`).
- **Problems Solved:**
  - *Palindrome Linked List* (LeetCode 234 — Easy)
  - *Reorder List* (LeetCode 143 — Medium)
- **Similar Problems:**
  - *Maximum Twin Sum of a Linked List* (LeetCode 2130)

<details>
<summary>Pattern Skeleton (Click to expand)</summary>

```python
# Step 1: Find middle
slow = fast = head
while fast and fast.next:
    slow = slow.next
    fast = fast.next.next

# Step 2: Reverse second half from slow
prev, curr = None, slow
while curr:
    nxt = curr.next
    curr.next = prev
    prev = curr
    curr = nxt

# Step 3: Walk first half (head) and reversed second half (prev)
left, right = head, prev
while right:
    if left.val != right.val:
        return False
    left = left.next
    right = right.next
return True
```

</details>

---

### 35. Dummy Node + Fixed-Gap Two Pointers (`n`-th From End)
- **Topic:** Linked List
- **Signal:** *"Remove/find the `n`-th node from the **end** of a linked list in **1 pass**"* (`O(1)` space, where `n == length` might delete the `head`!).
- **Mental Model:** *"Start `slow = fast = dummy` (`dummy = ListNode(0, head)`). Advance `fast` by `n` steps first to lock in a fixed `n`-node gap. Then advance both by 1 `while fast.next:` — when `fast` reaches the tail, `slow` sits right **before** the target node (`slow.next = slow.next.next`)."*
- **Watch Out:** Starting both at `dummy` (not `head`) makes head-deletion (`[1], n = 1` or `[1, 2], n = 2`) work with zero `if n == total:` special cases!
- **Problems Solved:**
  - *Remove Nth Node From End of List* (LeetCode 19 — Medium)
- **Similar Problems:**
  - *Swapping Nodes in a Linked List* (LeetCode 1721 — exact same fixed-gap trick!)
  - *Delete the Middle Node of a Linked List* (LeetCode 2095 — `dummy` + `slow/fast` stopping 1 node before middle!)

<details>
<summary>Pattern Skeleton (Click to expand)</summary>

```python
dummy = ListNode(0, head)
slow = fast = dummy
for _ in range(n):
    fast = fast.next            # Lock in n-node gap
while fast.next:
    slow = slow.next
    fast = fast.next
slow.next = slow.next.next
return dummy.next
```

</details>

---

### 36. Matching / Nesting Stack + HashMap
- **Topic:** Stack
- **Signal:** Nested pairs (`()[]{}`, tags) or order-sensitive matching where the **most recently opened** unresolved item must close next (so count-only HashMaps fail on `"([)]"`).
- **Mental Model:** *"Map each opener to its expected closer (or vice versa). Push expected closers onto `stack`; on any closer, fail immediately if `not stack` or `stack.pop() != ch`. End with `return not stack`."*
- **Watch Out:** Always check `if not stack:` before peeking/popping (handles `"]"`), and never end with `return True` (misses `"((("`).
- **Problems Solved:**
  - *Valid Parentheses* (LeetCode 20 — Easy)
- **Similar Problems:**
  - *Remove All Adjacent Duplicates In String* (LeetCode 1047)
  - *Evaluate Reverse Polish Notation* (LeetCode 150)

<details>
<summary>Pattern Skeleton (Click to expand)</summary>

```python
pairs = {"(": ")", "[": "]", "{": "}"}
stack = []
for ch in s:
    if ch in pairs:
        stack.append(pairs[ch])     # Push expected closer
    elif not stack or stack.pop() != ch:
        return False
return not stack
```

</details>

---

### 37. Auxiliary State Stack (`min_stack` / Frame Snapshots)
- **Topic:** Stack
- **Signal:** Design a stack supporting `push`, `pop`, `top`, AND an aggregate like `getMin()` or `getMax()` in **`O(1)` time**.
- **Mental Model:** *"Keep a parallel `min_stack` (or store `(val, min_so_far)` pairs). On `push(val)`, push to `min_stack` whenever `not min_stack or val <= min_stack[-1]`. On `pop()`, pop from `min_stack` if `val == min_stack[-1]` — automatically restoring the older minimum in `O(1)`."*
- **Watch Out:** Use **`<=`** (not `<`) when pushing to `min_stack`! If you push `[0, 1, 0]` with `<`, popping the second `0` removes `0` from `min_stack` even though `0` is still at the bottom.
- **Problems Solved:**
  - *Min Stack* (LeetCode 155 — Medium)
- **Similar Problems:**
  - *Max Stack* (LeetCode 716)
  - *Design a Stack With Increment Operation* (LeetCode 1381 — lazy increment array!)

<details>
<summary>Pattern Skeleton (Click to expand)</summary>

```python
class MinStack:
    def __init__(self):
        self.stack = []
        self.min_stack = []

    def push(self, val: int) -> None:
        self.stack.append(val)
        if not self.min_stack or val <= self.min_stack[-1]:
            self.min_stack.append(val)

    def pop(self) -> None:
        if self.stack.pop() == self.min_stack[-1]:
            self.min_stack.pop()

    def top(self) -> int:
        return self.stack[-1]

    def getMin(self) -> int:
        return self.min_stack[-1]
```

</details>

---

### 38. Monotonic Stack (Next Greater / Smaller + Index Distance)
- **Topic:** Stack
- **Signal:** *"How many days/steps until a warmer/greater/smaller element?"* or *"next greater element to the right/left"* where brute force scans forward (`O(n²)`).
- **Mental Model:** *"Keep a stack of **indices** whose values stay sorted (decreasing for 'next greater', increasing for 'next smaller'). For each `i, val`: while `stack` is non-empty and `val` beats `nums[stack[-1]]`, pop `prev_i` and record `i - prev_i` (or `val`). Every index enters and leaves the stack at most once → `O(n)`."*
- **Watch Out:** Store **indices** (not values) when distances are needed, and check strict `>` vs `>=` for ties.
- **Problems Solved:**
  - *Daily Temperatures* (LeetCode 739 — Medium)
- **Similar Problems:**
  - *Next Greater Element I* (LeetCode 496)
  - *Online Stock Span* (LeetCode 901)
  - *Largest Rectangle in Histogram* (LeetCode 84 — Hard, later!)

<details>
<summary>Pattern Skeleton (Click to expand)</summary>

```python
res = [0] * len(nums)
stack = []                          # Indices waiting for a greater value
for i, val in enumerate(nums):
    while stack and val > nums[stack[-1]]:
        prev_i = stack.pop()
        res[prev_i] = i - prev_i    # Or res[prev_i] = val
    stack.append(i)
return res
```

</details>

---

### 39. FIFO Queue Sliding Time Window
- **Topic:** Queue
- **Signal:** Strictly increasing stream of timestamps/events asking *"how many occurred in the last `W` ms/seconds?"*
- **Mental Model:** *"Append each incoming event `t` to a `collections.deque`. Evict expired events from the front using **`while` (not `if`!)** while `q and t - q[0] > W`, then return `len(q)`."*
- **Watch Out:** Never use `if` instead of `while` — a single jump in `t` can expire *multiple* old entries at once! Also use `deque.popleft()` (`O(1)`), not `list.pop(0)` (`O(n)`).
- **Problems Solved:**
  - *Number of Recent Calls* (LeetCode 933 — Easy)
- **Similar Problems:**
  - *Logger Rate Limiter* (LeetCode 359)
  - *Moving Average from Data Stream* (LeetCode 346 — fixed-size `deque` + running sum!)

<details>
<summary>Pattern Skeleton (Click to expand)</summary>

```python
from collections import deque

class RollingWindowCounter:
    def __init__(self, window: int):
        self.q = deque()
        self.window = window

    def add(self, t: int) -> int:
        self.q.append(t)
        while self.q and t - self.q[0] > self.window:   # MUST be while, not if!
            self.q.popleft()
        return len(self.q)
```

</details>

---

### 40. Two-Stack Amortized `O(1)` Queue (`in_stack` → `out_stack`)
- **Topic:** Queue / Stack
- **Signal:** *"Implement a FIFO Queue using only standard LIFO Stack operations in amortized `O(1)`."*
- **Mental Model:** *"Keep `in_stack` for `push` (`O(1)`) and `out_stack` for `pop`/`peek`. Only pour `in_stack → out_stack` when `out_stack` is empty — reversing LIFO twice restores FIFO, and every element transfers at most once → `O(1)` amortized."*
- **Watch Out:** Never use random indexing (`stack[head]`), never pour while `out_stack` still has items (breaks FIFO order!), and check `not in_stack and not out_stack` for `empty()`.
- **Problems Solved:**
  - *Implement Queue using Stacks* (LeetCode 232 — Easy)
- **Similar Problems:**
  - *Implement Stack using Queues* (LeetCode 225)
  - *Min Stack* (LeetCode 155)

<details>
<summary>Pattern Skeleton (Click to expand)</summary>

```python
class MyQueue:
    def __init__(self):
        self.in_stack = []
        self.out_stack = []

    def push(self, x: int) -> None:
        self.in_stack.append(x)

    def pop(self) -> int:
        self.peek()                     # Reuse peek's pour logic
        return self.out_stack.pop()

    def peek(self) -> int:
        if not self.out_stack:
            while self.in_stack:
                self.out_stack.append(self.in_stack.pop())
        return self.out_stack[-1]

    def empty(self) -> bool:
        return not self.in_stack and not self.out_stack
```

</details>

---

### 41. Fixed-Capacity Ring Buffer (`% k`)
- **Topic:** Queue / Deque
- **Signal:** Fixed capacity `k`, strict **`O(1)` worst-case** per operation without dynamic resizing or built-in `deque`.
- **Mental Model:** *"Allocate `[0] * k` once and track `head = 0` and `count = 0`. Then `tail` (next write slot) is always `(head + count) % k`, `rear` item is at `(head + count - 1) % k`, and `deQueue` simply advances `head = (head + 1) % k` and `count -= 1` — zero `-1` sentinel edge cases!"*
- **Watch Out:** Never use bitwise `&` instead of logical `and` in Python, remember `count == 0` / `count == k` avoids `front == rear` ambiguity, and in Go/JS/C++ use `(i - 1 + k) % k` because negative `%` stays negative!
- **Problems Solved:**
  - *Design Circular Queue* (LeetCode 622 — Medium)
  - *Design Circular Deque* (LeetCode 641 — Medium)
- **Similar Problems:**
  - *Moving Average from Data Stream* (LeetCode 346)

<details>
<summary>Pattern Skeleton (Click to expand)</summary>

```python
class RingBuffer:
    def __init__(self, k: int):
        self.arr = [0] * k
        self.head = 0
        self.count = 0
        self.k = k

    def enqueue(self, value: int) -> bool:
        if self.count == self.k:
            return False
        tail = (self.head + self.count) % self.k
        self.arr[tail] = value
        self.count += 1
        return True

    def dequeue(self) -> bool:
        if self.count == 0:
            return False
        self.head = (self.head + 1) % self.k
        self.count -= 1
        return True
```

</details>

---

### 42. Reverse Simulation with Deque (`pop()` → `appendleft()`)
- **Topic:** Deque / Sorting
- **Signal:** *"Construct an initial ordering that produces a sorted/target output after repeated pop-front + rotate-to-back steps."*
- **Mental Model:** *"Instead of guessing the start state, sort the target output in **reverse** and undo each step backwards with a `deque`: before placing the next item at the front (`appendleft(x)`), pull the back item back to the front (`appendleft(dq.pop())`)."*
- **Problems Solved:**
  - *Reveal Cards In Increasing Order* (LeetCode 950 — Medium)
- **Similar Problems:**
  - *Dota2 Senate* (LeetCode 649 — round-robin simulation with queues)
  - *Time Needed to Buy Tickets* (LeetCode 2073)

<details>
<summary>Pattern Skeleton (Click to expand)</summary>

```python
from collections import deque

dq = deque()
for val in sorted(items, reverse=True):
    if dq:
        dq.appendleft(dq.pop())     # Undo "move top to bottom"
    dq.appendleft(val)              # Undo "reveal top"
return list(dq)
```

</details>

---

### 43. Queue Round-Robin Simulation (Pending Bans / Two-Queue Indices)
- **Topic:** Queue
- **Signal:** Circular turn-based elimination or round-robin line (`popleft()`, act, re-enqueue at back if still active) where order across rounds matters (so simple counting fails!).
- **Mental Model:** *"Two clean `O(n)` ways: (1) Single `deque` + `bans` counter (active item issues a pending ban against the next opponent and re-enqueues itself; win early if `len(dq) == 0` or `bans[opp] >= len(dq)`), OR (2) Two `deque`s storing indices (`r_q`, `d_q`) — compare `r_q[0]` vs `d_q[0]` and re-enqueue `winner_idx + n`."*
- **Watch Out:** Always check if a problem only needs `deque` rotation vs when order doesn't matter (`O(n)`/`O(1)` counting shortcut!).
- **Problems Solved:**
  - *Time Needed to Buy Tickets* (LeetCode 2073 — Easy)
  - *Dota2 Senate* (LeetCode 649 — Medium)
- **Similar Problems:**
  - *Find the Winner of the Circular Game* (LeetCode 1823)

<details>
<summary>Pattern Skeleton (Click to expand)</summary>

```python
from collections import deque

# Two-Queue Index Simulation:
r_q = deque(i for i, c in enumerate(senate) if c == "R")
d_q = deque(i for i, c in enumerate(senate) if c == "D")
n = len(senate)
while r_q and d_q:
    r, d = r_q.popleft(), d_q.popleft()
    if r < d:
        r_q.append(r + n)       # R acts first, re-enters next round
    else:
        d_q.append(d + n)
return "Radiant" if r_q else "Dire"
```

</details>

---

### 44. Two-Branch Recursion (Subproblem Combination)
- **Topic:** Basic Recursion
- **Signal:** Result for `n` is defined directly by combining two smaller subproblems (e.g., `F(n - 1) + F(n - 2)` or tree `left + right`).
- **Mental Model:** *"Handle the smallest base cases first (`if n <= 1: return n`), then combine recursive calls. Time grows as `O(branches ^ depth)` (`O(2^n)`), while Space stays `O(depth)` (`O(n)`) because one branch finishes and unwinds before the next starts."*
- **Watch Out:** Never confuse `2^n` (exponential) with `2n` (linear)! Repeated subproblems (like `fib(2)` computed many times) are what Memoization / DP will optimize from `O(2^n) → O(n)`.
- **Problems Solved:**
  - *Fibonacci Number* (LeetCode 509 — Easy)
- **Similar Problems:**
  - *Climbing Stairs* (LeetCode 70 — exact same recurrence!)
  - *Min Cost Climbing Stairs* (LeetCode 746)

<details>
<summary>Pattern Skeleton (Click to expand)</summary>

```python
def fib(n: int) -> int:
    if n <= 1:
        return n
    return fib(n - 1) + fib(n - 2)   # O(2^n) time, O(n) stack space
```

</details>

---

### 45. Halving / Divide-and-Conquer Recursion (`O(log n)`)
- **Topic:** Basic Recursion
- **Signal:** Repeatedly dividing `n` by `2` (power checks, fast exponentiation, recursive binary search).
- **Mental Model:** *"Guard `n <= 0` (and negative values) FIRST before checking `n == 1` or `n % 2`. Shrink `n` via `n // 2` (never `/` float division!) and **save** the sub-result in a variable if used twice so you stay at `O(log n)` time and `O(log n)` stack space."*
- **Watch Out:** Missing `n <= 0` causes infinite recursion on `n = 0` (`0 % 2 == 0` forever!). Always test `0`, `1`, `2`, and negatives.
- **Problems Solved:**
  - *Power of Two* (LeetCode 231 — Easy)
  - *Pow(x, n)* (LeetCode 50 — Medium) — *check `n == 0` first, compute `pow(x, abs(n))` with `half = ...`, and do `1 / res` at the end to avoid `1 / x` float-precision drift!*
- **Similar Problems:**
  - *Power of Three* (LeetCode 326)

<details>
<summary>Pattern Skeleton (Click to expand)</summary>

```python
def is_power_of_two(n: int) -> bool:
    if n <= 0:                      # Guard 0 & negatives BEFORE % 2!
        return False
    if n == 1:
        return True
    if n % 2 != 0:
        return False
    return is_power_of_two(n // 2)  # Integer division //, not /
```

</details>
