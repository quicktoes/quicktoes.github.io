---
tags:
  - arrays
  - binary-lifting
  - graphs
  - functional-graphs
title: ABC 488 - D. Moving Rooms
date: 2026-12-12
categories:
  - atcoder
layout: post
---
### Problem Statement ([Link](https://atcoder.jp/contests/abc488/tasks/abc488_d))

There are N rooms numbered 1,2,…,N. There are also N people numbered 1,2,…,N.
Initially, for each i=1,2,…,N, person i is in room i.
Consider the following operation.
- **Operation**: Simultaneously for i=1,2,…,N, all people currently in room i move to room Pi​.

Find the number of integer pairs (x,y) (1≤x<y≤N) that satisfy the following condition.
- **Condition**: It is possible to make person x and person y be in the same room by performing the operation any number of times, at least once.

### Constraints

- 2≤N≤2×105
- 1≤Pi​≤N
- All input values are integers.

### Approach

1. Since every person has exactly one out going edge, it is a functional graph.
2. Eventually all nodes will end up in a cycle.
3. Doubling/Binary lifting can be applied to reach the cycle faster

![Graph Image](/assets/images/atcoder/Moving-Room-2026-05-23-1357.png)

![Description](../assets/images/atcoder/Moving-Room-2026-05-23-1357.png)

### Code

```python
'''
n rooms 
i - p[i]

this is a functional graph 

count number of pairs where x and y would be in same room atleast once 

time complexity = n * log(n) 
'''
def solve():
    n = int(input())
    p=[0] + list(map(int,input().split()))
    
    for rep in range(20):
        b=[0]*(n+1)
        for i in range(1,n+1):
            b[i] = p[p[i]]
        p=b
    freq=[0]*(n+1)
    for i in range(1,n+1):
        freq[p[i]]+=1
    
    ans=0
    for i in range(1,n+1):
        nodes = freq[i]
        ans += (nodes * (nodes - 1)) // 2
    print(ans) 

def main():
    # t = int(input())
    t=1
    while t > 0:
        solve()
        t -= 1

if __name__ == '__main__':
    main()
```
