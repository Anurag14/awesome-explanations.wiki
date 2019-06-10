Important code for quicksort 
```python
def partition(A,p,r):
  i=p-1
  x=A[r]
  for j in range(p,r):
    if A[j]<=x:
      i=i+1
      A[i],A[j]=A[j],A[i]
  A[i+1],A[r]=A[r],A[i+1]
  return i+1

def quicksort(A,p,r):
  if p<r:
    q=partition(A,p,r)
    quicksort(A,p,q-1)
    quicksort(A,q+1,r)
  return 
A=[3,4,0,10,26,18,17,9,9,18,32,6,8,4,5,2]
quicksort(A,0,len(A)-1)
```