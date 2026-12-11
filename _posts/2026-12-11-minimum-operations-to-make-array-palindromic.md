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
math: true
---

[Link](https://leetcode.com/problems/minimum-operations-to-make-array-palindromic/description/)
You are given an integer array `nums`.
You may perform the following operation **any** number of times, including zero times:

- Choose two integers `x` and `y`, and replace every occurrence of `x` in `nums` with `y`.
  Return the **minimum** number of operations required to transform `nums` into a **palindromic array**.

### Example

**Input:** nums = [1, 2, 3, 3, 1, 4]

**Output:** 2

**Explanation:**

One sequence of operations to transform `nums` into a palindromic array is:

- Choose `x = 1` and `y = 4` to transform `nums` into `[4, 2, 3, 3, 4, 4]`.
- Choose `x = 2` and `y = 4` to transform `nums` into `[4, 4, 3, 3, 4, 4]`, which is a palindromic array.

## Approach

1. nums[i] and nums[n-i-1] must always match
2. Already matching ones, will always match irrespective of operations
3. Therefore, construct a graph with distinct nodes
4. Add edges between dissimilar nodes wherever there is a mismatch
5. In a k size component, operations required are k-1
6. Therefore, use DSU with union_by_size operation
7. Also since values are dispersed on large range, use coordinate compression

![[minimum-operations-to-make-array-palindromic-1.png]]

![Component Diagram](/assets/images/leetcode/minimum-operations-to-make-array-palindromic-1.png)

## Code

```python
'''
nums
op:
    x, y
    replace x with y
min ops req to transform nums to palindromic array


1 1 1 1 2 2 1 1
'''
from bisect import bisect_left

par, rk, vals, sz = [], [], [], []
def init_dsu(n):
    global par, rk, sz
    par = list(range(n+1))
    rk = [0]*(n+1)
    sz = [1]*(n+1)

def find(i):
    if i == par[i]:
        return i
    par[i] = find(par[i])
    return par[i]

def union_rank(i,j):
    i_par, j_par = find(i), find(j)
    if i_par == j_par:
        return False
    if rk[i_par] < rk[j_par]:
        par[i_par] = j_par
    elif rk[i_par] > rk[j_par]:
        par[j_par] = i_par
    else:
        par[j_par] = i_par
        rk[i_par]+=1
    return True

def union_size(i, j):
    i_par = find(i)
    j_par = find(j)
    if i_par == j_par:
        return False

    if sz[i_par] < sz[j_par]:
        par[i_par] = j_par
        sz[j_par] += sz[i_par]
    else:
        par[j_par] = i_par
        sz[i_par] += sz[j_par]

    return True

def compress(nums):
    global vals
    vals = sorted(set(nums))
    return len(vals)

def get_id(x):
    return bisect_left(vals,x) + 1
def get_val(idx):
    return vals[idx-1]

class Solution:
    def minOperations(self, nums: list[int]) -> int:
        red_n = compress(nums)
        init_dsu(red_n)
        n=len(nums)
        for i in range(n):
            if nums[i] != nums[n-i-1]:
                union_size(get_id(nums[i]), get_id(nums[n-i-1]))
        ans = sum(sz[i]-1 for i in range(1,red_n+1) if par[i]==i)
        return ans
```
