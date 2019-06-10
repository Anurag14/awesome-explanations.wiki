Important code for heaps:
```python
def maxheapify(A,heapsize,i):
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
  start = int(heapsize/2-1)
  for i in range(start,-1,-1):
    maxheapify(A,heapsize,i)
  return



def heapsort(A):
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