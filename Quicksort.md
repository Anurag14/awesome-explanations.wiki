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
The QUICKSORT algorithm of above Section contains two recursive calls to itself.
After the call to PARTITION, the left subarray is recursively sorted and then the
right subarray is recursively sorted. The second recursive call in QUICKSORT
is not really necessary; it can be avoided by using an iterative control structure.
This technique, called tail recursion, is provided automatically by good compilers.
Consider the following version of quicksort, which simulates tail recursion
```python
def quicksort(A,p,r):
  while p<r:
    q=partition(A,p,r)
    quicksort(A,p,q-1)
    p=q+1
  return
```