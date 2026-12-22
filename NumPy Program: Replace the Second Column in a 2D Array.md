# NumPy Program: Replace the Second Column in a 2D Array

## 🎯 Aim
To write a **NumPy** program that deletes the second column from a given 2D array and inserts a new column at the same position.

## 🧠 Algorithm
1. **Import NumPy**: Start by importing the NumPy library.
2. **Get Input**: Get a 2D NumPy array and a new column (as another array) from the user.
3. **Delete Column**: Use `np.delete()` to remove the second column (index 1) from the original array.
4. **Insert Column**: Use `np.insert()` to insert the new column at the second column's original position.
5. **Display Result**: Print the updated array with the replaced column.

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

# Get replacement column from the user
print(f"Enter {rows} elements for the new second column:")
new_col = np.array([int(input()) for _ in range(rows)])

# Delete the second column (index 1) and insert the new column at index 1
temp_arr = np.delete(arr, 1, axis=1)
updated_arr = np.insert(temp_arr, 1, new_col, axis=1)

print("\nOriginal 2D Array:")
print(arr)

print("\nUpdated 2D Array (Second Column Replaced):")
print(updated_arr)
```

## Output
```
Enter number of rows: 3
Enter number of columns: 3
Enter 9 elements row by row:
10
20
30
40
50
60
70
80
90
Enter 3 elements for the new second column:
5
15
25

Original 2D Array:
[[10 20 30]
 [40 50 60]
 [70 80 90]]

Updated 2D Array (Second Column Replaced):
[[10  5 30]
 [40 15 60]
 [70 25 90]]
 ```
## Result
The NumPy program successfully accepts a 2D array and a replacement column from the user, deletes the second column (index 1) using np.delete(), and inserts the new column at the same position using np.insert().
