---
tags:
  - arrays
  - sweep-line
  - sorting
title: ABC 188 - D. Snuke Prime
layout: post
date: 2007-12-16
categories:
  - atcoder
---

### Problem Statement ([Link](https://atcoder.jp/contests/abc188/tasks/abc188_d))

Snuke Inc. offers various kinds of services.  
A payment plan called Snuke Prime is available.  
In this plan, by paying C yen (the currency of Japan) per day, you can use all services offered by the company without additional fees.  
You can start your subscription to this plan at the beginning of any day and cancel your subscription at the end of any day.

Takahashi is going to use N of the services offered by the company.  
He will use the i-th of those services from the beginning of the ai​-th day until the end of the bi​-th day, where today is the first day.  
Without a subscription to Snuke Prime, he has to pay ci​ yen per day to use the i-th service.

Find the minimum total amount of money Takahashi has to pay to use the services.

### Constraints

- 1≤N≤2×1e5
- 1≤C≤1e9
- 1≤ai​≤bi​≤1e9
- 1≤ci​≤1e9
- All values in input are integers.

### Approach

1. On some random day, if the services being used cost exceeds C, then use all services subscription for the day. 
2. This may allow us to simulate for a day-by-day simulation for smaller constraints
3. However, since constraints are large, we have to think in terms of maybe like ranges

![Range Visual](/assets/images/atcoder/snuke-prime1.png)


![Description](../assets/images/atcoder/snuke-prime1.png)


4. While this may overall be great by dividing now the range into chunks and solving with respect to it, a much simpler approach is to treat each service as rather 2 events it results in.
5. Maintaing current sum and previous day, this problem becomes easy.

![Sweep](/assets/images/atcoder/snuke-prime2.png)


![Sweep Line](../assets/images/atcoder/snuke-prime2.png)


### Code

```python
'''
ci per day for ith service 
or C for all services subscription 

ai<=bi<=1e9 
'''
def solve():
    n,C = map(int,input().split())
    events=[]
    for i in range(n):
        a,b,c,=map(int,input().split())
        events.append((a-1,c))
        events.append((b,-c))
    events.sort()
    
    prev_day = 0
    curr_cost = 0
    ans = 0
    
    for day,delta in events:
        ans += min(C,curr_cost) * (day-prev_day)
        curr_cost += delta
        prev_day=day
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
