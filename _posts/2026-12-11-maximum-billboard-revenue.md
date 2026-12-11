---
title: LC - 4127. Maximum Billboard Revenue
tags:
  - dynamic-programming
  - arrays
  - binary-search
  - prefix
layout: post
date: 2026-12-11
categories:
  - leetcode
---
[Link](https://leetcode.com/problems/maximum-billboard-revenue/description/)

You are given a **strictly increasing** integer array `positions`, where `positions[i]` is the location of city `i` on a straight line, and an integer array `revenue`, where `revenue[i]` is the revenue from a normal billboard at city `i`.

You are also given two integers `gap` and `boost`.

You may build **at most** one billboard per city. Any two billboards must be **at least** `gap` apart, where the distance between cities `i` and `j` is `abs(positions[i] - positions[j])`.

You may make **at most** one of the built billboards **digital**. A digital billboard at city `i` earns `boost * revenue[i]` instead of `revenue[i]`, but must be **at least** `2 * gap` from every other billboard.

Return the **maximum** total revenue.

### Example

**Example 1:**

**Input:** positions = [1, 5, 9], revenue = [2, 3, 4], gap = 4, boost = 2

**Output:** 10

**Explanation:**

- Build a digital billboard at `positions[2] = 9`, earning `boost * revenue[2] = 2 * 4 = 8`.
- Every other billboard must be at least `2 * gap = 8` away from it:
    - `positions[2] - positions[1] = 9 - 5 = 4`, which is less than 8, so this city is not used.
    - `positions[2] - positions[0] = 9 - 1 = 8`, which is allowed.
- Build a normal billboard at `positions[0] = 1`, earning `revenue[0] = 2`.
- Total is `8 + 2 = 10`.

## Approach

Let $$dp[i][\text{skip/normal/digital}]$$ denote the state for which from $$[0..i]$$ has been processed and is the max revenue

### State Transitions

**1. No digital billboard used**

$$
dp[i][0] = \max\begin{cases}
dp[i-1][0] \\\\
\text{revenue}[i] + dp[p1][0]
\end{cases}
$$

**2. Digital billboard used, last billboard is normal**

$$
dp[i][1] = \max\begin{cases}
dp[i-1][1] \\\\
\text{revenue}[i] + dp[p1][1] \\\\
\text{revenue}[i] + dp[p2][2]
\end{cases}
$$

**3. Digital billboard used, last billboard is digital**

$$
dp[i][2] = \max\begin{cases}
dp[i-1][2] \\\\
\text{boost} \cdot \text{revenue}[i] + dp[p2][0]
\end{cases}
$$
## Code

```python
'''
given: positions(monotonically increasing array), revenue
positions[i] = ith city location on 1D line
revenue[i] = ith city revenue from a billboard

atmost 1 builboard per city
any 2 billboards must be gap units apart

atmost one digital board => boost * revenue[i]
and must maintain 2 * gap from other billboards

maximize total revenue 

claims: 

1. higher revenue cities must be filled first => [1,3,5] [2,4,3] gap = 2 => here there is a loss overall by filling higher revenue cities. Therefore rejected

2. idea: 
- on standing at the ith position, find out max revenue from [0...i]
- choices: 
    - skip
    - build normal
    - build digital
state = (i,skip/normal/digital) => denotes max revenue from 0..i cities
'''
from bisect import bisect_right
class Solution:
    def maxRevenue(self, positions: list[int], revenue: list[int], gap: int, boost: int) -> int:
        n=len(positions)
        dp=[[0,0,0] for _ in range(n)]
        for i in range(n):
            p1 = bisect_right(positions,positions[i]-gap)-1 # <= val
            p2 = bisect_right(positions,positions[i]-2*gap)-1
            dp[i][0] = max(
                dp[i-1][0] if i-1>=0 else 0, 
                revenue[i] + (dp[p1][0] if p1>=0 else 0)
            )
            dp[i][1] = max(
                dp[i-1][1] if i-1>=0 else 0, 
                revenue[i] + (dp[p1][1] if p1>=0 else 0), 
                revenue[i] + (dp[p2][2] if p2>=0 else 0)
            )
            dp[i][2] = max(
                dp[i-1][2] if i-1>=0 else 0, 
                boost * revenue[i] + (dp[p2][0] if p2 >=0 else 0)
            )

        # print(dp)
        return max(dp[n-1])
```

