# Coding Core — What to Know Well, What to Skip

> **Start here.** This doc sets the priorities. The others are reference:
> [patterns.md](patterns.md) (code templates, tricks) · [ai_era_coding.md](ai_era_coding.md) (explaining the why) · [lc_quickref.md](lc_quickref.md) (one-line recognition) · [study_plan.md](study_plan.md) (full problem list and review exams)
>
> The coding round is a gate. Prepare enough to pass, then stop.

## Contents

1. [How to use this](#how-to-use-this)
2. [Priorities](#priorities)
3. [Core topics](#core-topics) — 12 sections, the basics for each
4. [Tier 2 in one line each](#tier-2-in-one-line-each)
5. [Every planned problem by priority](#every-planned-problem-by-priority)

---

## How to Use This

**Step 1: take the cold test.** Five mediums, blank editor, no AI, 30 minutes each including saying the why out loud: **LC 735, 752, 986, 767, 1472**. Swap any you remember. Don't look up their patterns first.

- **4–5 solved:** you're at the bar. Do 1–2 problems a week and put the rest of the time into design.
- **3 or fewer:** the ones you missed are your study list. Go to those sections below, not to the start.

**Step 2: for each core topic,** cover the "Say why" line and say it yourself. If you can't, you memorized that topic. Read the section, then solve one practice problem by hand.

**Read a template in `patterns.md` only after trying the problem.** Reading it first turns the solve into typing.

---

## Priorities

| Tier | Topics | Goal |
|---|---|---|
| **1. Know well** | Hash map + prefix sum · two pointers · sliding window · binary search · stack · intervals · graph BFS/DFS · trees · topological sort · heap · basic DP · class design | Code it cold and explain why |
| **1. Practice for your targets** | Small class design, parsing, state machines: [coinbase_vo](problems/coinbase_vo/) and [coinbase_oa](problems/coinbase_oa/) | Your main drill set. Closest to real work |
| **2. Know the idea** | Union-find · backtracking · trie · linked list · Dijkstra · monotonic deque · greedy · matrix · 2D DP and knapsack · basic concurrency | Recognize it, explain it, solve one |
| **3. Optional** | LFU cache · calculator with nesting · median of two sorted arrays · Bellman-Ford · minimum spanning tree · DP + binary search · bit tricks · one-trick problems | Only if a company's recent reports mention it |
| **4. Skip** | Segment tree / BIT · KMP / Rabin-Karp · Manacher · suffix array · heavy-light decomposition · A* | Know the name, nothing more |

**A company can move a topic up.** Check its `companies/*/prep_*.md` before a loop.

---

## Core Topics

### 1. Hash Map and Prefix Sum

**Idea:** remember what you've seen, so you can look it up instead of searching again.
**At work:** idempotency keys, deduplication, batching GraphQL lookups.

**Know:**
- Lookup and insert are O(1) on average. The cost is O(n) memory.
- The key is the design decision. Anagrams: sorted letters or letter counts. Two Sum: the value, mapped to its index.
- **Prefix sum:** the sum of `i..j` is `prefix[j] - prefix[i-1]`. To count subarrays summing to K, look up `prefix - K` in a map of earlier prefix sums.
- Start that map with `{0: 1}`, or you miss subarrays starting at index 0.

**Say why:** "I keep asking 'have I seen X?', so I trade memory to make that question O(1)."
**Breaks when:** you need sorted order or ranges. Use a `TreeMap` or sorting.
**Practice:** 49, 560 · **More:** [Prefix Sum](patterns.md#prefix-sum--hashmap)

### 2. Two Pointers

**Idea:** in sorted data, one comparison can rule out a whole group of answers.
**At work:** merging two sorted lists or result pages.

**Know:**
- Sum too small, move left up. Too big, move right down. Each move safely discards one element.
- O(n) time and O(1) memory once sorted. Sorting costs O(n log n) and loses the original indexes.
- 3Sum: sort, fix one number, run two pointers on the rest. O(n²). Skip duplicates at both levels.
- Same-direction version: a slow "write" pointer and a fast "read" pointer, for removing items in place.

**Say why:** "It's sorted, so if this pair is too small, the left number is too small with everything else that's left. I can drop it."
**Breaks when:** the data isn't sorted and you need original positions. Use a hash map.
**Practice:** 15 · **More:** [Two Pointers](patterns.md#two-pointers)

### 3. Sliding Window

**Idea:** for a contiguous range, update the last answer instead of recomputing it.
**At work:** rate limiting, "errors in the last 5 minutes."

**Know:**
- Grow on the right. When the window breaks the rule, shrink from the left.
- It's O(n) even with a nested `while`, because each element enters once and leaves at most once.
- **Longest:** update the answer after the window is valid again. **Shortest:** update it while the window is still valid.
- Exactly K = at most K − at most (K − 1).

**Say why:** "If this window is already invalid, making it longer can't fix it, so I never need to move the left edge back."
**Breaks when:** you want a target sum and there are **negative numbers**. Growing no longer always raises the sum. Use prefix sum and a hash map.
**Practice:** 3, 424 · **More:** [Sliding Window](patterns.md#sliding-window)

### 4. Binary Search

**Idea:** if the answer flips from "no" to "yes" exactly once, find the flip by halving.
**At work:** database index lookups, `git bisect`.

**Know:**
- The real requirement is that single flip, not a sorted array.
- **Exact match:** `while (lo <= hi)`, then `mid + 1` or `mid - 1`.
- **First "yes":** `while (lo < hi)`, `hi = mid` when yes, `lo = mid + 1` when no. Don't mix the two forms.
- **Search on the answer:** "smallest capacity that works." Write `works(x)`, then binary search on x.
- Rotated array: one half is always sorted. Check whether the target is inside it.
- Use `lo + (hi - lo) / 2` to avoid overflow.

**Say why:** "If capacity x works, anything larger works too, so each check rules out half the range."
**Breaks when:** the condition can flip back and forth.
**Practice:** 34, 33 · **More:** [Binary Search](patterns.md#binary-search)

### 5. Stack

**Idea:** the most recent unfinished thing gets finished first.
**At work:** nested JSON, function calls.

**Know:**
- **Nesting:** push on open, pop on close. At the end the stack must be empty.
- **Monotonic stack:** holds items still waiting for an answer. For "next greater," pop everything smaller than the current item, because the current item is their answer.
- O(n), because each item is pushed once and popped at most once.
- Store indexes, not values, when you need distances.
- In Java, use `ArrayDeque`, not `Stack`.

**Say why:** "These days are all waiting for a warmer one. When it arrives, it answers the most recent ones first."
**Breaks when:** you need the k-th greater element, or any order other than most recent first.
**Practice:** 394, 739 · **More:** [Stack Patterns](patterns.md#stack-patterns)

### 6. Intervals

**Idea:** sort first, and then only neighbors can matter.
**At work:** bookings, maintenance windows, on-call schedules.

**Know:**
- **Merge:** sort by **start**. If the next start is before the current end, extend with `max(end)`.
- **Keep the most non-overlapping:** sort by **end** and take whichever finishes first.
- **Rooms needed:** sort by start, keep a min-heap of end times. Heap size is the number in use.
- Two intervals overlap when `a.start < b.end && b.start < a.end`. Ask whether touching ends count.

**Say why:** "Finishing earliest leaves the most room for everything after it, so that choice never hurts."
**Breaks when:** intervals have different values or weights. Greedy fails, so use DP.
**Practice:** 56, 253, 435 · **More:** [Intervals](patterns.md#intervals)

### 7. Graph BFS and DFS

**Idea:** visit everything reachable, once each. BFS goes level by level, DFS goes deep first.
**At work:** service dependency maps, finding everything an outage affects.

**Know:**
- Both are O(V + E). On a grid, that's rows × columns.
- **BFS gives the shortest path when every step costs the same.** DFS doesn't.
- Mark nodes visited when you **add** them to the queue, not when you remove them. Otherwise they get queued twice.
- **Several starting points:** put them all in the queue at the start.
- DFS recursion can overflow the stack on a large grid. Offer BFS or an explicit stack.

**Say why:** "BFS reaches everything at distance 1 before distance 2, so the first time I reach the target is the shortest way."
**Breaks when:** steps have different costs. Use Dijkstra.
**Practice:** 200, 994, 133 · **More:** [Graph Algorithms](patterns.md#graph-algorithms)

### 8. Trees

**Idea:** solve both children, then combine. Trust the recursion.
**At work:** folder structures, nested comments, category trees.

**Know:**
- Ask one question: **what does each call return to its parent?** Often that differs from the final answer, which you track separately.
- O(n) time and O(h) memory, where h is the height. A lopsided tree makes h = n.
- **Lowest common ancestor:** if both sides return something, this node is the answer.
- **Valid BST:** pass a min and max down. Comparing only with direct children is the classic bug.
- Inorder traversal of a BST is sorted. Level order is BFS.

**Say why:** "Each node only needs its children's results, so one pass bottom-up is enough."
**Breaks when:** nodes can have several parents or cycles. It's a graph, so add a visited set.
**Practice:** 236, 98, 102 · **More:** [Tree](patterns.md#tree)

### 9. Topological Sort

**Idea:** put things in an order where every dependency comes first.
**At work:** job pipelines, build order. In your deal builder, fees couldn't be calculated before trade-in.

**Know:**
- Draw the edge from **prerequisite to dependent**. Reversing it is the most common mistake.
- **In-degree** is the number of unmet dependencies. Start with every node at zero, process it, reduce its neighbors, and add any that reach zero.
- **Cycle check:** if you processed fewer than n nodes, there's a cycle and no valid order.
- "Can it be done?" and "in what order?" are the same algorithm.
- O(V + E). The order usually isn't unique. Use a heap instead of a queue if they want the smallest first.
- Include nodes with no edges.

**Say why:** "A node with no unmet dependencies is always safe to do next. If none exists and work remains, those nodes are waiting on each other."
**Breaks when:** there's a cycle, or the edges have no direction.
**Practice:** 207, 210 · **More:** [Topological Sort](patterns.md#topological-sort)

### 10. Heap

**Idea:** always get the smallest (or largest) without sorting everything.
**At work:** priority queues, delayed jobs, merging sorted streams.

**Know:**
- Peek is O(1). Add and remove-top are O(log n). Removing an arbitrary item is O(n).
- **K largest needs a min-heap of size K.** The top is the weakest one you kept, so it's the one to evict. O(n log k).
- **Merge K sorted lists:** the heap holds one item per list.
- **Running median:** two heaps, one for each half, kept balanced.
- Java's `PriorityQueue` is a min-heap. Compare with `Integer.compare(a, b)`, since `a - b` can overflow.

**Say why:** "I only need the top K, so sorting all n does work I never use."
**Breaks when:** you need everything in order (sort), or often delete from the middle (`TreeMap`).
**Practice:** 215, 347 · **More:** [Heap](patterns.md#heap--priority-queue-patterns)

### 11. Basic DP

**Idea:** recursion that caches its results, because the same smaller problem keeps coming back.
**At work:** any memoized function.

**Know:**
- Answer four questions in order: **What's the state? What are the choices? What's the base case? What order do I fill it in?**
- Start with recursion plus a cache. Convert to a table only if asked, or to save memory.
- Time = number of states × work per state.
- For "minimum," mark impossible states with a value you can add 1 to safely, such as `amount + 1`.
- **DP or greedy?** Look for a counterexample. Coins {1, 3, 4} for 6: greedy gives 4+1+1, but 3+3 is better.

**Say why:** "The best answer for 11 depends only on the best answers for smaller amounts, and those repeat, so I store them."
**Breaks when:** states depend on each other in a cycle.
**Stop here:** know 1D DP well. 2D and knapsack are Tier 2. Anything beyond is optional.
**Practice:** 198, 322, 139 · **More:** [Dynamic Programming](patterns.md#dynamic-programming)

### 12. Class Design, Parsing, and State Machines

**Idea:** a small, working piece of software with changing requirements. **This is your priority set, and the closest to your real experience.**

**Know:**
- Before coding, ask: which operations, which is most frequent, how big, what's invalid, and is it concurrent?
- Choose the data structure from the most frequent operation, and say so.
- **LRU cache:** a hash map finds the item, a doubly linked list keeps the order. Both O(1). `LinkedHashMap` is fine if they allow it, but know what's inside.
- **State machine:** list the states and allowed moves first. Reject anything else.
- **Parsing:** split only as far as you need, and decide what to do with a bad line.
- Get a simple version working, then extend it. Keep a few test cases as you go.

**Say why:** "Reads are the common case, so I index by user and accept a slightly slower write."
**Practice:** 146, 380, 981, then [crypto orders](problems/coinbase_vo/4_crypto_order_event_processing.md), [query pagination](problems/coinbase_vo/1_query_pagination.md), [log parser](problems/coinbase_vo/8_log_file_parser.md), and [bank system](problems/coinbase_oa/bank_system.md)

---

## Tier 2 in One Line Each

| Topic | What to remember | One problem |
|---|---|---|
| [Union-find](patterns.md#union-find) | Tracks groups as connections arrive one at a time. If everything is known up front, BFS/DFS is simpler | 684 |
| [Backtracking](patterns.md#backtracking) | Choose, recurse, undo. For "list all," not "count all" | 46 |
| Trie | A tree of letters. For prefix lookups across many words | 208 |
| [Linked list](patterns.md#linked-list-tricks) | Dummy head, fast/slow pointers, reverse in place | 206 |
| [Dijkstra](patterns.md#dijkstras) | BFS with a heap, for different step costs. No negative weights | 743 |
| Monotonic deque | Window max or min in O(n) | 239 |
| [Greedy](patterns.md#greedy) | Only if the best local choice provably never hurts. Look for a counterexample | 621 |
| [Matrix](patterns.md#matrix-tricks) | Rotate = transpose, then reverse each row. Spiral = shrink four edges | 54 |
| 2D DP and knapsack | Two strings or a grid give `dp[i][j]`. Knapsack: use each item once → loop capacity downward | 1143 |
| Basic concurrency | Lock shared state, wait in a `while` loop, never check then act without a lock | 1188 |

---

## Every Planned Problem by Priority

Replaces "do all 106." Work top to bottom, and stop when you pass the cold test. *Italic* = not in `study_plan.md`, listed in the quick reference or review exams.

**Tier 1: must (28)**

| Topic | Problems |
|---|---|
| Hash map, prefix sum | 49, 560 |
| Two pointers | 15 |
| Sliding window | 3, 424 |
| Binary search | 33, *34* |
| Stack | 394, 739 |
| Intervals | 56, 253, 435 |
| Graph | 133, 200, 994 |
| Trees | *98*, 102, 236 |
| Topological sort | 207, 210 |
| Heap | 215, 347 |
| Basic DP | 139, 198, 322 |
| Class design | 146, 380, 981 |

**Tier 2: good to have**

| Topic | Problems |
|---|---|
| Arrays, windows, prefix | 238, 525, 209, 567, 76 (H), 239 (H), 42 (H), 53 |
| Graph, union-find | 417, 323, 684, 721, *743* |
| Trees, trie | 297 (H), 208 |
| Heap, intervals, greedy | 23 (H), 295 (H), 973, 57, 621 |
| DP | 300, 518, 416, 62, 1143 |
| Backtracking, linked list, matrix | 46, 79, 17, 206, 141, 876, 48, 54 |
| Design, concurrency | 1396 (done), 362, 355, 1166, 588 (H), 227, 528, 1188 |

**Tier 3: optional, or when a company calls for it**

| Topic | Problems |
|---|---|
| Window and prefix variants | 438, 1004, 30 (H), 727 (H), 159, 1438, 862 (H), 523, 974, 304, 271 |
| Harder graph | 127 (H), 269 (H), 399, 787 |
| Harder DP and intervals | 91, 152, 72, 1235 (H), 759 (H), 134 |
| Harder structures | 460 (H), 716 (H), 895 (H), 212 (H), 84 (H), 224 (H), 772 (H), 4 (H), 51 (H), 25 (H), 142 |
| One-trick and bits | 169, 75, 41 (H), 382, 164, 211, 31, 191, 338 |
| Company-specific | Airbnb: 68 (H), 336 (H) · Pinterest: 277, 632 (H) · OpenAI: 1117, 1116, 284 |
