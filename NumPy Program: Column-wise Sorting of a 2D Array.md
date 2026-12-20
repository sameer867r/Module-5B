# NumPy Program: Column-wise Sorting of a 2D Array

## 🎯 Aim
To write a **NumPy** program that sorts the elements in each column of a given 2D array in ascending order.

## 🧠 Algorithm

1. **Import NumPy**: Start by importing the NumPy library.
2. **Get Input**: Accept a 2D NumPy array from the user.
3. **Sort Column-wise**: Use the `np.sort()` function with `axis=0` to sort each column in ascending order.
4. **Store Result**: Store the sorted result in a new array.
5. **Display Output**: Print the original array and the column-wise sorted array.

## 🧾 Program
```
import numpy as np
rows = int(input("Enter number of rows: "))
cols = int(input("Enter number of columns: "))
arr = []
for i in range(rows):
    row = list(map(int, input().split()))
    arr.append(row)
a = np.array(arr)
sorted_arr = np.sort(a, axis=0)
print("Original Array:")
print(a)
print("Column-wise Sorted Array:")
print(sorted_arr)
```

## Output
<img width="1007" height="475" alt="image" src="https://github.com/user-attachments/assets/7de1b84d-b2fb-4c8d-9e17-4eb084fc2b76" />

## Result
