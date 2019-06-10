Important code for heaps based on CLRS:
```python
def maxheapify(A,heapsize,i):
""" 
The following function makes use fact that the input is root where the max heap 
property is violated and rest of sub trees are max trees. complexity O(lgn)
"""
  left = 2*i+1
  right = 2*i+2
  current=i
  if left <heapsize and A[left]>A[current]:
    current=left
  if right< heapsize and A[right]>A[current]:
    current=right
  if current is not i:
    A[current],A[i]=A[i],A[current]
    maxheapify(A,heapsize,current)
  return 

def build_maxheap(A,heapsize):
"""
This function is a implementation to build a heap in a bottom up fashion 
It exploits facts that roots are trivially heaps and starts from n/2 building 
heaps ground up. Complexity O(n) 
"""
  start = int(heapsize/2-1)
  for i in range(start,-1,-1):
    maxheapify(A,heapsize,i)
  return



def heapsort(A):
"""
This is a heap based inplace sorting routine with complexity of O(nlgn)
"""
  heapsize=len(A)
  build_maxheap(A,heapsize)
  for i in range(len(A),0,-1):
    A[heapsize-1],A[0]=A[0],A[heapsize-1]
    heapsize=heapsize-1
    maxheapify(A,heapsize,0)

A=[3,4,0,10,26,18,17,9,9,18,32,6,8,4,5,2]
heapsort(A)
print(A)
```