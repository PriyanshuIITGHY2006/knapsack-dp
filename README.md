# Knapsack DP: From Basics to Advanced

---

## Table of Contents

1. [0/1 Knapsack — The Foundation](#1-01-knapsack--the-foundation)
2. [Unbounded Knapsack](#2-unbounded-knapsack)
3. [Bounded Knapsack](#3-bounded-knapsack)
4. [Subset Sum and Counting Variants](#4-subset-sum-and-counting-variants)
5. [Group Knapsack](#5-group-knapsack)
6. [Multi-Dimensional Knapsack](#6-multi-dimensional-knapsack)
7. [Tree Knapsack (Dependent Items)](#7-tree-knapsack-dependent-items)
8. [Meet in the Middle](#8-meet-in-the-middle)
9. [Bitset Optimization](#9-bitset-optimization)
10. [FPTAS and Approximation](#10-fptas-and-approximation)
11. [Problem Taxonomy and Quick Reference](#11-problem-taxonomy-and-quick-reference)

---

## 1. 0/1 Knapsack — The Foundation

### 1.1 Problem Statement

Given `n` items each with weight `w[i]` and value `v[i]`, and a knapsack of capacity `W`, choose a subset of items to maximize total value without exceeding total weight `W`. Each item can be selected at most once.

**Formally:** Maximize `Σ v[i] * x[i]` subject to `Σ w[i] * x[i] ≤ W`, where `x[i] ∈ {0, 1}`.

### 1.2 Why Greedy Fails

The greedy strategy of always picking the item with the best value-to-weight ratio does not work. Example:

```
W = 10
Item 1: weight=6, value=6  (ratio 1.0)
Item 2: weight=5, value=5  (ratio 1.0)
Item 3: weight=5, value=5  (ratio 1.0)

Greedy picks item 1 → value 6 (no room for both others)
Optimal: pick items 2 and 3 → value 10
```

The optimal substructure is not preserved by the greedy choice.

### 1.3 Recursive Formulation

Define `f(i, cap)` = maximum value using items `i..n-1` with remaining capacity `cap`.

**Recurrence:**
```
f(i, cap) = max(
    f(i+1, cap),                       // skip item i
    v[i] + f(i+1, cap - w[i])          // take item i, if w[i] <= cap
)
f(n, cap) = 0   (base case: no items left)
```

At each step, there are exactly two choices. Recursion has exponential branching without memoization.

### 1.4 Top-Down (Memoization)

```cpp
#include <bits/stdc++.h>
using namespace std;

const int MAXN = 305, MAXW = 100005;
int n, W;
int w[MAXN], v[MAXN];
int memo[MAXN][MAXW];

int solve(int i, int cap) {
    if (i == n) return 0;
    if (memo[i][cap] != -1) return memo[i][cap];
    int res = solve(i + 1, cap);               // skip
    if (w[i] <= cap)
        res = max(res, v[i] + solve(i + 1, cap - w[i])); // take
    return memo[i][cap] = res;
}

int main() {
    cin >> n >> W;
    for (int i = 0; i < n; i++) cin >> w[i] >> v[i];
    memset(memo, -1, sizeof(memo));
    cout << solve(0, W) << "\n";
}
```

**Complexity:** Time O(n * W), Space O(n * W) for memo table plus O(n) stack depth.

Each state (i, cap) is computed at most once. Total states = n * W.

### 1.5 Bottom-Up (Tabulation)

Define `dp[i][j]` = max value using items `0..i-1` with capacity at most `j`.

**Recurrence (1-indexed items):**
```
dp[0][j] = 0  for all j
dp[i][j] = dp[i-1][j]                          if w[i-1] > j
dp[i][j] = max(dp[i-1][j], dp[i-1][j-w[i-1]] + v[i-1])   otherwise
```

```cpp
int main() {
    cin >> n >> W;
    vector<int> w(n), v(n);
    for (int i = 0; i < n; i++) cin >> w[i] >> v[i];

    vector<vector<int>> dp(n + 1, vector<int>(W + 1, 0));
    for (int i = 1; i <= n; i++) {
        for (int j = 0; j <= W; j++) {
            dp[i][j] = dp[i-1][j];
            if (w[i-1] <= j)
                dp[i][j] = max(dp[i][j], dp[i-1][j - w[i-1]] + v[i-1]);
        }
    }
    cout << dp[n][W] << "\n";
}
```

### 1.6 1D Space Optimization

`dp[i][j]` only depends on row `i-1`. We can collapse to a 1D array, but we must be careful:

- If we update `dp[j]` using the updated `dp[j - w[i]]` in the same pass, item `i` could be counted multiple times (which is the unbounded case).
- To preserve 0/1 semantics, iterate **j from W down to w[i]**. This ensures `dp[j - w[i]]` is still the "before item i" value.

```cpp
int main() {
    cin >> n >> W;
    vector<int> w(n), v(n);
    for (int i = 0; i < n; i++) cin >> w[i] >> v[i];

    vector<int> dp(W + 1, 0);
    for (int i = 0; i < n; i++) {
        for (int j = W; j >= w[i]; j--) {    // RIGHT to LEFT
            dp[j] = max(dp[j], dp[j - w[i]] + v[i]);
        }
    }
    cout << dp[W] << "\n";
}
```

**Complexity:** Time O(n * W), Space O(W).

### 1.7 Reconstruction: Which Items Were Chosen?

The 1D optimization discards row information. For reconstruction, keep the full 2D table.

```cpp
int main() {
    cin >> n >> W;
    vector<int> w(n), v(n);
    for (int i = 0; i < n; i++) cin >> w[i] >> v[i];

    vector<vector<int>> dp(n + 1, vector<int>(W + 1, 0));
    for (int i = 1; i <= n; i++)
        for (int j = 0; j <= W; j++) {
            dp[i][j] = dp[i-1][j];
            if (w[i-1] <= j)
                dp[i][j] = max(dp[i][j], dp[i-1][j - w[i-1]] + v[i-1]);
        }

    // Reconstruct
    vector<int> chosen;
    int j = W;
    for (int i = n; i >= 1; i--) {
        if (dp[i][j] != dp[i-1][j]) {
            chosen.push_back(i); // 1-indexed item
            j -= w[i-1];
        }
    }
    // chosen contains the selected item indices (1-indexed)
    cout << dp[n][W] << "\n";
    for (int idx : chosen) cout << idx << " ";
}
```

**Why this works:** If `dp[i][j] != dp[i-1][j]`, item `i` must have been selected (otherwise the two would be equal). Trace back through all items.

### 1.8 Important Notes on Complexity

- The algorithm is O(n * W) — **pseudopolynomial**, not polynomial.
- W can be up to 2^32 in adversarial inputs, making true polynomial DP infeasible.
- 0/1 Knapsack is **NP-hard** in general (W given in binary input). The DP is efficient only when W is bounded by a polynomial in n.

---

## 2. Unbounded Knapsack

### 2.1 Problem Statement

Same as 0/1 knapsack, but each item can be selected **any number of times** (infinite copies).

**Applications:** Coin change (minimize coins), rod cutting, integer compositions with weights.

### 2.2 Recurrence Change

The only difference: when taking item `i`, we remain at item `i` rather than advancing to `i+1`.

```
f(i, cap) = max(
    f(i+1, cap),             // skip item i entirely
    v[i] + f(i, cap - w[i]) // take item i once more (stay at i)
)
```

### 2.3 1D Implementation (Forward Pass)

For the 1D array, we iterate **j from w[i] to W** (left to right). This allows `dp[j - w[i]]` to already include item `i`, enabling reuse.

```cpp
int main() {
    cin >> n >> W;
    vector<int> w(n), v(n);
    for (int i = 0; i < n; i++) cin >> w[i] >> v[i];

    vector<int> dp(W + 1, 0);
    for (int i = 0; i < n; i++) {
        for (int j = w[i]; j <= W; j++) {    // LEFT to RIGHT
            dp[j] = max(dp[j], dp[j - w[i]] + v[i]);
        }
    }
    cout << dp[W] << "\n";
}
```

The outer loop order (over items) does not matter for the answer in unbounded knapsack.

### 2.4 Coin Change Variants

**Minimum number of coins to reach sum T:**
```cpp
vector<int> dp(T + 1, INT_MAX);
dp[0] = 0;
for (int coin : coins)
    for (int j = coin; j <= T; j++)
        if (dp[j - coin] != INT_MAX)
            dp[j] = min(dp[j], dp[j - coin] + 1);
```

**Number of ways to reach sum T (order doesn't matter → each coin once per denomination):**
```cpp
vector<long long> dp(T + 1, 0);
dp[0] = 1;
for (int coin : coins)              // outer: coins
    for (int j = coin; j <= T; j++) // inner: sums
        dp[j] += dp[j - coin];
// This gives combinations (not permutations)
```

**Number of ways (order matters → compositions):**
```cpp
vector<long long> dp(T + 1, 0);
dp[0] = 1;
for (int j = 1; j <= T; j++)       // outer: sums
    for (int coin : coins)          // inner: coins
        if (j >= coin) dp[j] += dp[j - coin];
// Swapping loop order gives permutations
```

The loop order swap between "combinations" and "compositions" is a classic and important distinction.

---

## 3. Bounded Knapsack

### 3.1 Problem Statement

Item `i` can be taken at most `c[i]` times. More general than 0/1 (c[i]=1) and less than unbounded (c[i]=∞).

### 3.2 Naive Approach: O(n * W * c_max)

Expand item `i` into `c[i]` identical copies, then run 0/1 knapsack. Correct but O(sum(c[i]) * W) which can be huge.

### 3.3 Binary Grouping Trick: O(n * W * log(c_max))

Represent `c[i]` copies as groups of sizes 1, 2, 4, ..., 2^k, remainder. Any count from 0 to c[i] can be achieved by selecting a subset of these groups (since binary representation covers all values up to c[i]).

Each group becomes a new item with weight `group_size * w[i]` and value `group_size * v[i]`. Total new items: O(n * log(c_max)).

```cpp
vector<int> dp(W + 1, 0);
for (int i = 0; i < n; i++) {
    int cnt = c[i];
    for (int k = 1; cnt > 0; k *= 2) {
        int take = min(k, cnt);
        cnt -= take;
        int gw = take * w[i];
        int gv = take * v[i];
        for (int j = W; j >= gw; j--)   // 0/1 knapsack pass
            dp[j] = max(dp[j], dp[j - gw] + gv);
    }
}
```

### 3.4 Monotone Queue (Deque) Optimization: O(n * W)

For item `i` with count `c[i]`, consider all capacities with the same residue mod `w[i]`. For residue `r`, the reachable capacities are `r, r+w[i], r+2*w[i], ...`. 

Define `f[j] = dp[j]` before processing item `i`. Then:
```
dp[r + k*w[i]] = max over t=0..c[i] of  f[r + (k-t)*w[i]] + t*v[i]
```

Let `j = r + k*w[i]`. Subtracting `k*v[i]` from both sides to normalize:
```
dp[j] - k*v[i] = max over t=0..c[i] of  (f[j - t*w[i]] - (k-t)*v[i])
               = max over t=0..c[i] of  (f[j - t*w[i]] - k*v[i] + t*v[i])

dp[j] = k*v[i] + max_{t=0}^{c[i]} (f[r + (k-t)*w[i]] - (k-t)*v[i])
```

Let `m = k - t` (the index of the element taken). This is a **sliding window maximum** over a window of size `c[i]+1` on the sequence `f[r + m*w[i]] - m*v[i]`, solvable with a monotone deque.

```cpp
vector<int> dp(W + 1, 0), old(W + 1, 0);
for (int i = 0; i < n; i++) {
    old = dp;
    for (int r = 0; r < w[i]; r++) {
        deque<int> dq;  // stores indices (m values)
        // Iterate k = 0, 1, 2, ... and maintain window of size c[i]+1
        for (int k = 0; r + (long long)k * w[i] <= W; k++) {
            int j = r + k * w[i];
            // Add index k to deque (value: old[j] - k*v[i])
            int val = old[j] - k * v[i];
            while (!dq.empty() && old[r + dq.back() * w[i]] - dq.back() * v[i] <= val)
                dq.pop_back();
            dq.push_back(k);
            // Remove elements outside window of size c[i]+1
            while (dq.front() < k - c[i])
                dq.pop_front();
            // Best is front: old[r + front*w[i]] - front*v[i] + k*v[i]
            dp[j] = old[r + dq.front() * w[i]] - dq.front() * v[i] + k * v[i];
        }
    }
}
```

This is O(W) per item, O(nW) total — optimal for bounded knapsack.

---

## 4. Subset Sum and Counting Variants

### 4.1 Decision Variant: Can We Achieve Exactly Target T?

Subset sum is 0/1 knapsack with `v[i] = 1` (or any constant) and the question is whether `dp[T] > 0`. More efficiently, use a boolean DP.

```cpp
vector<bool> dp(T + 1, false);
dp[0] = true;
for (int i = 0; i < n; i++)
    for (int j = T; j >= a[i]; j--)
        dp[j] = dp[j] || dp[j - a[i]];
cout << (dp[T] ? "YES" : "NO") << "\n";
```

### 4.2 Counting Variant: How Many Subsets Sum to T?

```cpp
vector<long long> dp(T + 1, 0);
dp[0] = 1;
for (int i = 0; i < n; i++)
    for (int j = T; j >= a[i]; j--)
        dp[j] += dp[j - a[i]];
cout << dp[T] << "\n";
```

### 4.3 Target Sum / Signed Knapsack (LeetCode 494 style)

Assign each element a sign + or -. Count assignments giving sum = S.

Let P = sum of positives, N = sum of negatives (|N| is taken as positive). Then P - N = S and P + N = total. So P = (S + total) / 2.

This requires (S + total) to be even and non-negative. Then count subsets summing to exactly P — a standard counting knapsack problem.

### 4.4 Partition Equal Subset Sum

Can the array be split into two subsets with equal sum? Requires total sum to be even. Then: does any subset sum to total/2?

```cpp
bool canPartition(vector<int>& a) {
    int total = accumulate(a.begin(), a.end(), 0);
    if (total % 2 != 0) return false;
    int T = total / 2;
    vector<bool> dp(T + 1, false);
    dp[0] = true;
    for (int x : a)
        for (int j = T; j >= x; j--)
            dp[j] = dp[j] || dp[j - x];
    return dp[T];
}
```

### 4.5 Number of Subsets with Sum in Range [L, R]

Compute prefix sums of the DP array. Count(L, R) = dp[R] - dp[L-1] (where dp[j] counts subsets summing to exactly j, take cumulative).

---

## 5. Group Knapsack

### 5.1 Problem Statement

Items are partitioned into groups `G_1, G_2, ..., G_m`. From each group, pick **at most one** item. Maximize total value within capacity W.

### 5.2 Key Implementation Insight

The loop order matters critically. You must iterate **capacity first, items in group second** — not the other way around.

**Correct (at most one item per group):**
```cpp
vector<int> dp(W + 1, 0);
for (auto& group : groups) {
    for (int j = W; j >= 0; j--) {            // capacity outer
        for (auto [wi, vi] : group) {          // items in group inner
            if (j >= wi)
                dp[j] = max(dp[j], dp[j - wi] + vi);
        }
    }
}
```

**Wrong (allows multiple items from same group):**
```cpp
for (auto& group : groups) {
    for (auto [wi, vi] : group) {              // items outer — WRONG
        for (int j = W; j >= wi; j--)
            dp[j] = max(dp[j], dp[j - wi] + vi);
    }
}
```

The second version runs a standard 0/1 knapsack pass per item, treating group structure as irrelevant.

### 5.3 Exactly One Item Per Group

If each group must contribute exactly one item (no skipping), initialize dp with -∞ (infeasible) except dp[0] = 0.

```cpp
vector<int> dp(W + 1, INT_MIN);
dp[0] = 0;
for (auto& group : groups) {
    vector<int> ndp(W + 1, INT_MIN);
    for (int j = W; j >= 0; j--) {
        if (dp[j] == INT_MIN) continue;
        for (auto [wi, vi] : group) {
            if (j + wi <= W)
                ndp[j + wi] = max(ndp[j + wi], dp[j] + vi);
        }
    }
    dp = ndp;
}
int ans = *max_element(dp.begin(), dp.end());
```

### 5.4 Application: Multiple Choice Knapsack

A common contest variant: you must pick exactly one configuration for each "task" (from a set of options), minimizing total cost under a budget. Directly maps to group knapsack.

---

## 6. Multi-Dimensional Knapsack

### 6.1 Problem Statement

Item `i` consumes `w1[i]` of resource 1 and `w2[i]` of resource 2. Capacities are `W1` and `W2`. Maximize total value.

### 6.2 DP Definition

`dp[j1][j2]` = max value with resource-1 capacity `j1` and resource-2 capacity `j2`.

```cpp
vector<vector<int>> dp(W1 + 1, vector<int>(W2 + 1, 0));
for (int i = 0; i < n; i++) {
    for (int j1 = W1; j1 >= w1[i]; j1--) {
        for (int j2 = W2; j2 >= w2[i]; j2--) {
            dp[j1][j2] = max(dp[j1][j2], dp[j1 - w1[i]][j2 - w2[i]] + v[i]);
        }
    }
}
```

**Complexity:** O(n * W1 * W2). Feasible only for small constraints (W1, W2 ≤ a few hundred).

More dimensions generalize straightforwardly but become rapidly infeasible.

### 6.3 Example: 2D Subset Sum

"Can we pick items totaling exactly (S1, S2) in two dimensions?" Uses boolean DP on a 2D grid.

---

## 7. Tree Knapsack (Dependent Items)

### 7.1 Problem Statement

Items form a rooted tree. Item `i` can be selected **only if its parent is also selected** (root can always be selected). Maximize total value within capacity W.

This is also called "knapsack with dependencies" or "tree DP with merging."

### 7.2 DP Definition

For each node `v`, define `dp[v][j]` = max value from the subtree of `v` (v and its descendants), spending exactly `j` capacity, **given that v is selected**.

Alternatively (and easier to implement), define two states:
- `dp[v][j][0]` = max value from subtree(v) using capacity j, v is NOT selected.
- `dp[v][j][1]` = max value from subtree(v) using capacity j, v IS selected.

### 7.3 Merging Children

Treat the subtree of each child `c` as a "group" that must be added to `v`'s DP. The merge is a knapsack convolution:

```
dp[v][j+k] = max(dp[v][j] + dp[c][k])   for all valid j, k with j+k ≤ W
```

For the 0/not-0 state on `c`:
- If c is not selected: dp[c][0] is the only option (value = 0, capacity = 0 but items can propagate... actually if c is not selected, none of c's subtree can be selected either).
- So dp[c][k] implicitly requires c is selected when k > 0.

### 7.4 O(n * W) Implementation with Size Capping

The key insight for the O(nW) time bound: when merging child `c` into parent `v`, the convolution only needs to range over `min(sz[v], W)` × `min(sz[c], W)` where `sz[x]` is the subtree size. Since each "node pair" (u, v) in different subtrees is charged at most once, total work is O(n² min(·/n, 1)) = O(nW) when W ≤ n, and O(n * W) more generally (with actual capping).

```cpp
#include <bits/stdc++.h>
using namespace std;

const int MAXN = 105;
int n, W, val[MAXN];
vector<int> adj[MAXN];
vector<int> dp[MAXN]; // dp[v] has size min(sz[v], W)+1
int sz[MAXN];

void dfs(int v, int par) {
    sz[v] = 1;
    // Taking v costs 1 unit of capacity and gives val[v] value
    dp[v].assign(2, 0);
    dp[v][1] = val[v]; // take v: capacity 1, value val[v]
    // dp[v][0] = 0    // don't take v (impossible if parent forces it)

    for (int c : adj[v]) {
        if (c == par) continue;
        dfs(c, v);

        // Merge child c into dp[v]
        // New size: capped at min(sz[v]+sz[c], W+1)
        int new_size = min(sz[v] + sz[c], W) + 1;
        vector<int> ndp(new_size, 0);

        for (int j = min(sz[v], W); j >= 0; j--) {
            if (dp[v][j] == 0 && j > 0) continue; // prune
            for (int k = min(sz[c], W - j); k >= 0; k--) {
                ndp[j + k] = max(ndp[j + k], dp[v][j] + dp[c][k]);
            }
        }
        dp[v] = ndp;
        sz[v] += sz[c];
    }
}

int main() {
    cin >> n >> W;
    for (int i = 1; i <= n; i++) cin >> val[i];
    // Read tree edges...
    // Root at 1, parent = 0
    dfs(1, 0);
    cout << *max_element(dp[1].begin(), dp[1].end()) << "\n";
}
```

### 7.5 General "Tree DP + Knapsack" Pattern

This pattern recurs in many contest problems: DP on a tree where the state at each node depends on a "budget" or "capacity" split among its subtrees. The same merging convolution applies. The total complexity analysis using the "any pair of nodes in different subtrees is charged once" argument gives O(n² ) in general (O(nW) when W = O(n)).

---

## 8. Meet in the Middle

### 8.1 When to Use

When `n` is small (≤ 40) but `W` is enormous (e.g., up to 10^18), making the O(nW) DP infeasible.

Naive brute force is O(2^n), but splitting into halves gives O(2^(n/2)).

### 8.2 Algorithm

1. Split items into two halves A (first n/2) and B (last n/2).
2. Enumerate all 2^(n/2) subsets of A. For each, record `(total_weight, total_value)`.
3. **Prune A:** Sort by weight. Remove dominated pairs — if (w1, v1) and (w2, v2) with w1 ≤ w2 but v1 ≥ v2, then (w2, v2) is dominated and can be removed. This leaves a list where value is strictly increasing with weight (Pareto frontier).
4. For each subset of B: binary search in A's Pareto frontier for the maximum value achievable with weight ≤ W - wb.

```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    int n; long long W;
    cin >> n >> W;
    vector<long long> w(n), v(n);
    for (int i = 0; i < n; i++) cin >> w[i] >> v[i];

    int half = n / 2;

    // Enumerate first half
    vector<pair<long long,long long>> A;
    for (int mask = 0; mask < (1 << half); mask++) {
        long long tw = 0, tv = 0;
        for (int i = 0; i < half; i++) if (mask >> i & 1) {
            tw += w[i]; tv += v[i];
        }
        if (tw <= W) A.push_back({tw, tv});
    }

    // Build Pareto frontier: sort by weight, keep increasing value prefix max
    sort(A.begin(), A.end());
    vector<pair<long long,long long>> pareto;
    long long best_val = -1;
    for (auto [aw, av] : A) {
        if (av > best_val) {
            pareto.push_back({aw, av});
            best_val = av;
        }
    }

    // Enumerate second half, binary search in pareto
    long long ans = 0;
    int m = n - half;
    for (int mask = 0; mask < (1 << m); mask++) {
        long long tw = 0, tv = 0;
        for (int i = 0; i < m; i++) if (mask >> i & 1) {
            tw += w[half + i]; tv += v[half + i];
        }
        if (tw > W) continue;
        long long rem = W - tw;
        // Find largest weight in pareto <= rem
        // pareto is sorted by weight with increasing values
        int lo = 0, hi = (int)pareto.size() - 1, idx = -1;
        while (lo <= hi) {
            int mid = (lo + hi) / 2;
            if (pareto[mid].first <= rem) { idx = mid; lo = mid + 1; }
            else hi = mid - 1;
        }
        if (idx >= 0) ans = max(ans, tv + pareto[idx].second);
        else ans = max(ans, tv);  // take only B items
    }
    cout << ans << "\n";
}
```

**Complexity:** O(2^(n/2) * n/2 + 2^(n/2) * log(2^(n/2))) = O(n * 2^(n/2)).

For n=40: 2^20 ≈ 10^6 subsets per half — completely feasible.

### 8.3 Meet in the Middle for Subset Sum

Same idea: enumerate all 2^(n/2) subset sums of each half. For each sum `s` in B, check if `T - s` exists in A using binary search or hash set.

```cpp
vector<long long> A_sums, B_sums;
// ... enumerate ...
sort(A_sums.begin(), A_sums.end());
for (long long bs : B_sums) {
    long long need = T - bs;
    if (binary_search(A_sums.begin(), A_sums.end(), need)) {
        cout << "YES\n"; return 0;
    }
}
```

---

## 9. Bitset Optimization

### 9.1 Idea

For the boolean subset sum problem (can we achieve sum T?), the DP update is:

```
dp[j] |= dp[j - w[i]]
```

This is equivalent to `dp |= (dp << w[i])` when `dp` is a bitset of size T+1.

Each bitset operation processes 64 bits at a time, reducing the inner loop by a factor of 64.

```cpp
#include <bits/stdc++.h>
using namespace std;

const int MAXW = 100001;
bitset<MAXW> dp;

int main() {
    int n, T;
    cin >> n >> T;
    dp[0] = 1;
    for (int i = 0; i < n; i++) {
        int w; cin >> w;
        dp |= (dp << w);
    }
    cout << (dp[T] ? "YES" : "NO") << "\n";
}
```

**Complexity:** O(n * W / 64). For n = W = 10^5, this is ~1.5 * 10^8 bit operations, typically fast enough.

### 9.2 Bitset for Counting

Bitset cannot directly count subsets, but you can use it to determine reachability, then extract exact counts separately if needed.

### 9.3 Bitset in Bounded Knapsack

For bounded knapsack where each item `i` appears at most `c[i]` times:

```cpp
bitset<MAXW> dp;
dp[0] = 1;
for (int i = 0; i < n; i++) {
    // Apply item i up to c[i] times using repeated bitset OR
    // Use binary grouping on the bitset to get O(log c[i]) passes
    int cnt = c[i];
    bitset<MAXW> cur = dp;  // single copy
    for (int k = 1; cnt > 0; k *= 2) {
        int take = min(k, cnt);
        cnt -= take;
        dp |= (cur << (take * w[i]));
        cur |= (cur << (k * w[i]));  // double cur
    }
}
```

This runs in O(n * log(c_max) * W / 64).

---

## 10. FPTAS and Approximation

### 10.1 Why Approximate?

When W or n is large, exact DP is infeasible. Knapsack admits a Fully Polynomial Time Approximation Scheme (FPTAS): for any ε > 0, an algorithm with time O(n^2 / ε) giving a (1-ε)-approximation.

### 10.2 The Rounding Trick

1. Find `v_max = max(v[i])`.
2. Scale all values: `v'[i] = floor(v[i] / K)` where `K = ε * v_max / n`.
3. Scaled values are in `[0, n/ε]`, so DP on values is feasible.
4. DP state: `dp[j]` = minimum weight to achieve total scaled value exactly j.
5. Answer: `K * max j such that dp[j] <= W`.

```cpp
// FPTAS for 0/1 Knapsack
double eps = 0.1; // 10% approximation
int v_max = *max_element(v.begin(), v.end());
double K = eps * v_max / n;

vector<int> vp(n);
for (int i = 0; i < n; i++) vp[i] = (int)(v[i] / K);

int V_total = accumulate(vp.begin(), vp.end(), 0);
vector<long long> dp(V_total + 1, LLONG_MAX); // min weight to achieve value j
dp[0] = 0;
for (int i = 0; i < n; i++) {
    for (int j = V_total; j >= vp[i]; j--) {
        if (dp[j - vp[i]] != LLONG_MAX)
            dp[j] = min(dp[j], dp[j - vp[i]] + w[i]);
    }
}

long long ans_scaled = 0;
for (int j = V_total; j >= 0; j--) {
    if (dp[j] <= W) { ans_scaled = j; break; }
}
double approx = ans_scaled * K;
```

**Guarantee:** `approx >= (1 - ε) * OPT`.

**Complexity:** O(n^2 / ε) time and O(n / ε) space.

---

## 11. Problem Taxonomy and Quick Reference

### 11.1 Variant Summary Table

| Variant | Copies per item | Recurrence direction | Time | Space |
|---|---|---|---|---|
| 0/1 Knapsack | At most 1 | Backward (W → w[i]) | O(nW) | O(W) |
| Unbounded | Unlimited | Forward (w[i] → W) | O(nW) | O(W) |
| Bounded | At most c[i] | Backward, binary groups | O(nW log c) | O(W) |
| Bounded (deque) | At most c[i] | Deque per residue | O(nW) | O(W) |
| Group | At most 1 per group | Backward, inner per group | O(nW) | O(W) |
| Tree | Dependencies | DFS + convolution | O(nW) | O(nW) |
| 2D Knapsack | At most 1 | Backward on 2D grid | O(nW1W2) | O(W1W2) |

### 11.2 Inner vs Outer Loop Order

This is the most common source of bugs in knapsack DP:

- **Backward pass (j: W → 0):** ensures item used at most once (0/1 semantics).
- **Forward pass (j: 0 → W):** allows item to be used multiple times (unbounded).
- **Group knapsack:** capacity outside, items-in-group inside — never swap.
- **Coin change combinations:** coins outside, sums inside.
- **Coin change compositions (ordered):** sums outside, coins inside.

### 11.3 Common Contest Problem Mappings

| Problem | Maps To |
|---|---|
| Coin change (min coins) | Unbounded knapsack on `dp[j]` |
| Coin change (count ways, unordered) | Unbounded, coins outer |
| Coin change (count ways, ordered) | Unbounded, sums outer |
| Partition equal subset sum | 0/1 subset sum |
| Target sum (±) | Count subsets summing to (total+T)/2 |
| Buying at most one item per category | Group knapsack |
| Selecting items with prerequisites | Tree knapsack |
| Knapsack with n≤40, W huge | Meet in the middle |
| Subset sum feasibility, large W small per-item | Bitset DP |
| Scheduling with time slots | 0/1 or group knapsack on time axis |

### 11.4 Pitfall Checklist

- **Initialization:** Are infeasible states -∞ or 0? Depends on whether you want "at most W" or "exactly W."
- **Overflow:** Adding values/weights can overflow int. Use long long when sums exceed 2^31.
- **Loop direction:** Backward for 0/1, forward for unbounded. Getting this wrong silently produces wrong answers.
- **Group knapsack loop order:** capacity outermost, never items outermost.
- **Reconstruction from 1D:** Cannot reconstruct from 1D DP alone. Keep 2D table or a separate decision array.
- **Bounded knapsack with large c[i]:** The naive copy-expansion is O(ΣcW), which TLEs. Always use binary grouping or deque.
- **Tree knapsack capacity cap:** Always cap the DP size at min(subtree_size, W) to get the O(nW) bound.
