# --SOLUTION-TO-A-SYSTEM-OF-LINEAR-EQUATIONS
## Name:Lathika.K
## Reg no:212224230140
## Aim:
To write a python program to find a solution to a system of linear equations.
## Equipment’s required:
1. 	Hardware – PCs
2. 	Anaconda – Python 3.7 Installation / Moodle-Code Runner
## Algorithm:
### Step 1: 
Import the numpy module to use the built-in functions for calculation
### Step 2: 
Prepare the lists from each linear equations and assign in np.array()
### Step 3: 
Using the np.linalg.solve(), we can find the solutions.
### Step 4: 
End the program
## Program:
```
import numpy as np

A = np.array([[1, 3],
              [2, 5]])
B = np.array([5, -3])

solution = np.linalg.solve(A, B)
print(solution)
```
## Output:
<img width="455" height="238" alt="image" src="https://github.com/user-attachments/assets/1468ead9-5166-4aec-b65f-91d0142fdf1c" />

## Result: 
Thus the solutions for the linear equations are successfully solved using python program
