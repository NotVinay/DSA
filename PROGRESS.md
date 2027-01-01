1# DSA Mentorship Progress Tracker

- **Goal:** Build strong DSA fundamentals & pattern recognition for coding interviews
- **Languages:** Python (primary for practice; 7+ yrs Go/TS/JS background) & JavaScript
- **Current Phase:** Phase 4 — Recursion (Phase 1, 2 & 3 Complete!)
- **Current Difficulty Level:** Week 3 (Easy/Medium + Medium)
- **Start Date:** 2026-12-15

## Consistency Metrics
| Metric | Value |
| :--- | :--- |
| Current Study Streak | 6 days |
| Total Study Days | 17 |
| Total Problems Attempted | 60 |
| Total Solved Independently | 46 |
| Total Topics Covered | 15 |
| Last Study Date | 2027-01-01 |

## Topic Progress

| Phase | Topic | Status | Attempted | Independent | Needed Hint | Needed Solution | Confidence |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| Phase 1 | Big-O Complexity | Comfortable | 3 | 2 | 1 | 0 | Medium |
| Phase 1 | Arrays | Comfortable | 4 | 4 | 0 | 0 | High |
| Phase 1 | Strings | Comfortable | 4 | 3 | 1 | 0 | High |
| Phase 1 | HashMap | Comfortable | 3 | 3 | 0 | 0 | High |
| Phase 1 | HashSet | Comfortable | 3 | 3 | 0 | 0 | High |
| Phase 2 | Two Pointers | Comfortable | 5 | 4 | 1 | 0 | High |
| Phase 2 | Sliding Window | Comfortable | 4 | 3 | 1 | 0 | Medium |
| Phase 2 | Prefix Sum | Comfortable | 4 | 3 | 1 | 0 | High |
| Phase 2 | Sorting | Comfortable | 3 | 2 | 1 | 0 | Medium |
| Phase 2 | Binary Search | Comfortable | 5 | 4 | 1 | 0 | High |
| Phase 3 | Linked List | Comfortable | 8 | 6 | 2 | 0 | High |
| Phase 3 | Stack | Comfortable | 3 | 3 | 0 | 0 | High |
| Phase 3 | Queue | Comfortable | 6 | 3 | 2 | 1 | High |
| Phase 3 | Deque | Comfortable | 2 | 2 | 0 | 0 | High |
| Phase 4 | Basic Recursion | Comfortable | 3 | 1 | 2 | 0 | Medium |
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
| 2026-12-21 | Range Sum Query - Immutable | Prefix Sum | 1D Prefix Sum (`n+1` Padded) | Easy | Independent | 0 | O(n) init / O(1) query | Clean `n+1` padded `self.prefix`; remember inclusive slice `nums[l:r+1]` & negative values | No |
| 2026-12-21 | Find Pivot Index | Prefix Sum | Running Prefix vs Total Sum | Easy | Solved with hint | 1 | O(n) | Initial in-place prefix hit Python `nums[-1]` wrap-around bug at `i=0`; switched to `total_sum - prev_sum - nums[i]` (`O(1)` space) | Yes |
| 2026-12-21 | Subarray Sum Equals K | Prefix Sum | Prefix Sum + HashMap (`curr - k`) | Medium | Independent | 0 | O(n) | Independently nailed `{0: 1}` base, frequency count, and check-before-insert for `k=0` & negatives | Yes |
| 2026-12-22 | Assign Cookies | Sorting | Sort + Greedy Two Pointers | Easy | Independent | 0 | O(n log n + m log m) | Clean non-mutating `sorted()` + greedy pointer; remember sorting dominates two-pointer scan (`O(n log n + m log m)` not `O(m+n)`) | No |
| 2026-12-23 | Merge Intervals | Sorting | Interval Sorting & Merging | Medium | Independent | 0 | O(n log n) | Self-debugged 3-overlap bug by merging against `res[-1]` & handling `<2` edge cases; non-mutating `sorted()` | No |
| 2026-12-23 | Sort Colors | Sorting | 3-Way Partition (Dutch National Flag) | Medium | Solved with hint | 1 | O(n) | Built 2-pass counting sort (`count[1]` typo in `2` branch) & working 1-pass DNF in `O(1)` space | Yes |
| 2026-12-23 | Binary Search | Binary Search | Classic Iterative Binary Search | Easy | Independent | 0 | O(log n) | Clean iterative `l <= r` with overflow-safe midpoint in `O(1)` space | No |
| 2026-12-23 | Search Insert Position | Binary Search | Lower-Bound Binary Search | Easy | Independent | 0 | O(log n) | Self-caught `target > nums[-1]` edge case with `l < r`; `r = len(nums)` or `l <= r` handles it automatically | No |
| 2026-12-23 | Search in Rotated Sorted Array | Binary Search | Pivot Binary Search / Sorted Half | Medium | Independent | 0 | O(log n) | Solved via pivot find + 2 binary searches; watch `r = len(nums)` with `l <= r`; requested lower/upper bound practice | Yes |
| 2026-12-23 | Find First and Last Position of Element in Sorted Array | Binary Search | Lower + Upper Bound | Medium | Independent | 0 | O(log n) | Clean `>=` lower bound & `>` upper bound; can early-return `[-1, -1]` right after `l1` to skip 2nd search & avoid `nums[-1]` at `l2=0` | No |
| 2026-12-24 | Find the Middle Index in Array | Prefix Sum | Running Prefix vs Total Sum | Easy | Independent | 0 | O(n) | Blind revision solve cleanly with zero bugs (`O(1)` space); no HashMap needed | No |
| 2026-12-24 | Boats to Save People | Two Pointers | Sort + Greedy Two Pointers | Medium | Independent | 0 | O(n log n) | Blind unseen Medium! Rejected HashMap (`<= limit` vs `== target`), pivoted cleanly to sort + two pointers | No |
| 2026-12-24 | Reverse Linked List | Linked List | Iterative Pointer Reversal | Easy | Solved with hint | 1 | O(n) | Core logic right; needed help dropping `dummy`, looping `while curr:` (not `curr.next`), returning `prev` | Yes |
| 2026-12-24 | Merge Two Sorted Lists | Linked List | Dummy Node / Two-List Merge | Easy | Independent | 0 | O(m + n) | Solved cleanly via iPad box-arrow drawing (`O(1)` space); showed `dummy` + `tail.next = l1 or l2` cleanup | No |
| 2026-12-24 | Linked List Cycle | Linked List | Fast & Slow Pointers (Floyd's) | Easy | Independent | 0 | O(n) | Built `O(n)` `set(node)` first, then solved `O(1)` space `slow`/`fast` cleanly | No |
| 2026-12-25 | Middle of the Linked List | Linked List | Fast & Slow Pointers | Easy | Independent | 0 | O(n) | Clean Python 3 `slow`/`fast` returning 2nd middle on even lists in `O(1)` space | No |
| 2026-12-25 | Palindrome Linked List | Linked List | Fast/Slow + In-Place Reversal | Easy | Independent | 0 | O(n) | Combined fast/slow + reverse 1st half in `O(1)` space; handled odd/even cleanly (`curr2 = curr2.next` avoids 1 extra node) | No |
| 2026-12-25 | Remove Nth Node From End of List | Linked List | Mid-Jump / Dummy + Fixed-Gap Two Pointers | Medium | Independent | 0 | O(n) | Creative `slow/fast` total + mid-jump (`O(n)` / `O(1)` space); showed classic 1-pass `dummy` + `n`-gap pointer template | No |
| 2026-12-27 | Add Two Numbers | Linked List | Dummy Node + Digit Carry | Medium | Independent | 0 | O(max(m, n)) | Clean `dummy3` + `// 10` & `% 10` carry; `while l1 or l2 or carry:` eliminates `dummy1/2` & trailing `if carry` | No |
| 2026-12-27 | Reorder List | Linked List | Middle + Reverse + Interleave Merge | Medium | Solved with hint | 1 | O(n) | Initial `i%2` with `left or right` crashed on odd len; fixed cleanly with `while left and right:` + `while right:` | Yes |
| 2026-12-28 | Valid Parentheses | Stack | Matching / Nesting Stack + HashMap | Easy | Independent | 0 | O(n) | Rejected count HashMap (`([)]` order matters); clean expected-closer push + `return not stack` | No |
| 2026-12-28 | Min Stack | Stack | Auxiliary State Stack (`min_stack`) | Medium | Independent | 0 | O(1) per op | Clean parallel `min_stack` with `>=` handling duplicate minimums (`[0, 1, 0]`) | No |
| 2026-12-28 | Daily Temperatures | Stack | Monotonic Decreasing Stack | Medium | Independent | 0 | O(n) | Clean `O(n)` index stack with strict `>` for warmer; remove unused `count = 0` | Yes |
| 2026-12-29 | Backspace String Compare | Two Pointers | Reverse Scan (`O(1)` Space) | Easy | Solved with hint | 1 | O(n + m) | Chose `O(1)` reverse scan over `O(n+m)` Stack; hit `r1==-1` Python `[-1]` wrap bug; put `r1 < 0 or r2 < 0` above compare | No |
| 2026-12-29 | Minimum Size Subarray Sum | Sliding Window | Variable Window (Minimize) | Medium | Solved with hint | 1 | O(n) | Built `O(n log n)` Prefix+BS & `O(n)` Prefix+Window; drop `prefix` array for `O(1)` space; read full prompt first | Yes |
| 2026-12-29 | Find Minimum in Rotated Sorted Array | Binary Search | Modified Binary Search (Pivot / Lower Bound) | Medium | Solved with hint | 1 | O(log n) | Fixed `<` range bug to `nums[l] > nums[m]` / `nums[m] > nums[r]`; `while l < r: nums[m] <= nums[r]` is even shorter | No |
| 2026-12-29 | Number of Recent Calls | Queue | FIFO Sliding Time Window | Easy | Solved with hint | 1 | O(1) amortized | Used `if` instead of `while` on `popleft()` eviction; great catch on `<=3001` bounded `O(1)` space | No |
| 2026-12-29 | Implement Queue using Stacks | Queue | Two-Stack Amortized `O(1)` Queue | Easy | Solved with hint | 1 | O(1) amortized | Initial `self.head` used random indexing; clean `in_stack`/`out_stack` pour when empty (`self.peek()` avoids duplicate pour) | Yes |
| 2026-12-29 | Design Circular Queue | Queue | Fixed-Capacity Ring Buffer (`% k`) | Medium | Needed solution | 0 | O(1) per op | Referred to articles for `-1` ring buffer logic; watch `&` vs `and` in Python; `head + count` avoids `-1` cases | Yes |
| 2026-12-30 | Design Circular Deque | Deque | Fixed-Capacity Ring Buffer (`% k`) | Medium | Independent | 0 | O(1) per op | Nailed from scratch! Fixed `and`, `_prevIndex` `(i-1)%k`; note `(i-1+k)%k` in Go/JS | No |
| 2026-12-30 | Reveal Cards In Increasing Order | Deque | Reverse Simulation (`deque`) | Medium | Independent | 0 | O(n log n) | Reverse-engineered steps on iPad cleanly (`pop()` -> `appendleft()`); `if dq:` trims `if/else` | No |
| 2026-12-30 | Number of Students Unable to Eat Lunch | Queue | FIFO Queue Rotation / Counting (`O(n)`) | Easy | Independent | 0 | O(n²) | Clean `deque` rotation with `l = len(dq)` guard; noted `O(n)` / `O(1)` frequency count optimization | No |
| 2026-12-30 | Time Needed to Buy Tickets | Queue | Round-Robin Queue Simulation / Math (`O(n)`) | Easy | Independent | 0 | O(n * m) | Clever `(k - 1) % len(dq)` index tracking; showed `O(n)`/`O(1)` single-pass `min` shortcut | No |
| 2026-12-30 | Dota2 Senate | Queue | Round-Robin Simulation (Pending Bans) | Medium | Independent | 0 | O(n) | Original single-`deque` + floating `bans` + `bans[opp] >= len(dq)` early-win proof! | No |
| 2026-12-31 | Fibonacci Number | Basic Recursion | Two-Branch Recursion | Easy | Independent | 0 | O(2^n) | Clean recursive code; thought time was `O(2n-1)` instead of `O(2^n)` exponential (stack space is `O(n)`) | Yes |
| 2026-12-31 | Power of Two | Basic Recursion | Halving Recursion (`O(log n)`) | Easy | Solved with hint | 1 | O(log n) | Missing `n <= 0` base case caused `n = 0` `RecursionError`; use `n // 2` not `n / 2`; `n > 0 and n & (n-1) == 0` is `O(1)` | No |
| 2027-01-01 | Pow(x, n) | Basic Recursion | Fast Exponentiation (`O(log n)`) | Medium | Solved with hint | 1 | O(log n) | Fixed duplicate-call `O(n)` timeout using `myPow(..., 2)`; missing `n == 0` guard caused `RecursionError` & `1/0.0`; prefer `half = ...; half * half` | Yes |

## Spaced Revision Queue

| Problem / Concept | Last Attempted | Next Review Due | Interval | Notes |
| :--- | :--- | :--- | :--- | :--- |
| Number of Good Pairs (Pair Counting & `i < j` Big-O) | 2026-12-18 | 2026-12-25 | 1 week | Passed 3-day check (`O(n²)` & `k*(k-1)//2 = 6` solid); re-check in 1 week |
| Group Anagrams (`ord()` & 26-letter ASCII key) | 2026-12-29 | 2027-01-12 | 2 weeks | Passed 0-clue check cleanly from scratch; re-check in 2 weeks |
| Container With Most Water (Greedy Two Pointers Signal) | 2026-12-21 | 2026-12-28 | 1 week | Passed 2-day check (spotted Two Pointers & sorted x-axis clue); remember run full `left < right` eliminating shorter wall |
| Find Pivot Index (`O(1)` Running Prefix vs Total Sum) | 2026-12-24 | 2026-12-31 | 1 week | Passed 3-day blind check cleanly via LC 1991 (`O(1)` space, zero bugs); re-check in 1 week |
| Subarray Sum Equals K (Prefix Sum + HashMap) | 2026-12-31 | 2027-01-14 | 2 weeks | Passed 1-week 0-clue check cleanly (`seen = {0: 1}`, `curr_sum - k`); use running `curr_sum` var; re-check in 2 weeks |
| Sort Colors (Dutch National Flag 3-Way Partition) | 2026-12-23 | 2026-12-26 | 3 days | Practice 3-pointer `low/mid/high` invariant from memory |
| Search in Rotated Sorted Array (1-Pass & Pivot Lower Bound) | 2026-12-31 | 2027-01-07 | 1 week | Nailed 1-pass `nums[l] <= nums[m]` cleanly! Re-check in 1 week |
| Reverse Linked List (`prev, curr, temp` pointer reversal) | 2026-12-27 | 2027-01-03 | 1 week | Wrote `reverseList` cleanly from scratch inside LC 2 draft; re-check in 1 week |
| Reorder List (Middle + Reverse + Interleave) | 2026-12-27 | 2026-12-30 | 3 days | Practice pair-interleaving (`left.next = right; right.next = nxt1`) without `NoneType` slip |
| Daily Temperatures (Monotonic Stack) | 2026-12-29 | 2027-01-05 | 1 week | Passed 0-clue Monotonic Stack check cleanly from scratch; re-check in 1 week |
| Minimum Size Subarray Sum (Minimize Sliding Window) | 2026-12-29 | 2027-01-01 | 3 days | Practice `O(1)` space shrink-while-valid (`curr_sum >= target`) & careful prompt reading |
| Implement Queue using Stacks (`in_stack` / `out_stack`) | 2026-12-29 | 2027-01-01 | 3 days | Re-verify pouring only when `out_stack` is empty using pure stack ops |
| Design Circular Queue (Ring Buffer `% k`) | 2026-12-29 | 2027-01-01 | 3 days | Re-implement cleanly from scratch (try `head + count` to avoid `-1` special cases) |
| Fibonacci Recursion Complexity (`O(2^n)` time vs `O(n)` stack) | 2026-12-31 | 2027-01-03 | 3 days | Verify branching recursion time (`O(branches^depth)`) vs active path stack space (`O(depth)`) |
| Pow(x, n) (`n == 0` guard & single `half` call) | 2027-01-01 | 2027-01-04 | 3 days | Re-verify `n == 0` before `1 / x` & `half * half` in `O(log n)` |
