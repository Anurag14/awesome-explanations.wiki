Mergesort code in python 
```python
def merge(A,start,mid,end):
  i,j=0,0
  k=start
  first,second=A[start:mid+1],A[mid+1:end+1]
  first_len=len(first)
  second_len =len(second)
  while(i<first_len and j<second_len):
    if(first[i]<=second[j]):
      A[k]=first[i]
      i+=1
    else:
      A[k]=second[j]
      j+=1
    k+=1
  while(i<first_len):
    A[k]=first[i]
    i+=1
    k+=1
  while(j<second_len):
    A[k]=second[j]
    j+=1
    k+=1
  return A 


def mergesort(A,start,end):
  if(start<end):
    mid=int((start+end)/2)
    mergesort(A,start,mid)
    mergesort(A,mid+1,end)
    A=merge(A,start,mid,end)

A=[3,4,0,10,26,18,17,9,9,18,32,6,8,4,5,2]
mergesort(A,0,len(A)-1)
print(A)
```

Counting the number of inversions 
```python
def inversions(A,start,mid,end):
  i,j=0,0
  k=start
  count=0
  first,second=A[start:mid+1],A[mid+1:end+1]
  first_len=len(first)
  second_len =len(second)
  while(i<first_len and j<second_len):
    if(first[i]<=second[j]):
      A[k]=first[i]
      i,count=i+1,count+j
    else:
      A[k]=second[j]
      j+=1
    k+=1
  while(i<first_len):
    A[k]=first[i]
    i,k,count=i+1,k+1,count+j
  while(j<second_len):
    A[k]=second[j]
    j,k=j+1,k+1
  return count


def count_inversions(A,start,end):
  if(start<end):
    mid=int((start+end)/2)
    left=count_inversions(A,start,mid)
    right=count_inversions(A,mid+1,end)
    count=inversions(A,start,mid,end)+left+right
    return count
  return 0

A=[3,4,0,10,26,18,17,9,9,18,32,6,8,4,5,2]
result=count_inversions(A,0,len(A)-1)
print(result)
```