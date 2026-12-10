# 🧮 Datatypes – Complex Number Creation in Python

## 🎯 Aim

To write a Python program that reads two integers, creates a complex number using them, and then prints the complex number along with its real and imaginary parts.

## 🧠 Algorithm

1. Read an integer input from the user and assign it to the variable `a` (real part).
2. Read another integer input from the user and assign it to the variable `b` (imaginary part).
3. Create a complex number `x` using the `complex(a, b)` function.
4. Print the complex number `x`.
5. Print the real part of `x` using `x.real`.
6. Print the imaginary part of `x` using `x.imag`.
7. End the program.

## 💻 Program

```python
a = int(input())
b = int(input())

x = complex(a, b)

print(x)
print(x.real)
print(x.imag)
```

## 📤 Output

**Example:**

```text
Input:
5
3

Output:
(5+3j)
5.0
3.0
```

## ✅ Result

Thus, the Python program to create a complex number using two integer inputs and display its real and imaginary parts was successfully executed.
