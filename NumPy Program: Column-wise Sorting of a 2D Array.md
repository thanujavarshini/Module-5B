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

# Get dimensions and 2D array input from the user
rows = int(input("Enter number of rows: "))
cols = int(input("Enter number of columns: "))

elements = []
print(f"Enter {rows * cols} elements row by row:")
for _ in range(rows * cols):
    elements.append(int(input()))

arr = np.array(elements).reshape(rows, cols)

# Sort each column independently in ascending order
sorted_arr = np.sort(arr, axis=0)

print("\nOriginal 2D Array:")
print(arr)

print("\nColumn-wise Sorted 2D Array:")
print(sorted_arr)
```

## Output
```
Enter number of rows: 3
Enter number of columns: 3
Enter 9 elements row by row:
45
12
89
7
63
24
31
5
52

Original 2D Array:
[[45 12 89]
 [ 7 63 24]
 [31  5 52]]

Column-wise Sorted 2D Array:
[[ 7  5 24]
 [31 12 52]
 [45 63 89]]
 ```
## Result
The NumPy program successfully accepts a 2D array from the user and sorts each column independently in ascending order using np.sort(arr, axis=0), storing the result in a new array and displaying both the original and sorted arrays.
