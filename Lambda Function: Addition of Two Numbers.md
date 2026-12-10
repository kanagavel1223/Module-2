# Lambda Function in Python: Addition of Two Numbers

## 🎯 Aim
To write a Python program that defines a **lambda function** which takes two arguments `a` and `b`, and returns their sum.

## 🧠 Algorithm
1. Get two integer inputs from the user.
2. Use a **lambda function** to define a function `f` that returns `a + b`.
3. Call the function with the user inputs and print the result.

## 🧾 Program
```python
a = int(input("Enter first number: "))
b = int(input("Enter second number: "))

f = lambda a, b: a + b
print(f(a, b))
```

## 💻 Output
```text
Enter first number: 12
Enter second number: 8
20
```

## ✅ Result
The Python program successfully defines the lambda function `f = lambda a, b: a + b` and computes the sum (`20`) of two user-entered integers (`12` and `8`).
