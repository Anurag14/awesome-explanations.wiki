Code for counting sort algorithm
```python 
def countingsort(A):
  largest=max(A)
  C=[]
  for i in range(largest+1):
    C.append(0)
  B=[]
  for item in A:
    C[item]+=1
    B.append(0)

  for i in range(1,largest+1):
    C[i]=C[i]+C[i-1]

  for j in range(len(A)-1,-1,-1):
    B[C[A[j]]-1]=A[j]
    C[A[j]]=C[A[j]]-1
  return B
  
A=[0,9,8,1]
A=countingsort(A)
```