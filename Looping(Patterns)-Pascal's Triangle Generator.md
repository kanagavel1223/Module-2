# 🔺 Looping(Patterns)-Pascal's Triangle Generator in Python

This project demonstrates a simple Python program to generate *Pascal’s Triangle*, where the number of rows is provided by the user.

## 🎯 Aim
To write a Python program that generates *Pascal's Triangle* using numbers. The number of rows is accepted from the user.

## 🧠 Algorithm
1. Start the program.
2. Input the number of rows from the user.
3. Loop from `0` to the number of rows (`n`).
4. For each row `i`:
   - Print leading spaces (`n - i - 1`) to center and shape the triangle.
   - Compute each value using the binomial coefficient formula:
     $$C(i, j) = \frac{i!}{j!(i-j)!}$$
   - Print each value followed by a space.
5. Move to the next line after each row.
6. End the program.

## 🧪 Program
```python
import math

rows = int(input("Enter the number of rows: "))

for i in range(rows):
    print(" " * (rows - i - 1), end="")
    for j in range(i + 1):
        val = math.comb(i, j)
        print(val, end=" ")
    print()
```

## Sample Output
```text
Enter the number of rows: 5
    1 
   1 1 
  1 2 1 
 1 3 3 1 
1 4 6 4 1 
```

## Result
The Python program successfully generates **Pascal's Triangle** for the user-specified number of rows (`5`) using nested loops and binomial coefficients.
