```python
# selection procdeure 
def partition(A,p,r):
  pivot = A[r]
  i=p-1
  j=p
  while(j<r):
    if A[j] <= pivot:
      i+=1
      A[i],A[j]=A[j],A[i]
    j+=1
  A[i+1],A[r]=A[r],A[i+1]
  return i+1 

A=[900, 8, 7, 15, 17, 20, 1, 3, 4, 5, 6, 7, 0, 19]
B=[1, 7, 3, 4, 5, 6, 7, 8, 17, 20, 15, 19]

# nth order statistic for selection 
def select(A,p,r,i):
  if p == r:
    return A[p]
  print(A,p,r,i)
  q = partition(A,p,r)
  k = q-p+1
  if i == k:
    return A[i]
  elif i < k:
    return select(A,p,q-1,i)
  else:
    return select(A,q+1,r,i-q)

for i in range(1,len(A)):
  print(i,select(A, 1, len(A)-1, i))
```