```python
# rod cutting 
import math
def cut_rod(P,n):
  if n==0:
    return 0
  q = -math.inf
  for i in range(n):
    q = max(q, P[i]+ cut_rod(P, n-i))
  return q


# Bottom up DP for rod cutting 

def bottom_up_rod_cutting(P,n):
  res = []
  for i in range(n+1):
    res.append(0)
  for i in range(n+1):
    for j in range(i):
      res[i]=max(res[i],P[i-j]+res[j])
  return res[n]
P=[0,1,5,8,9,10,17,17,20,24,30]
print(bottom_up_rod_cutting(P,4))


# extended bottom up dp

def extended_bottom_up_rod_cutting(P,n):
  res = []
  s =[]
  for i in range(n+1):
    res.append(0)
    s.append(0)
  for i in range(n+1):
    for j in range(i):
      if (res[i]<P[i-j]+res[j]):
        res[i]=P[i-j]+ res[j]
        s[i]=i-j
  return res[n],s
def print_cuts(n,s):
  while(n>0):
    print(s[n])
    n =n -s[n]
  return
P=[0,1,5,8,9,10,17,17,20,24,30]
print(extended_bottom_up_rod_cutting(P,10))

```