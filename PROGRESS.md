# DSA Mentorship Progress Tracker

- **Goal:** Build strong DSA fundamentals & pattern recognition for coding interviews
- **Languages:** Python (primary for practice; 7+ yrs Go/TS/JS background) & JavaScript
- **Current Phase:** Phase 2 — Core Interview Patterns (Phase 1 Foundations Complete!)
- **Current Difficulty Level:** Week 1–2 (Mostly Easy)
- **Start Date:** 2026-12-15

## Consistency Metrics
| Metric | Value |
| :--- | :--- |
| Current Study Streak | 7 days |
| Total Study Days | 7 |
| Total Problems Attempted | 23 |
| Total Solved Independently | 21 |
| Total Topics Covered | 7 |
| Last Study Date | 2026-12-21 |

## Topic Progress

| Phase | Topic | Status | Attempted | Independent | Needed Hint | Needed Solution | Confidence |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| Phase 1 | Big-O Complexity | Comfortable | 3 | 2 | 1 | 0 | Medium |
| Phase 1 | Arrays | Comfortable | 4 | 4 | 0 | 0 | High |
| Phase 1 | Strings | Comfortable | 4 | 3 | 1 | 0 | High |
| Phase 1 | HashMap | Comfortable | 3 | 3 | 0 | 0 | High |
| Phase 1 | HashSet | Comfortable | 3 | 3 | 0 | 0 | High |
| Phase 2 | Two Pointers | Comfortable | 3 | 3 | 0 | 0 | Medium |
| Phase 2 | Sliding Window | Comfortable | 3 | 3 | 0 | 0 | Medium |
| Phase 2 | Prefix Sum | Not Started | 0 | 0 | 0 | 0 | Low |
| Phase 2 | Sorting | Not Started | 0 | 0 | 0 | 0 | Low |
| Phase 2 | Binary Search | Not Started | 0 | 0 | 0 | 0 | Low |
| Phase 3 | Linked List | Not Started | 0 | 0 | 0 | 0 | Low |
| Phase 3 | Stack | Not Started | 0 | 0 | 0 | 0 | Low |
| Phase 3 | Queue | Not Started | 0 | 0 | 0 | 0 | Low |
| Phase 3 | Deque | Not Started | 0 | 0 | 0 | 0 | Low |
| Phase 4 | Basic Recursion | Not Started | 0 | 0 | 0 | 0 | Low |
| Phase 4 | Recursion Trees | Not Started | 0 | 0 | 0 | 0 | Low |
| Phase 4 | Backtracking Fundamentals | Not Started | 0 | 0 | 0 | 0 | Low |
| Phase 5 | Binary Trees | Not Started | 0 | 0 | 0 | 0 | Low |
| Phase 5 | Tree DFS | Not Started | 0 | 0 | 0 | 0 | Low |
| Phase 5 | Tree BFS | Not Started | 0 | 0 | 0 | 0 | Low |
| Phase 5 | BST | Not Started | 0 | 0 | 0 | 0 | Low |
| Phase 6 | Heap / Priority Queue | Not Started | 0 | 0 | 0 | 0 | Low |
| Phase 6 | Top K Patterns | Not Started | 0 | 0 | 0 | 0 | Low |
| Phase 7 | Graph Representation | Not Started | 0 | 0 | 0 | 0 | Low |
| Phase 7 | Graph BFS & DFS | Not Started | 0 | 0 | 0 | 0 | Low |
| Phase 7 | Connected Components | Not Started | 0 | 0 | 0 | 0 | Low |
| Phase 7 | Topological Sort | Not Started | 0 | 0 | 0 | 0 | Low |
| Phase 8 | Dynamic Programming (Top-Down) | Not Started | 0 | 0 | 0 | 0 | Low |

## Problem History

| Date | Problem | Topic | Pattern | Difficulty | Result | Hints Used | Time Complexity | Mistakes / Notes | Revision Needed |
| :--- | :--- | :--- | :--- | :--- | :--- | :---: | :--- | :--- | :--- |
| 2026-12-15 | Kids With the Greatest Number of Candies | Big-O Complexity | Two-Pass Linear Scan | Easy | Independent | 0 | O(n) | Initially tried complex 1-pass; simplified cleanly to 2-pass; watch `0` init if negatives allowed | No |
| 2026-12-15 | Richest Customer Wealth | Big-O Complexity | 2D Grid Traversal | Easy | Independent | 0 | O(m * n) | Clean nested loop; suggested Pythonic `for row in accounts` & `sum`/`max` | No |
| 2026-12-15 | Number of Good Pairs | Big-O Complexity | HashMap Frequency + Pair Counting | Easy | Solved with hint | 1 | O(n) | Thought `i<j` loop was `O(n log n)` instead of `O(n²)`; used `count//2` initially then derived `k*(k-1)//2`; use `//` not `/` in Python 3 | Yes |
| 2026-12-15 | Move Zeroes | Arrays | In-Place Write Pointer | Easy | Independent | 0 | O(n) | Clean 2-pass in-place compaction in `O(1)` space | No |
| 2026-12-15 | Remove Duplicates from Sorted Array | Arrays | In-Place Write Pointer | Easy | Independent | 0 | O(n) | Bonus practice; clean `O(1)` space; `left` and `k` are identical so `k` & `lastVal` can be omitted | No |
| 2026-12-15 | Best Time to Buy and Sell Stock | Arrays | One-Pass Running Minimum | Easy | Independent | 0 | O(n) | Correctly identified `O(n²)` brute force and optimal `O(n)` / `O(1)` solution using `float("inf")` | No |
| 2026-12-15 | Merge Sorted Array | Arrays | Reverse In-Place Merge | Easy | Independent | 0 | O(m + n) | Optimal right-to-left merge; watch `O(2)` -> `O(1)` and `0 <= m, n` | No |
| 2026-12-17 | Length of Last Word | Strings | Reverse Scan (`O(1)` Space) | Easy | Solved with hint | 1 | O(n) | Initially used `list(s)` + `[::-1]` (`O(n)` space); switched to `reversed(s)` for true `O(1)` space | No |
| 2026-12-17 | Valid Palindrome | Strings | Opposite-End Scan (`O(1)` Space) | Easy | Independent | 0 | O(n) | Clean `left`/`right` skip + char-level `.lower()` keeps `O(1)` space | No |
| 2026-12-17 | Longest Common Prefix | Strings | Vertical String Scan | Easy | Independent | 0 | O(m * n) | Clean `minLength` guard + `"".join(chars)`; watch `O(n)` space of `chars` (can slice `strs[0][:i]` once at end) | No |
| 2026-12-17 | Two Sum | HashMap | Complement / Seen-Index Lookup | Easy | Independent | 0 | O(n) | Clean one-pass `dict` lookup; checked `target - n` before inserting | No |
| 2026-12-17 | Valid Anagram | HashMap | Frequency Balance (+1 / -1) | Easy | Independent | 0 | O(n) | Optimal `dict` balance approach (Unicode-ready); watch `sorted()` is `O(n log n)` not `O(n)` & add `len` early exit | No |
| 2026-12-17 | Group Anagrams | HashMap | Canonical Key Grouping | Medium | Independent | 0 | O(n * m) | Solved both `O(n * m log m)` sorted-key & `O(n * m)` 26-count `tuple` key; reuse `key` instead of `tuple(counts)` twice | Yes |
| 2026-12-18 | Contains Duplicate | HashSet | Seen-Element Detection | Easy | Independent | 0 | O(n) | Compared `len(set(nums))` vs early-exit `seen` loop cleanly | No |
| 2026-12-18 | Intersection of Two Arrays | HashSet | Set Intersection / Lookup | Easy | Independent | 0 | O(m + n) | Clean `list(set(nums1) & set(nums2))`; noted `O(min(m,n))` space optimization | No |
| 2026-12-18 | Longest Consecutive Sequence | HashSet | Sequence Start Detection | Medium | Independent | 0 | O(n) | Built both `O(n log n)` sort & `O(n)` HashSet; watch mutating `for`-loop var & dry-run state updates (`base = n`) | No |
| 2026-12-19 | Squares of a Sorted Array | Two Pointers | Opposite-End Extremes + Reverse Fill | Easy | Independent | 0 | O(n) | Clean `left <= right` loop; explained why `<=` & why output array is needed | No |
| 2026-12-19 | Two Sum II - Input Array Is Sorted | Two Pointers | Converging Sorted Pair Sum | Medium | Independent | 0 | O(n) | Clean `O(1)` space two pointers; handled 1-indexed return `[l+1, r+1]` | No |
| 2026-12-19 | Container With Most Water | Two Pointers | Greedy Converging Two Pointers | Medium | Independent | 0 | O(n) | Built `O(n²)` & `O(n)` cleanly; clarify asked for area not indices; practice recognizing greedy elimination signal unseen | Yes |
| 2026-12-19 | Check If a String Is a Prefix of Array | Strings | Character-Pointer Stream Match (`O(1)` Space) | Easy | Independent | 0 | O(len(s)) | Bonus independent solve; true complexity is `O(len(s))` early-exit & `O(1)` space; avoid `str` var name | No |
| 2026-12-20 | Maximum Average Subarray I | Sliding Window | Fixed-Size Sliding Window | Easy | Independent | 0 | O(n) | Optimal `O(n)` slide + single division at end; note `nums[:k]` allocates `O(k)` slice (use `range(k)` for true `O(1)` space) | No |
| 2026-12-21 | Contains Duplicate II | Sliding Window | Fixed Window + HashSet | Easy | Independent | 0 | O(n) | Built `O(n)` space `dict` first, then independently optimized to `O(min(n, k))` space `set` window; handles `k=0` cleanly | No |
| 2026-12-21 | Longest Substring Without Repeating Characters | Sliding Window | Variable Window + HashSet | Medium | Independent | 0 | O(n) | Fixed `maxCount=0` for `""` from brute force review; clean `O(2n)` `set` window; practice blind pattern spotting | No |

## Spaced Revision Queue

| Problem / Concept | Last Attempted | Next Review Due | Interval | Notes |
| :--- | :--- | :--- | :--- | :--- |
| Number of Good Pairs (Pair Counting & `i < j` Big-O) | 2026-12-18 | 2026-12-25 | 1 week | Passed 3-day check (`O(n²)` & `k*(k-1)//2 = 6` solid); re-check in 1 week |
| Group Anagrams (`ord()` & 26-letter ASCII key) | 2026-12-20 | 2026-12-27 | 1 week | Passed 3-day `ord()` check (`ord(ch) - ord("a")` clean); remind `tuple(freq)` for hashable key; re-check in 1 week |
| Container With Most Water (Greedy Two Pointers Signal) | 2026-12-19 | 2026-12-22 | 3 days | Test recognizing two-boundary greedy elimination on an unseen unsorted array |
