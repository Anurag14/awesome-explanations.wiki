```python
# maximum subarray sum problem 
import math
def maxsum_from_mid_helper(A,p,q,mid,steps):
  maxsum_index=mid
  current_sum=0
  max_sum=-math.inf
  index=mid+1
  while(index<=q and index>=p):
    current_sum+=A[index]
    if current_sum> max_sum:
      max_sum=current_sum
      maxsum_index=index
    index=index+steps
  return maxsum_index

def max_sum_from_mid(A,mid,p,q):
  left_maxsum_index=maxsum_from_mid_helper(A,p,q,mid,-1)
  right_maxsum_index=maxsum_from_mid_helper(A,p,q,mid,1)
  return sum(A[left_maxsum_index:right_maxsum_index+1])

def max_subarray_sum(A,p,q):
  if p==q:
    return A[p]
  mid=int((p+q)/2)
  maxsum = max_sum_from_mid(A,mid,p,q)
  maxsum = max(maxsum, max_subarray_sum(A,p,mid))
  maxsum = max(maxsum, max_subarray_sum(A, mid+1,q))
  return maxsum

A=[13, -3, -25, 20, -3, -16, -23, 18, 20, -7, 12, -5, -22, 15, -4, 7 ]
print(max_subarray_sum(A, 0, len(A)-1))
```