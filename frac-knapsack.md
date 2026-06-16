# Fractional Knapsack

---

## 1. Problem Statement

Given `n` items each with weight `w[i]` and value `v[i]`, and a knapsack of capacity `W`, maximize total value. Unlike 0/1 knapsack, you may take **any fraction** of an item — taking fraction `f` of item `i` contributes `f * v[i]` value and `f * w[i]` weight, where `0 <= f <= 1`.

**This is not a DP problem. It is solved optimally by greedy.**

---

## 2. Why Greedy Works Here But Not in 0/1

In 0/1 knapsack, taking an item is an all-or-nothing commitment. A high value-to-weight item might waste capacity that could be better filled by a combination of smaller items — so the locally best choice is not globally safe.

In fractional knapsack, you can always take exactly as much of any item as the remaining capacity allows. There is no waste. So the locally best choice — always take from the item with the highest value-per-unit-weight — is globally optimal.

**Formal intuition:** Suppose the greedy solution G differs from optimal O. Then O must use less of some high-ratio item and more of some low-ratio item. Swapping an equal weight from the low-ratio item to the high-ratio item increases total value, contradicting optimality of O. Hence G = O.

---

## 3. Algorithm

1. Compute the value-to-weight ratio `r[i] = v[i] / w[i]` for each item.
2. Sort items in **descending order of ratio**.
3. Greedily take items in that order:
   - If the whole item fits, take all of it.
   - Otherwise, take the fraction that exactly fills the remaining capacity, then stop.

---

## 4. Implementation

```cpp
#include <bits/stdc++.h>
using namespace std;

struct Item {
    double weight, value;
    double ratio() const { return value / weight; }
};

double fractionalKnapsack(vector<Item>& items, double W) {
    // Sort by value-to-weight ratio, descending
    sort(items.begin(), items.end(), [](const Item& a, const Item& b) {
        return a.ratio() > b.ratio();
    });

    double total = 0.0;
    double remaining = W;

    for (const Item& item : items) {
        if (remaining <= 0) break;

        if (item.weight <= remaining) {
            // Take the whole item
            total += item.value;
            remaining -= item.weight;
        } else {
            // Take the fraction that fits
            total += item.ratio() * remaining;
            remaining = 0;
        }
    }

    return total;
}

int main() {
    int n; double W;
    cin >> n >> W;

    vector<Item> items(n);
    for (auto& item : items)
        cin >> item.weight >> item.value;

    cout << fixed << setprecision(6) << fractionalKnapsack(items, W) << "\n";
}
```

---

## 5. Worked Example

```
W = 10
Item 1: weight=2, value=10  → ratio 5.0
Item 2: weight=3, value=9   → ratio 3.0
Item 3: weight=5, value=5   → ratio 1.0
```

**Sorted order:** Item 1 (5.0), Item 2 (3.0), Item 3 (1.0)

```
Take item 1 fully:  weight used = 2,  value = 10,  remaining = 8
Take item 2 fully:  weight used = 3,  value = 9,   remaining = 5
Take item 3 fully:  weight used = 5,  value = 5,   remaining = 0
```

Total value = **24.0**

Now change W = 8:

```
Take item 1 fully:  remaining = 6,  value = 10
Take item 2 fully:  remaining = 3,  value = 9
Take 3/5 of item 3: remaining = 0,  value += (3/5)*5 = 3
```

Total value = **22.0**

---

## 6. Proof of Correctness (Exchange Argument)

Let G be the greedy solution and O be any other feasible solution. We show `value(G) >= value(O)`.

Since G sorts by ratio, there is some threshold: G takes items with ratio above some cutoff fully, at most one item partially, and nothing below the cutoff.

If O differs from G, it must take less of some item `a` (with ratio `r_a`) and more of some item `b` (with ratio `r_b < r_a`). Replace `x` units of `b` in O with `x` units of `a`:

```
Change in value = x * r_a - x * r_b = x * (r_a - r_b) > 0
```

This increases value without violating capacity. Applying such swaps repeatedly transforms O into G while only increasing value. Hence G is optimal.

---

## 7. Complexity

| Step | Cost |
|---|---|
| Computing ratios | O(n) |
| Sorting | O(n log n) |
| Greedy scan | O(n) |
| **Total** | **O(n log n)** |

The sort dominates. Space is O(1) beyond the input.

---

## 8. Edge Cases

**All items fit:** Take everything. Total value = sum of all values.

```cpp
double total_weight = 0;
for (auto& item : items) total_weight += item.weight;
if (total_weight <= W) {
    // Sum all values directly — no need to sort
}
```

**W = 0:** Return 0 immediately.

**Item with weight 0 and positive value:** Ratio is infinite — take it first (or handle separately since division by zero occurs). Guard against this:

```cpp
// In sort comparator or ratio computation:
if (a.weight == 0) return true;   // zero-weight items go first
if (b.weight == 0) return false;
return a.ratio() > b.ratio();
```

**Floating point precision:** If exact answers are required (e.g., weights and values are integers), track remaining capacity as an integer and compute the final fractional item's value exactly as `(remaining * v[i]) / w[i]`.

---

## 9. Comparison: Fractional vs 0/1 Knapsack

| Property | Fractional | 0/1 |
|---|---|---|
| Item divisible? | Yes | No |
| Algorithm | Greedy | DP |
| Time complexity | O(n log n) | O(nW) |
| Optimal substructure | Yes | Yes |
| Greedy choice property | Yes | No |
| Answer type | Real number | Integer |
| Fractional >= 0/1 optimal? | Always | — |

The fractional knapsack value is always an upper bound on the 0/1 knapsack value for the same input. This fact is exploited in **branch-and-bound** algorithms for 0/1 knapsack: solve the fractional relaxation at each node to get an upper bound, and prune branches that cannot improve on the current best integer solution.

---

## 10. Fractional Knapsack as LP Relaxation

The 0/1 knapsack is an integer program:

```
Maximize   sum(v[i] * x[i])
Subject to sum(w[i] * x[i]) <= W
           x[i] in {0, 1}
```

Relax the integrality constraint to `0 <= x[i] <= 1` and you get the fractional knapsack LP. The greedy algorithm solves this LP exactly. The LP optimal value is always >= the IP optimal value — this is the standard LP relaxation bound used in combinatorial optimization.
