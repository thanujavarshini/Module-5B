# Pandas Program: Create and Display a DataFrame with Custom Index Labels

## 🎯 Aim

To create and display a **DataFrame** using the **Pandas** library in Python from a given dictionary, and apply specific index labels to the rows.

---

## 🧠 Algorithm

1. **Import Libraries**: Import the required libraries – `pandas` and `numpy`.
2. **Create Dictionary**: Define a dictionary `exam_data` with keys: `'name'`, `'score'`, `'attempts'`, and `'qualify'`.
3. **Index Labels**: Create a list of custom index labels called `labels`.
4. **Create DataFrame**: Use `pd.DataFrame()` to create the DataFrame by passing the dictionary and index labels.
5. **Display Output**: Display the DataFrame using `print()` or by simply calling the DataFrame variable.

---

## 💻 Program
```
import numpy as np
import pandas as pd

exam_data = {
    'name': ['Ananya', 'Karthik', 'Meera', 'Rohan', 'Divya', 'Vikram', 'Sneha', 'Arjun', 'Priya', 'Nikhil'],
    'score': [12.5, 9.0, 16.5, np.nan, 9.0, 20.0, 14.5, np.nan, 8.0, 19.0],
    'attempts': [1, 3, 2, 3, 2, 3, 1, 1, 2, 1],
    'qualify': ['yes', 'no', 'yes', 'no', 'no', 'yes', 'yes', 'no', 'no', 'yes'],
}

labels = ['a', 'b', 'c', 'd', 'e', 'f', 'g', 'h', 'i', 'j']

df = pd.DataFrame(exam_data, index=labels)
print(df)
```

## Output
```
name  score  attempts qualify
a  Ananya   12.5         1     yes
b  Karthik   9.0         3      no
c   Meera  16.5         2     yes
d   Rohan   NaN         3      no
e   Divya   9.0         2      no
f  Vikram  20.0         3     yes
g   Sneha  14.5         1     yes
h   Arjun   NaN         1      no
i   Priya   8.0         2      no
j  Nikhil  19.0         1     yes
```
## Result
The Pandas program successfully creates and displays a DataFrame from the exam_data dictionary with custom row index labels (a through j) using pd.DataFrame(exam_data, index=labels).
