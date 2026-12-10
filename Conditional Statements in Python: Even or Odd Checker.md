# Conditional Statements in Python: Even or Odd Checker

## 🎯 Aim

To write a Python program to check whether the given number is **even** or **odd** using `if...else` statements.

## 🧠 Algorithm

1. Get an input from the user.
2. Convert the input to an integer and store it in a variable `a`.
3. Use the modulo operator `%` to check whether `a % 2 == 0`.
4. If the condition is true, print `"EVEN"`.
5. Otherwise, print `"ODD"`.
6. End the program.

## 🧾 Program

```python
a = int(input())

if a % 2 == 0:
    print("EVEN")
else:
    print("ODD")
```

## 📤 Output

**Example 1:**

```text
Input:
10

Output:
EVEN
```

**Example 2:**

```text
Input:
7

Output:
ODD
```

## ✅ Result

Thus, the Python program to check whether a given number is even or odd using `if...else` conditional statements was successfully executed.
