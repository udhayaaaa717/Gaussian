
# GAUSSIAN-ELIMINATION

## AIM:
To write a Python program to find the solution of a matrix using Gaussian Elimination.

## Equipment Required:
1. Hardware – PCs
2. Anaconda – Python 3.7 Installation / Moodle-Code Runner

## Algorithm:

**Step 1:** Write a Python program for the problem.

**Step 2:** Import the NumPy library.

**Step 3:** Apply Gaussian Elimination to solve the matrix.

**Step 4:** Run the program and display the solution.

## Program:

```python
# Program to find the solution of a matrix using Gaussian Elimination.
# Developed by: UDHAYA DHARSHINI T
# Register Number: 212225230288

n = int(input())

a = []
for i in range(n):
    row = []
    for j in range(n + 1):
        row.append(float(input()))
    a.append(row)

for i in range(n):
    for j in range(i + 1, n):
        factor = a[j][i] / a[i][i]
        for k in range(i, n + 1):
            a[j][k] -= factor * a[i][k]

x = [0.0] * n

for i in range(n - 1, -1, -1):
    x[i] = a[i][n]
    for j in range(i + 1, n):
        x[i] -= a[i][j] * x[j]
    x[i] /= a[i][i]

for i in range(n):
    print(f"X{i} = {x[i]:.2f}", end=" ")

```

## Output:
![gaussian elimination]()
<img width="1245" height="1012" alt="Screenshot 2026-12-12 143240" src="https://github.com/user-attachments/assets/be490e88-4e02-4c9a-9f4d-fa35041becd2" />



## Result:
Thus the program to find the solution of a matrix using Gaussian Elimination is written and verified using python programming.

