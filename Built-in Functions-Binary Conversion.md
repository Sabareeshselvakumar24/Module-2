# Built-in Functions -Binary Conversion Using Built-in Functions in Python

## 🎯 Aim
To write a Python program to convert the number **16** into its **binary representation** using built-in Python functions.

## 🧠 Algorithm
1. Assign the value `16` to a variable `a`.
2. Use the built-in `bin()` function to convert the number to binary.
3. Print the result.

## 🧾 Program
```
def result(a, b):
    mod = a % b
    print("Modulo:", mod)
    return mod


num1 = int(input("Enter first integer: "))
num2 = int(input("Enter second integer: "))
result(num1, num2)
```

## Output
Enter first integer: 17 Enter second integer: 5 Modulo: 2

## Result
The program defines the result function and computes the remainder using the modulo operator %.
