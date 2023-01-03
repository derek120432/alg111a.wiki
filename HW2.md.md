# 系統式舉列
老師的程式碼
```
def combination(A, m): # 從 A 陣列中取出 m 個的所有可能性
    chooses = []
    c(A, len(A), m, chooses, m)

def c(A, n, k, chooses, m): # 從 A[0..n] 中選取 k 個補進 chooses，如果滿 m 個就印出
    if len(chooses)==m:
        print(chooses)
        return
    if n <= 0: return
    c(A,n-1,k,chooses,m) # C(n-1,k) // A[n-1] 沒取到

    chooses.append(A[n-1])
    c(A,n-1,k-1,chooses,m) # C(n-1,k-1) // A[n-1] 有取到
    del chooses[-1]

combination([1,2,3,4,5], 3)
```
結果
```
[3, 2, 1]
[4, 2, 1]
[4, 3, 1]
[4, 3, 2]
[5, 2, 1]
[5, 3, 1]
[5, 3, 2]
[5, 4, 1]
[5, 4, 2]
[5, 4, 3]
```
我自己在網路上找的用itertools
```
from itertools import combinations

combination([1,2,3,4,5], 3)
```
結果
```
([3, 2, 1]
[4, 2, 1]
[4, 3, 1]
[4, 3, 2]
[5, 2, 1]
[5, 3, 1]
[5, 3, 2]
[5, 4, 1]
[5, 4, 2]
[5, 4, 3]
```
演算過程
```
def Comb(arrs, d, k, s, result):
# d 表示搜索深度，k 是設定的最大深度，即 C(n, k)中需要選取的數
    if d == k:
        print(result)
    for i in range(s, len(arrs)):
        result.append(arrs[i])
        Comb(arrs, d+1, k, i+1, result) 
        result.pop()
        
arrs = [1, 2, 3, 4,5]
Comb(arrs, 0, 3, 0, [])
```
結果
```
[1, 2, 3]
[1, 2, 4]
[1, 2, 5]
[1, 3, 4]
[1, 3, 5]
[1, 4, 5]
[2, 3, 4]
[2, 3, 5]
[2, 4, 5]
[3, 4, 5]
```

***
# 隨機式舉列
老師的程式碼
```
import random as rd

def rdCombined(pA, k):
    A = pA.copy()
    chooses = []
    for _ in range(k):
        i = rd.randrange(0, len(A))
        chooses.append(A[i])
        del A[i] #選到哪個就刪除哪個，防止隨機選擇到同樣的
    chooses.sort() #由大排到小
    return chooses # 將函式結果傳出去

A = [1,2,3,4,5]
for _ in range(10):
    print(rdCombined(A, 3)) #呼喚函式
```